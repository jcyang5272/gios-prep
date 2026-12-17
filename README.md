# GIOS (CS 6200) Prep Plan — Spring 2027

A 3-week (~15-hour), holiday-friendly C & Linux systems programming ramp-up for Georgia Tech OMSCS **CS 6200: Graduate Introduction to Operating Systems (GIOS)**.

- **Prep Window:** Dec 18, 2026 – Jan 10, 2027
- **First Day of Classes:** Monday, Jan 11, 2027
- **Target Goal:** Build muscle memory with C pointers/memory, Linux tooling (`gcc`, `Makefile`, `gdb`, `valgrind`), TCP sockets (`send`/`recv` loops), and POSIX threads (`pthreads`) before GIOS Project 1 drops.

---

## Suggested Repo Structure

```text
gios-prep/
├── README.md
├── Dockerfile
├── week1/
│   ├── Makefile
│   ├── math_utils.h
│   ├── math_utils.c
│   ├── main.c
│   ├── drills.c
│   └── mycopy.c
├── week2/
│   ├── Makefile
│   ├── io_utils.h
│   ├── io_utils.c
│   ├── server.c
│   └── client.c
└── week3/
    ├── Makefile
    ├── queue.h
    ├── queue.c
    ├── mt_server.c
    └── client.c
```

---

## 3-Week Roadmap

| Week | Dates | Focus | Est. Time | Status |
| --- | --- | --- | --- | --- |
| **Week 1** | Dec 18 – Dec 24 | C Pointers, Memory, Linux Tooling & Binary File Copier | ~4.5 hrs | [ ] |
| *Break* | Dec 25 – Dec 27 | *Christmas Break — Rest* | — | — |
| **Week 2** | Dec 28 – Jan 3 | TCP Sockets, Partial I/O & Single-Threaded File Transfer *(Jan 1 off)* | ~5 hrs | [ ] |
| **Week 3** | Jan 4 – Jan 10 | `pthreads`, Mutex/Condvar Queue & Boss–Worker Server | ~5–6 hrs | [ ] |

---

## Week 1 Detailed Action Plan (Dec 18 – Dec 24)

### Session 1 (1.5 hrs) — Linux Dev Container + `Makefile`

**Goal:** Set up a reusable Linux C development environment (matching GIOS's grading OS) and practice clean multi-file compilation.

1. Create a `Dockerfile` in the repo root:

   ```dockerfile
   FROM --platform=linux/amd64 ubuntu:24.04
   RUN apt-get update && apt-get install -y \
       build-essential gdb valgrind manpages-dev && \
       rm -rf /var/lib/apt/lists/*
   WORKDIR /work
   ```

   > **macOS Apple Silicon note:** `--platform=linux/amd64` lets `valgrind` run reliably. If emulation feels slow during regular coding, you can omit `--platform=linux/amd64` and use `-fsanitize=address,undefined` natively in ARM64 Linux.

2. Build and launch the container from your repo directory:

   ```bash
   docker build -t gios-dev .
   docker run --rm -it -v "$(pwd):/work" gios-dev bash
   ```

3. Inside `week1/`, build a multi-file C starter:
   - `math_utils.h` (with `#ifndef MATH_UTILS_H` include guards)
   - `math_utils.c` (implement 2–3 small functions)
   - `main.c` (include `math_utils.h` and call them)
   - `Makefile` using `CFLAGS = -Wall -Wextra -Werror -g` with `all` and `clean` targets.

**Session 1 Checklist**
- [ ] Container builds and mounts the repo directory cleanly.
- [ ] `make` compiles with 0 warnings; touching only `math_utils.c` rebuilds cleanly.
- [ ] `make clean` removes `.o` files and compiled binaries.

---

### Session 2 (1.5 hrs) — Pointers, `struct`s, Binary Buffers & Leak Detection

**Goal:** Build muscle memory for the exact C patterns that cause bugs in GIOS.

Create `week1/drills.c` and compile with:

```bash
gcc -Wall -Wextra -g -fsanitize=address,undefined week1/drills.c -o week1/drills
```

Complete these 4 short exercises:

1. **Single vs. Double Pointers (`*` and `**`):**
   - Implement `void swap(int *a, int *b)`.
   - Implement `int alloc_buffer(char **out_buf, size_t n)` that allocates `n` bytes with `malloc` and returns the pointer via `*out_buf` (caller frees it).
2. **Heap-Allocated `struct` Lifecycle:**
   - Define `typedef struct { unsigned char *data; size_t len; } ByteBuf;`.
   - Write `ByteBuf *bytebuf_create(size_t n)` and `void bytebuf_destroy(ByteBuf *b)`—free `b->data` *before* freeing `b`.
3. **Binary Buffers vs. C Strings:**
   - Create `unsigned char raw[] = {'A', 'B', '\0', 'C', 'D'};`.
   - Compare `strlen((char *)raw)` (stops at `2`) against copying all `5` bytes using `memcpy` with an explicit `size_t len`. *(Binary files contain `0x00` bytes; string functions silently truncate them.)*
4. **Trigger & Catch 3 Classic Bugs on Purpose:**
   - Intentionally trigger: (a) a 1-byte heap buffer overflow, (b) a memory leak (omit `free`), and (c) a use-after-free.
   - Run with ASan and/or `valgrind --leak-check=full ./week1/drills` to practice reading stack traces, then fix all 3.

**Session 2 Checklist**
- [ ] Double-pointer out-parameter drill works cleanly.
- [ ] `ByteBuf` create/destroy lifecycle passes with 0 leaks.
- [ ] Binary buffer copy preserves bytes past `'\0'`.
- [ ] Deliberate overflow, leak, and use-after-free caught and fixed (0 errors, 0 bytes lost).

---

### Session 3 (1.5 hrs) — Mini-Project 1: Chunked Binary File Copier + `gdb`

**Goal:** Practice POSIX file-descriptor I/O, partial-write handling, error cleanup, and `gdb`—the exact building blocks used for TCP sockets in Week 2.

1. **Build `week1/mycopy.c`** with usage `./mycopy <src> <dst> <chunk_size>`:
   - Use POSIX syscalls (`open`, `read`, `write`, `close` — see `man 2 read`) rather than `fopen`/`fread`.
   - Validate `argc == 4` and `chunk_size > 0`.
   - Allocate a heap buffer of `chunk_size` bytes with `malloc`.
   - Loop `read(src_fd, buf, chunk_size)` until `0` (EOF), retrying on `errno == EINTR`.
   - Implement a `ssize_t write_all(int fd, const void *buf, size_t n)` helper that loops until all `n` bytes are written (retrying on `EINTR`).
   - Check every syscall for `-1` (`perror(...)`) and ensure **every exit path** closes open file descriptors and frees `buf`.

2. **Test thoroughly:**
   - Copy a real binary file (`.pdf` or `.jpg`) using chunk sizes `1`, `17`, `1024`, and `65536`.
   - Verify exact byte equality:
     ```bash
     sha256sum src.pdf dst.pdf
     diff -q src.pdf dst.pdf
     ```
   - Verify no memory or FD leaks:
     ```bash
     valgrind --leak-check=full --track-fds=yes ./week1/mycopy src.pdf dst.pdf 1024
     ```

3. **10-minute `gdb` drill:**
   - Run `gdb ./week1/mycopy` and practice: `b main`, `run src.pdf dst.pdf 1024`, `n` (next), `s` (step into `write_all`), `p n` (print variable), `bt` (backtrace), and `c` (continue).

**Session 3 Checklist**
- [ ] `./mycopy` matches `sha256sum` on binary files for chunk sizes `1`, `17`, `1024`, and `65536`.
- [ ] `valgrind --leak-check=full --track-fds=yes` reports 0 leaks and no unclosed file descriptors.
- [ ] Stepped through `mycopy` and `write_all` in `gdb`.

---

## Week 2 Outline (Dec 28 – Jan 3) — TCP Sockets & Partial I/O

*Take Jan 1 off.*

- [ ] **Session 4 (1.5 hrs):** Read *Beej's Guide to Network Programming* (`getaddrinfo`, `socket`, `setsockopt` with `SO_REUSEADDR`, `bind`, `listen`, `accept`, `connect`, `send`, `recv`, `close`).
- [ ] **Session 5 (1.5 hrs):** Write reusable `send_all()` and `recv_all()` loops in `week2/io_utils.c` to handle TCP partial reads/writes and `EINTR`.
- [ ] **Session 6 (2 hrs):** Build a single-threaded C TCP file-transfer server & client (`week2/server.c`, `week2/client.c`). Verify binary file transfers match via `sha256sum` and pass `valgrind` cleanly.

---

## Week 3 Outline (Jan 4 – Jan 10) — `pthreads` & Multithreaded Server

- [ ] **Session 7 (1.5 hrs):** Practice `pthread_create`, `pthread_join`, `pthread_mutex_t`, and `pthread_cond_t` (always guard `pthread_cond_wait` with a `while` loop, never `if`).
- [ ] **Session 8 (2.5 hrs):** Upgrade the Week 2 server into a **boss–worker thread pool** (`week3/queue.c`, `week3/mt_server.c`) serving 10+ concurrent clients. Check for races/leaks with `-fsanitize=thread` or `valgrind`.
- [ ] **Session 9 (1–1.5 hrs):** Read *Operating Systems: Three Easy Pieces (OSTEP)* Ch. 26–28 (Concurrency & Locks) or preview the first GIOS lectures.

---

## Free Reference Material

- **Beej's Guide to C Programming:** https://beej.us/guide/bgc/
- **Beej's Guide to Network Programming:** https://beej.us/guide/bgnet/
- **Operating Systems: Three Easy Pieces (OSTEP):** https://pages.cs.wisc.edu/~remzi/OSTEP/
