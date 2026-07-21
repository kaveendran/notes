# I/O Multiplexing — How One Thread Serves 100,000 Clients

> **I/O multiplexing** = asking the kernel to watch *many* file descriptors (sockets) at once and tell you which ones are ready, so a **single thread** can serve thousands of connections without blocking on any one of them. It is *the* mechanism behind Redis, Nginx, Node.js, and every modern event-driven server.

This note answers the question the [[REDIS]] note hand-waves in §3: *how exactly does one thread handle 10,000 concurrent TCP connections?*

---

## 1. The Problem (The Why)

A network server's job: accept connections, read requests, compute, write responses. The catch: **network I/O is slow and unpredictable**. A client might send its request bytes now, in 200 ms, or never. So what does your server thread do while waiting?

### Naive approach #1: Blocking I/O, one connection

```c
int fd = accept(listen_fd, ...);   // blocks until a client connects
read(fd, buf, sizeof(buf));        // blocks until THIS client sends data
write(fd, response, len);          // blocks until kernel buffer accepts it
```

`read()` **parks the thread** until data arrives. While waiting for client A, clients B–Z get nothing. One connection at a time. Useless.

### Naive approach #2: Thread (or process) per connection

The classic Apache model: spawn a thread per client; each thread blocks on its own `read()`.

It works — until it doesn't:

| Cost | Why it hurts |
|------|--------------|
| **Memory** | Each thread needs a stack (~1 MB default on Linux). 10,000 connections ≈ 10 GB of stacks doing *nothing* but waiting. |
| **Context switching** | The kernel scheduler must juggle 10k threads. Each switch burns ~1–10 µs and trashes CPU caches. |
| **Synchronization** | Threads sharing state need locks → contention, deadlocks, bugs. |

This is the famous **C10K problem** (Dan Kegel, 1999): thread-per-connection collapses around 10k concurrent connections. The fix wasn't more threads — it was a different question.

### The reframe

> Don't ask the kernel: *"block me until **this** socket has data."*
> Ask the kernel: *"here are **10,000** sockets — wake me when **any** of them has something to do, and tell me **which**."*

That is I/O multiplexing. One thread, one syscall, the kernel does the watching. Waiting is free — sleeping sockets cost nothing.

---

## 2. Prerequisites: fds, readiness, non-blocking sockets

Three ideas the whole model rests on:

1. **Everything is a file descriptor (fd).** On Unix, a TCP connection is just an integer fd. The listening socket is an fd too — a new incoming connection makes the *listening* fd "readable" (ready for `accept()`).

2. **Readiness, not data.** The kernel maintains per-socket buffers. "Readable" = the receive buffer has bytes (or the peer closed). "Writable" = the send buffer has room. Multiplexing APIs report **readiness**; you still do the `read()`/`write()` yourself.

3. **Non-blocking mode** (`O_NONBLOCK`). With multiplexing you set every socket non-blocking: `read()` returns whatever is available immediately, or fails with `EAGAIN` instead of parking the thread. This guarantees the event loop **never blocks anywhere except the multiplexing call itself**.

```c
fcntl(fd, F_SETFL, O_NONBLOCK);   // Redis does this for every client socket
```

---

## 3. The Evolution: select → poll → epoll

The interface evolved three times, each fixing the previous one's scaling flaw.

### 3.1 `select()` (1983, BSD) — the original

```c
fd_set readfds;
FD_ZERO(&readfds);
FD_SET(fd1, &readfds); FD_SET(fd2, &readfds);   // build the watch list
select(maxfd + 1, &readfds, NULL, NULL, &timeout);  // sleep until something's ready
// kernel OVERWRITES readfds with only-the-ready fds
for (fd = 0; fd <= maxfd; fd++)
    if (FD_ISSET(fd, &readfds)) handle(fd);     // scan ALL fds to find ready ones
```

| Flaw | Consequence |
|------|-------------|
| fd set is a fixed bitmap, capped at `FD_SETSIZE` = **1024** | Hard ceiling on connections |
| The set is **destroyed** on return | Rebuild + re-copy the whole set into the kernel **every call** |
| Returns "something is ready," not *what* | **O(n)** scan over all fds in userspace, every wakeup |
| Kernel also scans all fds internally | **O(n)** in the kernel too |

### 3.2 `poll()` (1986, SVR4) — removes the 1024 cap, keeps the O(n)

```c
struct pollfd fds[N];                 // array, not bitmap → no 1024 limit
fds[0] = (struct pollfd){fd1, POLLIN, 0};
poll(fds, N, timeout_ms);
for (i = 0; i < N; i++)
    if (fds[i].revents & POLLIN) handle(fds[i].fd);   // still scan everything
```

Better struct, no fd ceiling, the set isn't destroyed — but you still pass the **full array** in on every call and scan the **full array** on every return. With 100k mostly-idle connections, you burn CPU iterating 100k entries to find the 50 that are active.

### 3.3 `epoll` (2002, Linux 2.5.44) — the fix that enabled C10M

The key insight: the watch list barely changes between calls — so make it **stateful, inside the kernel**. Register an fd once; the kernel remembers it and reports **only the ready ones**.

```c
int epfd = epoll_create1(0);                       // 1. kernel-side watch set (itself an fd!)

struct epoll_event ev = {.events = EPOLLIN, .data.fd = client_fd};
epoll_ctl(epfd, EPOLL_CTL_ADD, client_fd, &ev);    // 2. register ONCE per connection

struct epoll_event ready[MAX_EVENTS];
int n = epoll_wait(epfd, ready, MAX_EVENTS, -1);   // 3. sleep; returns ONLY ready fds
for (int i = 0; i < n; i++)
    handle(ready[i].data.fd);                      // no scanning — O(ready), not O(watched)
```

Internally: a red-black tree holds the watched fds; when a NIC interrupt marks a socket ready, the kernel's callback appends it to a **ready list**. `epoll_wait` just drains that list.

| | `select` | `poll` | `epoll` |
|--|----------|--------|---------|
| Max fds | 1024 | unlimited | unlimited |
| Pass watch set per call? | yes (and rebuilt) | yes | **no — registered once** |
| Kernel cost per wait | O(n) scan | O(n) scan | **O(1)** (ready list) |
| Userspace cost per wake | O(n) scan | O(n) scan | **O(ready)** |
| 100k idle conns, 100 active | scan 100k | scan 100k | **touch 100** |
| Portability | everywhere | everywhere | **Linux only** |

The platform equivalents (same idea, different APIs):

| OS | API | Used by Redis? |
|----|-----|----------------|
| Linux | **epoll** | ✅ first choice |
| macOS / BSD | **kqueue** (also watches files, signals, timers) | ✅ |
| Solaris | **evport** | ✅ |
| Windows | **IOCP** (completion-based — see §7) | (Redis on Windows via memurai/WSL) |
| anywhere | select | ✅ last-resort fallback |

### Level-triggered vs edge-triggered (epoll's two modes)

- **Level-triggered (LT, default):** "fd is readable" is reported **every** `epoll_wait` while unread bytes remain. Forgiving — read some now, get reminded later. *Redis uses LT.*
- **Edge-triggered (ET, `EPOLLET`):** notified only on the **transition** not-ready → ready. Fewer wakeups, but you **must** loop `read()` until `EAGAIN` or you silently strand bytes forever. Sharp tool — Nginx uses it; most code shouldn't.

---

## 4. The Event Loop (Reactor Pattern)

Multiplexing is the syscall; the **event loop** is the program structure around it. Together they form the **Reactor pattern**:

```
            ┌───────────────────────────────────────────────┐
            │                EVENT LOOP (1 thread)           │
            │                                                │
            │   ┌─────────────────────────────────────┐      │
            │   │ 1. epoll_wait()  ← the ONLY place    │      │
            │   │    the thread ever sleeps            │      │
            │   └──────────────┬──────────────────────┘      │
            │                  │ ready events                 │
            │                  ▼                              │
            │   ┌─────────────────────────────────────┐      │
            │   │ 2. dispatch: for each ready fd,      │      │
            │   │    call its registered handler       │      │
            │   │    • listen fd readable → accept()   │      │
            │   │    • client fd readable → read+exec  │      │
            │   │    • client fd writable → flush buf  │      │
            │   └──────────────┬──────────────────────┘      │
            │                  │                              │
            │   ┌──────────────▼──────────────────────┐      │
            │   │ 3. timers / background tasks         │      │
            │   └──────────────┬──────────────────────┘      │
            │                  └────────── loop ──────────▶   │
            └───────────────────────────────────────────────┘
```

```python
# The skeleton — recognizable inside Redis, Nginx, Node.js, asyncio
while True:
    events = epoll_wait(epfd, timeout=next_timer_deadline)
    for fd, mask in events:
        handlers[fd](fd, mask)        # MUST be fast & non-blocking
    run_due_timers()
```

**The contract that makes it work:** every handler must be **short and non-blocking**. The loop's superpower — no locks, no context switches, full cache locality — is also its weakness: **one slow handler freezes every client**. There is no preemption; cooperative scheduling means everyone must cooperate.

> This is exactly why `KEYS *` is the cardinal sin in [[REDIS]] §3: the O(n) scan runs *inside* one dispatch step, and the event loop can't get back to `epoll_wait` until it finishes. Every other client stalls.

---

## 5. Inside Redis: the `ae` Event Loop

Redis implements its own tiny event library, **`ae.c`** ("A simple Event-driven programming library", ~1,300 lines), instead of using libevent/libuv. At compile time it picks the best backend available:

```c
/* ae.c — backend selection */
#ifdef HAVE_EVPORT
    #include "ae_evport.c"      /* Solaris */
#else
    #ifdef HAVE_EPOLL
        #include "ae_epoll.c"   /* Linux  ← the common case */
    #else
        #ifdef HAVE_KQUEUE
            #include "ae_kqueue.c"  /* macOS / BSD */
        #else
            #include "ae_select.c"  /* fallback — works anywhere */
        #endif
    #endif
#endif
```

### Two event types

| Event type | What | Examples in Redis |
|------------|------|-------------------|
| **File events** | fd became readable/writable | new connection on the listen socket; client sent a command; client's reply buffer can be flushed |
| **Time events** | a timer fired | `serverCron` (default 10 Hz): expire keys, update stats, trigger BGSAVE checks, rehash the keyspace dict incrementally |

### One full trip through the loop, serving a `GET`

```
1. epoll_wait() returns: client fd 42 is READABLE
2. readQueryFromClient(fd 42)
      → read() bytes into the client's query buffer (non-blocking)
      → parse RESP protocol ("GET user:1042")
3. processCommand()
      → look up "GET" in the command table
      → execute against the in-RAM keyspace  ← THE atomic moment
      → write reply into the client's OUTPUT BUFFER (not the socket!)
4. beforeSleep() (just before re-entering epoll_wait)
      → try to flush output buffers to sockets directly
      → for any socket that would block: register a WRITABLE event,
        let epoll say when the kernel buffer has room
5. back to epoll_wait()
```

Two subtleties worth internalizing:

- **Replies are buffered, not written inline.** A slow-reading client (full TCP send buffer) must never stall the loop, so Redis parks the reply in a per-client buffer and lets epoll signal writability. (This is also why `client-output-buffer-limit` exists — a client that never reads would grow its buffer unboundedly.)
- **Commands are atomic for free** — between two `epoll_wait` calls only one command executes; nothing interleaves. The single-threaded atomicity celebrated in [[REDIS]] §3 *is* a property of this loop.

### Where the threads actually are (Redis 6+)

"Single-threaded Redis" means **single-threaded command execution**. Profiling showed that with fast commands, the bottleneck isn't executing — it's `read()`/`write()` syscalls and RESP parsing. So Redis 6 added **I/O threads**:

```
                 io-threads 4  (redis.conf; threads do the socket work)

   clients ──▶  IO thread 1 ─ read+parse ─┐
   clients ──▶  IO thread 2 ─ read+parse ─┤    ┌──────────────────┐
   clients ──▶  IO thread 3 ─ read+parse ─┼──▶ │   MAIN THREAD     │ ─▶ IO threads
   clients ──▶  IO thread 4 ─ read+parse ─┘    │ executes commands │    write replies
                                               │ SERIALLY (atomic) │
                                               └──────────────────┘
```

Parsing and socket I/O fan out; **execution stays serial**, so every atomicity guarantee survives. Other threading that was already there: `BGSAVE`/`BGREWRITEAOF` are `fork()`ed processes, and lazy-free (`UNLINK`), AOF fsync, and connection-close run on background threads. The data path remains one thread + one event loop. (Valkey 8 pushes I/O threading further; execution is still serial per database.)

---

## 6. The Same Pattern Everywhere

Once you see the reactor, you can't unsee it:

| System | Event loop | Notes |
|--------|-----------|-------|
| **Redis** | `ae.c` over epoll/kqueue | This note |
| **Nginx** | custom, epoll **edge-triggered** | One worker process per core, each with its own loop → C10M |
| **Node.js** | **libuv** | JS callbacks/promises *are* registered event handlers; "don't block the event loop" is the same contract as §4 |
| **Python asyncio** | selector event loop over epoll/kqueue | `await` = yield control back to the loop while your fd isn't ready |
| **Go** | **netpoller** (epoll/kqueue) hidden in the runtime | You *write* blocking code (`conn.Read`); the runtime parks the *goroutine* (cheap, ~2 KB) not the OS thread, and the netpoller wakes it. Multiplexing without the callback style. |
| **Kafka / Netty (JVM)** | `java.nio.Selector` → epoll | Same reactor, JVM flavor |

> **For your agent systems:** every async LLM client (`httpx`, `aiohttp`), every WebSocket gateway, every MCP server over SSE sits on this exact machinery. When an agent fans out 50 concurrent tool calls on one `asyncio` loop, it's epoll watching 50 sockets — and a single blocking `requests.get()` in a handler freezes all 50. Same disease as `KEYS *`, same diagnosis: you blocked the reactor.

---

## 7. The Bigger Picture: the Five I/O Models

I/O multiplexing is model #3 of the classic five (Stevens, *UNIX Network Programming*):

| # | Model | Who waits for readiness? | Who copies the data? | Verdict |
|---|-------|--------------------------|----------------------|---------|
| 1 | **Blocking I/O** | your thread (parked) | your thread (parked) | Simple; one conn/thread |
| 2 | **Non-blocking I/O** (busy-poll) | your thread (spinning on `EAGAIN`) | your thread | Burns CPU; never alone |
| 3 | **I/O multiplexing** | kernel (you sleep in `epoll_wait`) | your thread (after wakeup) | ★ This note. The workhorse. |
| 4 | **Signal-driven I/O** | kernel (sends `SIGIO`) | your thread | Awkward; rarely used |
| 5 | **Asynchronous I/O** | kernel | **kernel** (notifies on *completion*) | Windows **IOCP**; Linux **io_uring** (2019) |

The line that separates 3 from 5: multiplexing tells you *"ready — now come do the `read()` yourself"* (readiness model); true async I/O tells you *"done — the data is already in your buffer"* (completion model).

**io_uring** is Linux finally getting model 5 right: two shared ring buffers (submission + completion) between user and kernel space; you batch syscall *requests* into the ring and harvest completions — potentially zero syscalls per operation. It's the likely long-term successor to epoll for the highest-end servers, and there are experimental Redis/Valkey patches using it. The reactor structure of §4 survives; only the syscall at its core changes.

---

## 8. Mental Models to Keep

1. **A restaurant, not a phone bank.** Thread-per-connection is one waiter standing at each table, staring at the diner until they order. Multiplexing is one waiter scanning the whole floor and walking to whichever table raises a hand. The waiter is fast *because* tables spend most of their time not ordering — and idle connections are exactly that.
2. **Waiting is free; scanning was the cost.** select/poll made you pay O(n) to find the raised hands. epoll keeps a list of raised hands so you pay O(hands), not O(tables).
3. **The loop is a single-lane bridge.** Throughput is great while every car is small. One truck (`KEYS *`, a blocking call in an async handler) blocks the bridge for everyone. Command complexity *is* latency for all clients.
4. **Redis = epoll + hash table.** Strip everything away and the core of Redis is: an event loop multiplexing sockets, dispatching to a command table, mutating an in-RAM dict — serially. Every guarantee in [[REDIS]] (atomicity, ordering, the speed, the O(n) landmines) falls out of that one design.

---

## 9. See It Yourself (5-minute lab)

```bash
# 1. Which multiplexing backend is your Redis using? Watch the syscalls:
strace -f -e epoll_wait,epoll_ctl redis-server --port 7777 2>&1 | head -50
#   → a stream of epoll_ctl(ADD) per connection, epoll_wait in a loop

# 2. Open 3 redis-cli connections, then check: still ONE main thread doing the work
ls /proc/$(pgrep -f 'redis-server.*7777')/task     # threads (bio/lazyfree/io are background)

# 3. Prove the single-lane bridge: block the loop, watch everyone stall
redis-cli -p 7777 DEBUG SLEEP 5 &     # handler "runs" 5s inside one dispatch
redis-cli -p 7777 PING                # ← hangs until the sleep finishes. QED.
```

A minimal epoll echo server in Python (~25 lines), to make the loop concrete:

```python
import selectors, socket

sel = selectors.DefaultSelector()              # epoll on Linux, kqueue on macOS

lsock = socket.socket(); lsock.bind(("0.0.0.0", 9999)); lsock.listen()
lsock.setblocking(False)
sel.register(lsock, selectors.EVENT_READ, data="LISTEN")

while True:                                    # ← the event loop
    for key, mask in sel.select():             # ← epoll_wait: the only blocking point
        if key.data == "LISTEN":               # listen fd readable → new client
            conn, _ = key.fileobj.accept()
            conn.setblocking(False)
            sel.register(conn, selectors.EVENT_READ, data="CLIENT")
        else:                                  # client fd readable → echo
            data = key.fileobj.recv(4096)
            if data: key.fileobj.sendall(data.upper())
            else:    sel.unregister(key.fileobj); key.fileobj.close()
```

One thread. Open as many `nc localhost 9999` sessions as you like.

---

> **The one-sentence takeaway:** I/O multiplexing flips the question from *"block me until this socket is ready"* to *"wake me when any of these is ready"* — letting one thread own thousands of connections with zero locks and zero context switches; epoll made that O(active) instead of O(watched), and Redis's entire design — its speed, its atomicity, and its `KEYS *` landmine — is that one event loop.
