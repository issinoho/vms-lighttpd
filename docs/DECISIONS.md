# Decisions

Each entry: the decision, its status, the alternatives considered and the evidence.

## D0. Repository method: release tarball + patches + overlay (as the sibling ports)

**Status:** approved by the user (2026-10-07).

Same layout and tooling as vms-curl / vms-mariadb: `upstream.conf` pins lighttpd's signed
release tarball, `patches/` changes upstream files, `overlay/` adds ours, `tools/vms.sh` runs
everything on the nodes. A fork of lighttpd1.4 on GitHub was not chosen: rebasing a short
patch series on each release is simpler and keeps the VMS delta visible.

## D1. Which server: lighttpd 1.4.x

**Status:** approved by the user (2026-10-07).

Requirements: HTTPS with VSI SSL3 (OpenSSL 3.0); PHP from VSI's PHP kit (8.1) good enough
for phpBB 3.3.x; light, stable, fast; x86-64 required, IA64 a bonus.

Platform facts (vms-mariadb's x86 probes, `docs/probes-x86-cc.txt` there): no `fork`, no
`posix_spawn`, no epoll; `poll`, `socketpair`, `writev`, `mmap`, non-blocking `accept`,
IPv6 work. Process creation is slow on VMS, so PHP must not start a process per request.

| Candidate | For | Against |
|---|---|---|
| **lighttpd 1.4.85** | One process with an event loop; `poll` backend. Since 1.4.70 a native Windows build puts process creation behind `fdevent_createprocess()` and builds without fork (`fdevent_fork_execve` has a no-fork `#else`). Modules can be linked statically (`LIGHTTPD_STATIC`). Pure C, ~110 kLOC, few dependencies (OpenSSL, PCRE2, zlib: all available). FastCGI to external `host:port` backends. Built-in HTTP/2. | Uses some C11 (`static_assert` with a fallback in `ck.h`, one `_Alignas`); configure is CMake/meson/autotools, none usable on VMS (D3). |
| nginx | Best known, fastest on Unix. | Its production model needs `fork` (master and workers), shared memory across processes (`MAP_ANON|MAP_SHARED` zones) and Unix signals for control. Single-process mode (`master_process off`) is for development only. Its Windows port is Win32 API code and can't be reused. Its shell `configure` would have to be cross-run. Much bigger port, and the multi-worker speed would not carry over. |
| Apache httpd 2.4 (current) | Familiar to CSWS users; mod_php exists. | Needs APR, which has no maintained VMS port (VSI keeps its own); heavy; it's what we are replacing. |
| CivetWeb (VSI ships 1.17) | Already on the node. | PHP only as plain CGI, one process per request: slow on VMS. No FastCGI. |
| H2O, Caddy, OpenLiteSpeed | Modern. | libuv/epoll/kqueue, Go, or C++ with Linux-specific I/O: far from VMS. |
| WASD (native VMS) | Mature, runs on x86, persistent PHP. | Not a port of a mainstream server; it is our **performance baseline**, not the target. |

## D2. Compiler: VSI C, not clang

**Status:** proposed (2026-10-07); confirm with the Phase 0 probes and the first compile.

lighttpd is pure C. VSI C (V7.7 on x86, ILP32 by default) shares an ABI with VSI SSL3's
`*_SHR32` images, the vms-zlib and vms-pcre2 install trees and every other VSI C sibling,
exactly as vms-curl links them. clang on x86 is LP64 (vms-mariadb D4), which would need
SSL3's 64-bit images and a `long` audit (vms-mariadb D9) and clang builds of zlib/PCRE2.
VSI C is also the same compiler family on IA64, so IA64 comes almost for free.

lighttpd's CMake/meson set C11, but its use of C11 is light: `static_assert` already
falls back to a runtime assert in `ck.h`, `_Alignas` appears once, `__builtin_expect` and
`__has_builtin` have fallbacks in `first.h`. Expect a small patch or two.

Fallback: clang on x86 only, with SSL3's 64-bit images.

## D3. Configuration: a hand-maintained config_vms.h, no configure run

**Status:** proposed (2026-10-07).

lighttpd's configuration is about 60 header/function checks (`probes/headers.list`,
`probes/functions.list`), and most answers are fixed for VMS. A hand-written
`overlay/vmsport/config_vms.h`, with every `HAVE_*` traced to a probe result, is simpler than
replaying CMake checks (vms-mariadb D1/D8) or running autoconf under GNV (vms-grep, 50-70
min). The build is `vmsport/BUILD.COM` + `DESCRIP.MMS` (MMS ships with VMS).

## D4. PHP: a persistent FastCGI pool of php-cgi processes

**Status:** proposed (2026-10-07). Phase 0 (x86, 2026-10-07): `PHP$ROOT` (system logical; briefly `PHP_ROOT` on 2026-10-07,
`[SYS0.SYSCOMMON.APACHE.PHP.]`) is PHP 8.1.23 built 13-Sep-2023; `PHP$ROOT:[BIN]PHP_CGI.EXE`
is the `cgi-fcgi` SAPI and has `-b <address:port>` (FastCGI server mode). opcache is
`PHP$ROOT:[EXTENSIONS]PHP_OPCACHE.EXE`, not loaded by the system `PHP.INI`; the pool will use
its own ini. An older VSI 8.0 kit also sits in `SYS$COMMON:[PHP]` (unused). IA64 (PHP
installed there on 2026-10-07): VSI's 8.0.10 kit, `PHP$ROOT:[CSWS]PHP-CGI.EXE` (`cgi-fcgi`),
opcache built in. See docs/PHASE0.md.

N detached `php-cgi -b 127.0.0.1:<port>` processes (`PHP_FCGI_CHILDREN=0`, which needs no
`fork`), started and restarted by a DCL procedure; lighttpd's `fastcgi.server` lists all
N as hosts and balances over them. No process starts per request. lighttpd does not spawn
backends itself (`bin-path`). `probes/r_spawn.c` shows it could: a listening socket
reaches a `vfork`+`execve` child, as an inherited fd or as stdin. We still use the external
pool, because each spawn costs ~60 ms on the x86 VM and the pool keeps process control
in DCL.

Rejected: plain CGI (a process per request); embedding libphp in lighttpd (no upstream SAPI
for it; VSI's MOD_PHP.EXE is tied to Apache's module ABI).

## D5. phpBB's database: our vms-mariadb server

**Status:** approved by the user (2026-10-07).

Tests our ports together. Needs PHP's `mysqli`. Phase 0 (x86): PHP 8.1.23 has `mysqli`,
`mysqlnd` and `pdo_mysql` built in (`php -m`), and the vms-mariadb server (`MARIADBD_3306`)
listens on port 3306. So phpBB runs on x86 against it, over TCP to 127.0.0.1:3306.
Fallbacks if needed: `PHP_SQLITE3.EXE` / `PHP_PDO_PGSQL.EXE` are in `PHP$ROOT:[EXTENSIONS]`.
IA64's PHP 8.0.10 loads `mysqli`/`pdo_mysql` from `PHP$ROOT:[LIB.EXTENSIONS]` when its ini
names them, so it could use the x86 server over TCP. But it has no gd or mbstring, so the
full phpBB test runs on x86.

## D6. Dependencies: build vms-zlib and vms-pcre2 into this work directory

**Status:** proposed (2026-10-07).

Neither node has a vms-zlib or vms-pcre2 install tree in this work directory or a sibling
one. PCRE2 is needed for lighttpd's regex conditionals and mod_rewrite, which phpBB uses;
zlib for mod_deflate. Build both with their own repos' tooling into
`<workdir>.ZLIB-1_3_2.INSTALL_<arch>]` and `<workdir>.PCRE2-10_49.INSTALL_<arch>]` on each
node. x86 also has a `zlib.h` in the default include path, origin unknown; we don't use it, so
the zlib version stays pinned.

## D7. Connection capacity comes from process quotas

**Status:** finding (2026-10-07); acting on it is Phase 5.

`r_net2`: every socket uses BYTLM. Our accounts reach 168 (x86, BYTLM 498784) and 44 (IA64,
BYTLM 127040) concurrent connections; FILLM (1000 / 150) is the fd limit
(`sysconf(_SC_OPEN_MAX)`), and the CRTL has no `getrlimit`. The server's account needs high
BYTLM and FILLM. IA64's system CHANNELCNT is 512, which caps one process at about 250
connections unless SYSGEN is changed. lighttpd's `server.max-connections` must be set below
the quota-derived limit; the startup procedure computes it.

## D8. Files that are not stream-LF: buffered read, chunked, with a warning

**Status:** approved by the user (2026-10-07); to implement in Phase 2 with the static-file
tests.

`r_files`: only stream-LF and UDF files have `st_size` equal to the bytes `read()` returns.
For fixed, variable and stream-CRLF files lighttpd must not take Content-Length from
`st_size` or `mmap()` the file: read them through the CRTL (which converts records),
send the response chunked, and log a warning naming the file once. Rejected: refusing them
(500): friendlier to serve, and the warning tells the admin to `CONVERT` the file.

## D9. Phase 1 build notes

**Status:** record (2026-10-08).

- Compile flags: `/NAMES=(AS_IS,SHORTENED)/FLOAT=IEEE`, `_LARGEFILE`, `_USE_STD_STAT`,
  `_POSIX_EXIT`, `_SOCKADDR_LEN`; no `_XOPEN_SOURCE*` (PORTING_LOG #1-2).
- Include directories in UNIX form so relative includes resolve (PORTING_LOG #3).
- The process-creation path (`fdevent_fork_execve` via `vfork`+`execve`) is **not** written
  yet: nothing built needs it (no mod_cgi, PHP is an external FastCGI pool, D4). Without
  `HAVE_FORK` it returns -1, so `bin-path` and piped logs fail cleanly.
- Not yet looked at: `server.upload-dirs` defaults to `/var/tmp` (absent on VMS);
  `__FILE__` in log lines is a full VMS file spec; `-V` loses its feature list when run
  with `/OUTPUT=` (write() then printf()).

D8 as built (2026-10-08, patch 0008): non-Stream_LF/UDF files up to 32 MB are read through
the CRTL and sent from memory **with their exact Content-Length** (Range/ETag still work),
rather than chunked; larger ones are refused with 500 and a log entry. One warning per file.

## D10. TCP throughput (first measured ~50-130 KB/s; see "D10 revisited": mostly the client)

**Status:** finding (2026-10-08), reported to the user; outside the port.

Phase 2 downloads crawled. Measured with `probes/r_blast.c` (sends 10 MB from memory, blocking
or poll()-driven, optional SO_SNDBUF): x86 → WSL 55-86 KB/s, IA64 → WSL 70-80 KB/s, x86 →
Windows directly 71 KB/s, x86 loopback (VMSCURL client) 90 KB/s, OpenSSH sftp download from
x86 46 KB/s; a 256 KB or 1 MB SO_SNDBUF changes nothing. lighttpd matches these (2 MB in
16-50 s). Files read at ~35 MB/s and `poll()`/`TCP_NODELAY` behave (`r_pollout`,
`r_nodelay`, `r_fileread`), so the limit is the TCP/IP stack configuration on these systems
(`sysconfig -q inet`: tcp_sendspace/recvspace 61440, delayed ACK on, tcp_cwnd_segments 2,
mssdflt 536, SACK/timestamps off) or the hosts' network setup; tuning it is a system change
for the user. Consequences: tests move 2 MB, not 100 MB; Phase 4 benchmarks must compare
servers on the same node and network, and will be dominated by this limit for large pages.

D4 as built (2026-10-08): `vmsport/php/php_pool.com START|STOP|STATUS [count] [base-port]
[pool-dir] [php-root] [max-req]` starts detached `LTPHP_<port>` processes running
`PHP_CGI.EXE -c <pool>PHP.INI -b 127.0.0.1:<port>` in a DCL restart loop, with explicit
quotas; `vmsport/php/php.ini` is the pool's ini (opcache needs `opcache.lockfile_path`
on VMS; no `/tmp`). PHP's own recycling (`PHP_FCGI_MAX_REQUESTS`) is off by default: it
drops requests queued on the exiting process (PORTING_LOG #22). A killed PHP process costs
no requests: lighttpd marks the backend down and uses the others; `START` again restarts
only the missing ones.

## D11. Which PHP on each node

**Status:** approved by the user (2026-10-08) for x86; IA64 follows the same default.

Both nodes now have two logical names. x86: `PHP_ROOT` = `[SYS0.SYSCOMMON.APACHE.PHP.]`,
PHP **8.1.23** (mysqli, gd, mbstring built in); `PHP$ROOT` = VSI's PHP 8.0.10 kit (no
mysqli on x86). The user chose `PHP_ROOT` for the pool, overriding the earlier
"`PHP$ROOT` first" rule (which still applies to the recon script). IA64 (reinstalled during
Phase 3): `PHP_ROOT` = `DKA800:[PHP.]`, PHP **8.0.29**, same layout and built-ins as the
x86 8.1 kit; `PHP$ROOT` points to a directory that no longer exists. `php_pool.com`
defaults to `PHP_ROOT`; `php-vsi80.ini` covers VSI's 8.0 kit layout if wanted.

D10 revisited (2026-10-08, user-approved runtime experiments, `tools/tcptune.sh`, all
settings restored afterwards): one at a time, `tcpnodelack=1`, `tcp_cwnd_segments=10`,
256 KB send/recv space, SACK + timestamps, and all together, measured with `r_blast`
(KB/s, 20 s):

| | x86 loopback | x86 LAN | IA64 loopback | IA64 LAN |
|---|---|---|---|---|
| baseline | 97 | – | 457 | 1,111 |
| tcpnodelack=1 | – | – | 458 | 663 |
| cwnd 10 | 98 | 1,393 | 453 | 761 |
| 256 KB space | 100 | – | – | 725 |
| SACK + ts | 99 | 1,117 | 458 | 621 |
| all | 98 | – | 457 | – |

(– = no reading.) No setting helps; the defaults stay. The LAN figures are 10-20x the
Phase 2 ones because the WSL/Windows client was short of memory then (Claude Code had to
stop a job for low memory; after the user freed memory the same probe moved 0.6-1.4 MB/s).
So D10's ~50-130 KB/s was mostly the client, not VMS. x86 loopback stays ~98 KB/s whatever
the TCP settings (IA64: ~457 KB/s): a property of the x86 VM or of VMSCURL writing to NLA0:
there, not TCP tuning; it does not affect serving remote clients. `tools/vms_tcpdiag.com`
is the read-only diagnosis (settings, NICs, `netstat -s`).

## D12. Running lighttpd as a service

**Status:** approved by the user (2026-10-08).

- **Account** `LIGHTTPD` (new UIC), batch access only, `TMPMBX,NETMBX`, quotas for a
  network server: FILLM = CHANNELCNT - 64 (at most 2000; lighttpd's fd limit, patch 0001),
  BYTLM = FILLM x 3500 (each socket takes ~3 KB, Phase 0). The PHP pool runs under it too.
  Created/updated by `VMSLIGHTTPD$CONFIGURE.COM` (as SYSTEM), with the data tree (CONF, LOGS,
  HTDOCS, PHP, TMP) and `SYS$MANAGER:VMSLIGHTTPD$CONFIG.COM`.
- **Start** as vms-mariadb D15 route (a): `VMSLIGHTTPD$CONTROL START` submits
  `VMSLIGHTTPD$BOOT` with `SUBMIT/USER=LIGHTTPD`; the job starts the pool and
  `RUN/DETACHED/AUTHORIZE` LOGINOUT for the server (process `VMSLIGHTTPD`).
- **Ports < 1024**: VMS TCP/IP requires SYSPRV, OPER or BYPASS (`probes/r_bindpriv.c`).
  `LIGHTTPD.EXE` is installed `/PRIVILEGED=OPER`; patch 0014 disables every privilege but
  `TMPMBX,NETMBX` right after the listeners are bound (verified: the running server's
  CURPRIV is `TMPMBX,NETMBX`). As after `setuid()` on Unix, this guards against mistakes, not
  against code that re-enables privileges with $SETPRV. Default port 80 (user's choice); on
  x86 it needs Apache off port 80.
- **Stop / rotate**: `LIGHTTPD_SIGNAL.EXE` sends C RTL signals (DCL cannot): SIGTERM for a
  graceful stop (STOP/ID after 30 s), SIGHUP to reopen logs after `ROTATE` creates new
  Stream_LF versions (then PURGE/KEEP). Both verified against the test server.
- **PCSI product name `LIGHTTPD`**: `VMSLIGHTTPD` makes a 40-character kit name and PCSI
  allows 39; VSI ships no lighttpd. Logical names, directories and procedures keep the
  `VMSLIGHTTPD` prefix. Kit version V1.4-85E1.

## D13. PHP for OpenVMS (vms-php, PHP 8.5) as the pool's PHP

**Status:** approved by the user (2026-10-18, release vms3).

The live board moved from VSI's PHP 8.1 kit (`PHP_ROOT`) to PHP for OpenVMS 8.5
(vms-php, product VMSPHP, `VMSPHP$ROOT`) on 2026-10-17. That PHP needs a different pool
`PHP.INI`:
- opcache is built in, so no `zend_extension` or `extension_dir`;
- `opcache.file_cache` in the pool directory's `[.OPCACHE]`, owned by the service account
  (vms-php #61: PHP checks it with `access()`, which ignores ACLs);
- `openssl.capath = "VMSPHP$ROOT:[ETC.CERTS]"`, the kit's CA certificates;
- `mysqli.default_host = 127.0.0.1`.

So in `vms3`:
- the kit adds the template `[CONF]PHP-VMSPHP.INI`;
- `VMSLIGHTTPD$CONFIGURE` picks it when the PHP root holds vms-php's `[ETC]PHP-POOL.INI-DIST`,
  creates `[PHP.OPCACHE]` with the data tree, and offers `VMSPHP$ROOT` as the default PHP root
  when it is defined;
- `PHP_POOL.COM` creates `[.OPCACHE]` with the pool's other directories.

The 8.1 and 8.0 templates are unchanged.

Alternatives considered:
- One template with commented lines for each PHP: the site would have to edit it by hand,
  where configure can choose.
- Asking which PHP: the PHP root already says which kit it is.

## D14. OpenVMS Alpha (AXPVMS)

**Status:** the user's choice (2026-11-14): pcre2, then lighttpd, on the Alpha, so that
vms-steward can be served there.

- **Node:** AXPBOX, an AlphaServer DS10L under Charon-AXP, OpenVMS V8.4-2L2, VSI C V7.4-002,
  TCP/IP V6.0-31, SSL3 V3.0-22, MMS V4.0-5 (`docs/env-alpha.txt`). zlib and pcre2 come from
  the vms-zlib and vms-pcre2 Alpha install trees in the same work directory.
- **Floating point:** VSI C on Alpha defaults to VAX G_FLOAT, where IA64 and x86-64 are IEEE;
  `BUILD.COM` compiles with `/FLOAT=IEEE_FLOAT/IEEE_MODE=DENORM_RESULTS` there (the family's
  rule: a C float passed as IEEE to an RTL routine is otherwise misread; vms-steward's
  probe_hold waited 0.02 s for 20). Alternatives: leave G_FLOAT (lighttpd hardly uses floats,
  but the family is consistent and nothing gains from it).
- **Batch, not interactive:** the Alpha's interactive SSH output is unreliable (commands run,
  output lost, sessions that never start), so `build.sh`, `kit.sh`, `recon.sh` and `probe.sh`
  use `vms.sh batch` when the node's architecture is ALPHA; `vms.sh` is vms-pcre2's (it retries
  a command that never started). The other nodes are unchanged.
- **Probes:** `probe.sh` sends only the probes that run by themselves (r_files, r_net,
  r_net2, r_proc, r_spawn, s_*), and empties the remote probe directory first:
  `vms_probe.com` compiles and runs every R_*.C it finds there, and a stale `r_blast.c` (a
  server waiting for a client) hung two runs for over half an hour each.
- **What the probes found** (`docs/probes-alpha.txt`, against IA64): spawning works and
  costs 31-51 ms (IA64 9); r_files ran to its end (on IA64 it ACCVIOed in fopen); TLS
  through SSL3 3.0.22 works; concurrent connections stop at the batch job's BYTLM; a 1 GB
  malloc fails (page file quota); binding `[::]` gives EINVAL, so test configurations bind
  0.0.0.0.
- **Result:** `build.sh alpha`: 70 compiles, no warnings, `LIGHTTPD.EXE` and
  `LIGHTTPD_SIGNAL.EXE`; the Phase 2 test server on 18080/18443: `test_http.sh alpha`
  24 passed, 0 failed. PHP was not tested (none for Alpha in this family).

## D15. The PHP pool runs at base priority 2

**Status:** approved by the user (2026-11-19), after an incident on the x86 node.

- **Incident:** a distributed scraper (about 350 phpBB requests in 8 minutes, nearly every
  one from a different IP, rotating browser user agents, a forged Referer, mostly
  `viewforum.php` and `search.php`) kept the four `LTPHP_190xx` processes busy. They used
  ~1,120 CPU-seconds in 623 s on the node's 2 CPUs (~3 CPU-s a page), evenly split, and
  ran at base priority 4, like SSHD and interactive users: ssh logins timed out in the
  banner exchange and lighttpd logged "connection limit reached" every 1-2 s. The pool was
  stopped by hand.
- **Change:** `PHP_POOL.COM` creates each `LTPHP_<port>` with `RUN/DETACHED/PRIORITY=2`.
  Lowering a base priority needs no privilege (raising needs ALTPRI). PHP still gets every
  idle cycle; it loses only to processes that want the CPU, so the node and the server's
  static files stay responsive and PHP pages slow down under a flood instead.
- **Alternatives:** fewer PHP processes (caps throughput when the node is otherwise idle,
  and four processes at priority 4 still starve at 2); per-IP rate limiting in lighttpd
  (useless against hundreds of addresses); CPU limits (`/CPU_LIMIT` ends the process, not
  throttles it). Making the priority a parameter: not needed yet. Throttling the scraper
  itself belongs in front of the server (a challenge proxy) and in phpBB (guest search off,
  search flood interval), which are site settings, not the port's.

## D16. Daily log rotation as a self-resubmitting batch job

**Status:** approved by the user (2026-11-19). On the x86 node `access.log` had not been
rotated since 2026-10-08 and had grown to 203,765 blocks (~100 MB).

- **`VMSLIGHTTPD$ROTATE.COM`** (new, in the kit): the batch job queues its own next run,
  then runs `VMSLIGHTTPD$CONTROL ROTATE`. It requeues *before* rotating, so a failed
  rotation does not end the schedule; with the server down, ROTATE only says so. Before
  submitting it looks at the caller's own jobs in every queue (generic ones included) and
  submits nothing if another `VMSLIGHTTPD_ROTATE` is queued, so repeated STARTs never stack
  jobs. Log: `LOGS:ROTATE.LOG`, purged to `vmslighttpd_keep_logs`.
- **Who queues it:** `VMSLIGHTTPD$BOOT` (`ROTATE SCHEDULE`), after starting the server. BOOT
  already runs as the service account, so START needed no change and the job runs as that
  account with no privilege: it owns the logs and the LOGS directory, `VMSLIGHTTPD$CONFIG.COM`
  is world-readable, and the server it sends SIGHUP to has its UIC. Run by another user,
  SCHEDULE submits `/USER=<account>` (CMKRNL).
- **Settings** (written by CONFIGURE; defaults apply when an older CONFIG.COM lacks them):
  `vmslighttpd_rotate_time` (`00:05`; `""` turns it off) and `vmslighttpd_batch_queue`
  (`SYS$BATCH`). Daily, with the existing `vmslighttpd_keep_logs` (7), keeps a week; daily
  files stay small enough to SEARCH (in the scraper incident 10 minutes made 1,479 blocks).
- **STOP leaves the job queued:** it is harmless while the server is down, and the next
  START finds it rather than adding another.
- **Alternatives:** a SYSTEM-owned job (needs privileges the account does not); rotating
  inside lighttpd (it has no rotation; upstream relies on logrotate and SIGHUP, which is what
  ROTATE does); rotating by size (needs a polling job); weekly (files 7x larger).

- **The job runs a stub, not the kit's procedure** (2026-12-03): a queued job holds its
  command file by file ID, so the vms7 install on x86 (29-Nov-2026 09:14) left the job queued
  for that night pointing at a deleted `VMSLIGHTTPD$ROTATE.COM;1`. A RESTART after the install
  found that job and queued nothing ("already queued"); at 00:05 it failed (`Error opening
  primary input file SYS$INPUT`, `File not found`) before it could requeue, and the logs went
  unrotated until a reboot on 3-Dec (`access.log;7`, 59,974 blocks). SCHEDULE now writes
  `[.LOGS]VMSLIGHTTPD_ROTATE_JOB.COM`, which only runs `@VMSLIGHTTPD$ROOT:[COM]VMSLIGHTTPD$ROTATE`
  by name, and queues that; no install touches it. A queued `VMSLIGHTTPD_ROTATE` on any other
  file (from an older kit) is deleted and replaced. Tested on x86 against test jobs: an old-style
  job replaced by a stub job; a second SCHEDULE says "already queued". Checking the queued file's
  ID instead was rejected: a reinstall makes a new `;1` under the same name, which a lookup by
  name cannot tell from the old one.

## D17. No writev() on VMS: lighttpd writes each chunk with write()

**Status:** approved by the user (2026-11-20), for vms5.

- **Symptom:** under load the x86 server logged `(network_write.c.119) write() N: operation in
  progress` (32 by 10:00 on 2026-11-20, rising and falling with the scraper of D15) and dropped
  each such connection: `network_write_error()` retries only EAGAIN/EWOULDBLOCK/EINTR.
- **Cause** (`probes/r_wrinprog.c`, x86, VSI C V7.7-003, OpenVMS E9.2-4): the CRTL's
  `writev()` on a non-blocking TCP socket is all-or-nothing (it never writes partially; one
  larger than the 64 KB send buffer never succeeds), and about a third of its failures
  return -1 without setting errno (496 of 1,500 calls; the other 997 set EWOULDBLOCK).
  errno then still holds EINPROGRESS: a non-blocking `connect()` returns it every time on
  VMS, and lighttpd makes one to the PHP pool for each request. `write()` is correct on
  loopback and over the LAN: partial writes, then EWOULDBLOCK; EPIPE after a reset or close;
  ENOTCONN while a connect is pending; errno always set. The Alpha (VSI C V7.4-002, OpenVMS
  V8.4-2L2) behaves the same: no partial writev(), 499 of 1,500 calls -1 without errno.
- **Change:** `HAVE_WRITEV` is no longer defined in `overlay/src/config.h`. Only
  `network_write.c` uses it; without it `NETWORK_WRITE_USE_WRITEV` is off and memory chunks go
  out one `write()` each (`network_write_mem_chunk`). Temporary files use `pwritev()`, which
  was never enabled (`HAVE_PWRITEV`). No upstream file changes.
- **Cost:** a response made of several memory chunks (headers + body pieces) takes one system
  call per chunk instead of one in all; lighttpd's write loop already handles that.
- **Alternatives:** a patch in `network_writev_mem_chunks()` that clears errno before
  `writev()` and treats -1 with errno 0 as EAGAIN (keeps a call that cannot write partially,
  so a writev larger than the send buffer would wait for POLLOUT for ever); a wrapper that
  emulates writev() with write() (more code for what lighttpd already does without it).
