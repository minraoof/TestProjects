# CLAUDE.md — AI Assistant Guide for TestProjects

## Repository Overview

This is an **educational C/C++ systems programming repository** containing focused practice examples for Linux/POSIX system programming, C++ language features, build systems, and memory management. It is not a production application — there is no test framework, no CI/CD, and no external dependencies beyond glibc.

---

## Directory Structure

```
TestProjects/
├── proj/                  # Main systems programming project (12 subdirs)
│   ├── fork/              # Process forking, exec, background processes
│   ├── socket/            # TCP networking (server examples)
│   ├── signal/            # POSIX signal handling
│   ├── poll/              # I/O multiplexing with poll()
│   ├── file/              # File I/O (open/read/write, stat)
│   ├── directory/         # Directory listing (opendir, glob)
│   ├── syscalls/          # System call examples and errno handling
│   ├── library/           # Static (.a) and dynamic (.so) library creation
│   │   ├── coco/          # Library with header + sub1.c/sub2.c
│   │   └── coco2/         # Alternate library variant
│   ├── debug/             # Memory debugging (overrun, segfault, profiling)
│   └── tool/              # Utility programs
├── TestC/                 # Basic C examples (sorting algorithms)
├── TestCplusplus/         # C++ feature demonstrations (casts, decltype, etc.)
├── TestProg/              # Standalone program examples
└── TestLog/               # Empty (placeholder)
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Languages | C (primary), C++ |
| C Standard | C11/C17 |
| C++ Standard | C++11 |
| Compiler | GCC (`CC = gcc`) |
| Build System | GNU Make (one Makefile per module) |
| Platform | Linux / POSIX |
| Dependencies | glibc only (no third-party libraries) |

System APIs used: `fork`, `exec`, `wait`, `signal`/`sigaction`, POSIX sockets, `open`/`read`/`write`, `stat`, `opendir`/`readdir`, `glob`, `poll`, `malloc`/`free`, `pthread`, `dl` (dynamic loading).

---

## Build System

### Build a specific module
```sh
make -C proj/<module>        # e.g., make -C proj/fork
```

### Build all tools under proj/
```sh
make -C proj
```

### Clean build artifacts
```sh
make -C proj/<module> clean
```

### Makefile conventions (every module follows this pattern)
```make
CC      = gcc
CFLAGS  = -g                 # always include debug symbols
LDFLAGS = -L<path>           # optional library search path
LDLIBS  = -l<name>           # optional library links
PROGS   = prog1 prog2        # all buildable targets
WORK    = prog1              # the default target to build

all: $(WORK)
clean: $(RM) $(PROGS) *.o
```

Common compiler flags in use:
- `-g` — debug symbols (universal)
- `-O0` / `-O2` — optimization level
- `-Wall` / `-w` — warnings
- `-fPIC` / `-shared` — shared library builds
- `-std=c++11` — C++ standard
- `-D_LINUX_OS_` / `-D__linux__` — platform guards
- `-D_FILE_OFFSET_BITS=64` — large file support
- `-lpthread`, `-ldl`, `-lrt`, `-lm`, `-lstdc++` — system library links

---

## Code Conventions

### Naming
- **Macros / constants** — UPPER_CASE: `FILENAME`, `MYPORT`, `O_RDONLY`
- **Functions** — lowercase or CamelCase: `main()`, `Bubblesort()`, `myhandler()`
- **Variables** — short lowercase: `fd`, `buf`, `pid`, `sockfd`, `nbytes`

### Error handling pattern
```c
#define errquit(msg) { perror(msg); exit(EXIT_FAILURE); }

if ((fd = open(path, O_RDONLY)) == -1)
    errquit("open");
```

### File headers
Every source file starts with a comment naming the file:
```c
/* fork0.c */
```

### Code style
- C89-style variable declarations at the top of functions
- One focused example per `.c`/`.cpp` file
- No external test harness — programs are run manually

---

## Library Pattern (proj/library/)

Libraries export a header (`coco.h`) with implementations split across `sub1.c` / `sub2.c`. The Makefile builds both a static archive and a versioned shared library:

```
libcoconut.a          # static library
libcoconut-1.1.so     # versioned shared library
libcoconut.so.1       # symlink for soname
```

Consumers link with `-L<path> -lcoconut` and set `LD_LIBRARY_PATH` or use `rpath` at runtime.

---

## Git Configuration

- **Remote**: `http://local_proxy@127.0.0.1:19001/git/minraoof/TestProjects`
- **Default branch**: `master`
- **Development branch**: `claude/add-claude-documentation-MJ8Xr`
- **Commit signing**: SSH key signing enabled

> There is no `.gitignore`. Build artifacts (`.o`, executables, `.so`, `.a`) are tracked by git. Do not add a `.gitignore` unless asked, as it would untrack intentionally committed artifacts.

---

## What This Repo Is NOT

- Not a production application — do not add logging frameworks, error reporting services, or deployment configs.
- No test framework — do not add one unless explicitly requested.
- No CI/CD — no `.github/workflows/` exists; do not create one unless asked.
- No package manager (`apt`, `pip`, `npm`, etc.) — dependencies are glibc only.
- No documentation convention beyond source file comments.

---

## Guidance for AI Assistants

1. **Read before editing.** Each module is self-contained. Always read the relevant `.c`/`.cpp` and `Makefile` before suggesting changes.
2. **Match existing style.** Follow the naming, error-handling macros, and Makefile patterns described above.
3. **Keep examples focused.** Each file demonstrates one concept. Do not merge multiple examples.
4. **Use GCC + Make.** Do not introduce CMake, Autotools, or other build systems.
5. **No external libraries.** Only glibc and POSIX APIs unless explicitly asked.
6. **Compile with `-g`.** Always include debug symbols in `CFLAGS`.
7. **Development branch**: commit and push to `claude/add-claude-documentation-MJ8Xr`.
8. **Do not add a `.gitignore`** unless the user asks — build artifacts are intentionally tracked.
