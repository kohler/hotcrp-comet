HotCRP Comet audit
==================

Audit date: 2026-12-14. Audited commit: `4d2dafb`, with the Cotamer submodule
at `d856688`.

The audit looked for bugs in general, with emphasis on memory safety and on
capacity problems that allow denial of service.

Summary
-------

No memory-corruption bug reachable by a remote client was found. The audit did
find:

- five ways for a remote client to deny service (findings 1–5);
- two information leaks and two cases of misdirected or mislabeled back-end
  traffic (findings 6–9);
- one crash on back-end input (finding 10);
- seven local or startup problems (findings 11–17).

The fixes with the widest effect are:

- limit and canonicalize the site table (finding 1);
- time out response sends and make `/status` opt-in (findings 2 and 6);
- stop taking the back-end port from the client’s URL (findings 4, 7, and 8,
  and most of the exposure in finding 10).

| #  | Finding                                                   | Kind         | Status      |
|---:|:----------------------------------------------------------|:-------------|:------------|
| 1  | Unbounded site table                                      | Remote DoS   | Reproduced  |
| 2  | Unread `/status` responses hold connections forever       | Remote DoS   | Reproduced  |
| 3  | Listener dies when shedding a poller with non-UTF-8 data  | Remote DoS   | Reproduced  |
| 4  | Five hung back-end requests stall every site              | Remote DoS   | Reproduced  |
| 5  | Request bodies up to 16 MiB are held during polls         | Remote DoS   | Reproduced  |
| 6  | `/status` is public by default                            | Info leak    | Reproduced  |
| 7  | Update token is sent to any local port a client names     | Info leak    | Reproduced  |
| 8  | Pooled back-end connections are reused across ports       | Correctness  | Reproduced  |
| 9  | User cache ignores the site                               | Correctness  | By reading  |
| 10 | Deeply nested back-end JSON crashes the server            | Crash        | Reproduced  |
| 11 | Privilege drop keeps supplementary groups                 | Local        | By reading  |
| 12 | Update-directory watcher mishandles unusual input         | Local        | By reading  |
| 13 | Daemon mode closes fds 0–2 without reopening them         | Startup      | By reading  |
| 14 | `--log` open failure is silent                            | Startup      | Reproduced  |
| 15 | An fd limit of 100 or less gives a connection limit of 0  | Startup      | Reproduced  |
| 16 | `--nfiles` is applied after `--user`                      | Startup      | By reading  |
| 17 | A stale PID file blocks restart                           | Startup      | By reading  |


Scope and method
----------------

Read in full: `hotcrp-comet.cc` and the Cotamer HTTP layer it calls
(`cotamer/http.hh`, `cotamer/http.cc`), plus the parts of Cotamer that define
task, event, and file descriptor lifetimes.

Not audited: Cotamer itself and `clp.c`. Both were audited recently, and
`clp.c` parses only the command line.

“Reproduced” findings were run against `build/hotcrp-comet` on macOS (Darwin
25.6, Clang, the default `RelWithDebInfo` build) with a fake back end, all on
loopback. “By reading” findings were not run; findings 11–13 and 16 need root
or Linux.

The default build type compiles with `-DNDEBUG`, so the `assert`s in
`hotcrp-comet.cc` do not run in a normal build.

Line numbers refer to `hotcrp-comet.cc` at the audited commit.


Remote denial of service
------------------------

### 1. Unbounded site table

Any syntactically valid `conference` URL creates a `Site` that is never
erased (`make_site`, line 499). `/update` creates the site before it checks
the token (line 1073), so no token and no back-end contact are needed.

Measured: 1,500 `/update` requests carrying 90 MB of URLs left 269 MiB
resident for the life of the process.

Site keys are not canonical. The key is the raw `conference` string (line
502), while the `Site` constructor separately appends a slash and extracts the
path (lines 395–405). These seven strings became seven sites, and each sent a
`trackerstatus` request for the same path `/c/`:

    http://conf.example/c/        http://conf.example/c
    http://conf.example/c/?v=1    http://conf.example/c/?v=2
    http://conf.example/c/#3      http://CONF.example/c/
    http://u@conf.example/c/

Consequences beyond memory:

- Each new variant of a real conference URL costs the back end one real PHP
  request, so a client can keep all five back-end slots busy and queue
  legitimate validations behind its own.
- `/status` and the daily summary walk every site, so their cost grows with
  the table.

Suggested fix: canonicalize the key (scheme, host, port, and path only);
create a `Site` only after a successful validation or an authenticated update;
cap the table and expire sites that are idle.

### 2. Unread `/status` responses hold connections forever

`send_response` has no timeout (line 1270), and `clear_one` sheds only
connections in the request and poll states (lines 934–958). A client that
requests a response larger than the socket buffers and never reads it keeps
its connection, and the response body, until restart. `/status` is the only
large response; finding 1 makes it as large as the attacker likes.

Measured with a 3 MB `/status` body:

- 20 non-reading clients were still connected after 26 s (the request timeout
  is 20 s) and held 169 MiB.
- With `--nfiles 130`, 160 non-reading clients held 854 MiB, and new polls
  timed out without an answer.

Suggested fix: put a deadline on response sends, and let `clear_one` shed
connections in the response state.

### 3. Listener dies when shedding a poller with non-UTF-8 data

This needs a log and `--log-level 1` or higher (or `--verbose`).

`clear_one` logs with `log_msg() << c->status_json()` (lines 948 and 953).
Streaming a JSON value uses nlohmann’s strict serializer, which throws
`type_error` on a string that is not valid UTF-8. A poller’s `uuid` and `poll`
parameters are percent-decoded client bytes. The exception leaves `listener()`
(lines 1284–1306), which has no handler around `clear_one`; Cotamer discards
exceptions from detached tasks, and the listening socket closes with the task.

Reproduced: one poll with `uuid=%FF`, then enough idle connections to pass
the connection limit. The process kept running but refused new connections.
The log ended mid-line:

    premature close {"fd":8,"age":0,"state":"poll","site":"http://x/","eventid":1,"uuid":"

Suggested fix: log with `dump_json()`, which replaces invalid bytes, and catch
exceptions in the listener loop so one bad connection cannot end it.

### 4. Five hung back-end requests stall every site

Unless `--verify-port` is given, the back-end port comes from the client’s
`conference` URL (lines 402–403 and 630–631). The back-end pool has five slots
(`MAX_NPOLLFDS`), each request may wait 120 s for a response, and
`run_validate` is detached (line 699), so a validation keeps its slot after
the client that caused it disconnects.

Reproduced: five polls, each naming a different site on a local port that
accepts connections and never answers, followed by disconnecting. For the 40 s
observed, polls for sites on a working back end returned `{"ok":false}` at
their timeout and the working back end received no requests. The expected
duration is the full 120 s, repeatable indefinitely.

With `--verify-port` the client cannot choose the port, but finding 1 still
lets it fill the pool’s queue with real requests.

Suggested fix: do not take the port from the URL (require `--verify-port` or
an allowlist of sites); shorten `backend_timeout`; give each site at most one
slot and serve waiting sites fairly.

### 5. Request bodies up to 16 MiB are held during polls

Connections use Cotamer’s default body limit of 16 MiB, and the request,
including its body, stays in `req_` for the whole poll (up to 300 s). Comet
never reads request bodies.

Measured: ten `POST /poll` clients, each with a 16 MiB body, held 215 MiB.

Suggested fix: `hp_.set_max_body_size(0)`, or a small limit, in the
`Connection` constructor.


Information leaks and misdirected requests
------------------------------------------

### 6. `/status` is public by default

Without `--status-port`, the main port serves `/status` (line 1755), with
`Access-Control-Allow-Origin: *` (line 1224). The response lists every
conference URL the server has seen and, for each connection, its site, event
ID, and `uuid`. With `--track-users` it also gives each connected user’s
email address.

Suggested fix: serve `/status` only on a status port, or only to loopback
peers.

`status_handler_user_cache` (line 1127) is currently disabled. It would add
users’ session cookies to this response, so it should not be enabled while
`/status` is reachable by clients.

### 7. Update token is sent to any local port a client names

Every back-end request carries `token=…` in its URL (lines 507–519), and
without `--verify-port` the client chooses the port (finding 4).

Reproduced: with `--token SECRET-TOKEN`, a poll for
`http://anything:PORT/x/` made the server send this to a plain listener on
that port:

    GET /x/api.php/trackerstatus?token=SECRET-TOKEN HTTP/1.1
    Host: anything:PORT

Any local user, or any other service on the host, can collect the token this
way and then forge `/update` requests.

The token is also exposed in three other places:

- on the command line, which other local users can read with `ps`;
- in the log at `--log-level 1` and above (lines 633, 654, 661, 679, 681);
- in the back end’s access log, as part of the request URL.

Suggested fix: fix the back-end port; read the token from a file or the
environment; send it in a header; leave it out of log lines.

### 8. Pooled back-end connections are reused across ports

The pool is one deque of connections shared by all sites (line 341), but each
site may use a different port. A kept-alive connection to one port is handed
to the next request whatever its site’s port.

Reproduced: after a poll for a site on port A, a poll for a site on port B
sent `GET /b/api.php/trackerstatus` with `Host: h:B` to the server on port A.
That server’s answer validated site B, and port B was never contacted.

Suggested fix: fix the back-end port, or key pooled connections by port.

### 9. User cache ignores the site

`lookup_user` matches cache entries on cookies alone (lines 771–778), so a
user verified for one site is reported for any other site that receives the
same cookies.

When a cache slot is reused, its `user` field keeps the previous occupant’s
email until the new check finishes (lines 797–801). A second request with the
same cookies during that window is labeled with the previous user.

The effect is limited to the `user` field in `/status` output.

Suggested fix: include the site in the cache key, and clear `user` when a
slot is reused.


Crash
-----

### 10. Deeply nested back-end JSON crashes the server

`parse_json` ends with `return j.is_discarded() ? json() : j;` (line 96). The
conditional expression copies `j`, and nlohmann’s copy constructor recurses
once per nesting level.

Reproduced: a back-end response of 2,000,000 `[` followed by 2,000,000 `]`
(4 MB, within the 16 MiB body limit) killed the server with SIGSEGV.

The back end is trusted, but finding 4 lets a client direct the request to
any local port, so any local HTTP service that can be made to return such a
body is enough. Update files (finding 12) reach the same code.

The same input in a URL parameter (`tracker_eventid` or `timeout`) is limited
by the 64 KB header limit to a depth of about 32,500. That did not crash this
build; a platform with larger stack frames or a smaller stack might differ.

Suggested fix: return `j` from an `if` statement so that it is moved, and
lower the back-end body limit, since real responses are small.


Local and startup problems
--------------------------

### 11. Privilege drop keeps supplementary groups

`set_userarg` calls `setgid` and `setuid` (lines 1492–1499) but never
`setgroups` or `initgroups`. A server started as root with `--user` keeps
root’s supplementary groups.

Also, `--user NAME` with no colon looks up a group called `NAME` rather than
using the user’s primary group.

### 12. Update-directory watcher mishandles unusual input

These apply to `--update-directory` on Linux (lines 1337–1369). Whoever can
write to the directory is already trusted to post updates, so these matter
mainly when that is a shared account such as the web server’s.

- Events with `len == 0` (queue overflow, or the watch being removed) have no
  name, but the code passes `x->name` to `openat`. That reads whatever follows
  the event header: the next event, stale data, or bytes past the end of the
  buffer.
- After a queue overflow the directory is not rescanned, so those updates are
  lost.
- `openat` uses neither `O_NONBLOCK` nor `O_NOFOLLOW`. Opening a FIFO placed
  in the directory blocks the whole server.
- The file is read with blocking calls and no size limit.
- The `conference` member is not validated. An empty string reaches
  `url_.back()` on an empty string in the `Site` constructor (line 397), which
  is undefined behavior.

### 13. Daemon mode closes fds 0–2 without reopening them

`maybe_fork` closes standard input and output, and standard error unless it
is the log (lines 1463–1468). The next sockets opened take those numbers, so
anything a library writes to standard error, such as an abort message, goes
to a client or back-end connection instead.

Suggested fix: `dup2` a `/dev/null` descriptor onto each. The child also
keeps its controlling terminal; `setsid` would detach it.

### 14. `--log` open failure is silent

The check after opening the log is `logf_stream.bad()` (line 1646). A failed
`open` sets `failbit`, not `badbit`.

Reproduced: `--fg --log /nonexistent-dir/comet.log` started and ran with no
error message and no log.

Suggested fix: test `!logf_stream.is_open()`.

### 15. An fd limit of 100 or less gives a connection limit of 0

When the open-file limit is 100 or less, `connection_limit` is set to 0 (lines
1726–1730), and the listener then sheds a connection on every accept (line
1300).

Reproduced: with `--nfiles 100` the startup line reports `0 connection limit`,
and a waiting poller was answered and closed as soon as a second client
connected.

This behavior predates the port to Cotamer.

### 16. `--nfiles` is applied after `--user`

`open_limit` raises the hard limit only when the effective user is root (line
1512), but `main` calls it after `set_userarg` has dropped root (lines
1715–1724). With both options, a value above the hard limit cannot take
effect.

### 17. A stale PID file blocks restart

The PID file is reset to `0` only by the `atexit` handler. After SIGINT, a
crash, or SIGKILL it still holds a PID, and the next start fails with `File
exists` (lines 1669–1671). The running server holds no lock on the file, so
the `flock` at startup cannot tell a live server from a dead one.

Suggested fix: have the server hold a lock on the PID file while it runs, and
treat an unlocked file as stale.


Notes
-----

Without `--token`, `/update` accepts requests from any client that can reach
the port. A client can then set any site’s event ID, which wakes that site’s
pollers; the next validation corrects it. The README does not mention this.

When a pooled connection returns a response that is not `ok`, `Site::send`
retries on a new connection (lines 674–677). A genuine `{"ok":false}` answer
is therefore requested twice.


Checked and found sound
-----------------------

- Connection lifetime: `delete this` in `handler`, the `user_task_` member,
  and connections closed by `clear_one` while a request is being received.
- The per-state connection lists and reuse of fd numbers in `Connection::all`.
- SIGPIPE: Cotamer sends with `MSG_NOSIGNAL` and sets `SO_NOSIGPIPE`.
- Parsing of the `poll` and `timeout` parameters.
- Waiter lists on a quiet site: resident memory stayed flat over 42,000 polls
  that timed out and 40,000 that the client abandoned.
- `strip_cookie_value`: about 3 ms for a worst-case 64 KB header.
- Header and request-target injection into back-end requests: Cotamer rejects
  invalid characters, and the resulting exception is handled.
