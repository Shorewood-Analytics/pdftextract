# Cargo build timings for pdftextract #224

On x86-64 Linux the default CLI took 56.23 seconds to build in dev mode and 262.00 seconds in release mode (4.66×). A repeat with every unit fresh took 0.56 seconds for dev and 0.93 seconds for release. Fresh target directories made the first pair cold for compilation. Cargo's source cache and the operating system's disk cache were already warm.

| Cold unit, elapsed seconds | Dev | Release |
| --- | ---: | ---: |
| Project binary, including the system linker | 4.74 | 124.77 |
| System link driver inside the project binary | 0.96 | 0.23 |
| Bundled SQLite build script | 8.71 | 65.88 |
| C compiler on sqlite3.c inside that build script | 8.43 | 65.70 |
| Project Rust library | 15.31 | 48.67 |
| lopdf library | 8.45 | 26.17 |
| rustls library | 8.00 | 10.94 |
| serde_derive procedural macro | 3.18 | 3.51 |

Rows overlap. The system linker and C rows are independently observed child process durations. Cargo ran up to four jobs in parallel. The project library's reported front-end time grew from 10.45 to 11.74 seconds and code generation from 4.86 to 36.93 seconds. lopdf's front end grew from 4.92 to 6.18 seconds and code generation from 3.53 to 19.99 seconds. No C++ source or optional PDFium feature ran. These measurements do not identify a particular generic instantiation or a defect in native FFI code.

## Build conditions

- Source commit `72890e6f9d23b1c10ee2cd9d368c7c0817319c10`, tree `726d45d553b941d409c3d5f46fabc2bd6ad03d69`. The source tree was clean. Lockfile SHA-256 `6e3bbd3deaae7f8907e6fbc57bdd8315be6a6095bdfd9198dd3428f4ede3674a`.
- AMD EPYC 9V74, x86_64-unknown-linux-gnu, 9 CPUs available, 4 Cargo jobs, GCC 14.2.0, Rust 1.98.1 (`48a229cea`), LLVM 22.1.8 and Cargo 1.98.1 (`797e8a9bc`). These are single samples on a shared VM.
- The CLI package's default feature list is empty. Dev uses Cargo defaults (opt-level 0, debug info and incremental compilation). Release has opt-level 3, no debug info, fat LTO, a single codegen unit and incremental compilation disabled. The controlled cold runs used no profile overrides. Cargo ran offline with an unmodified lockfile. Native code generation and final linking were timed with pass-through wrappers that preserve Cargo's jobserver.
- Both canonical binaries reported `tpe git-72890e6`. These measurements qualify the repository commit named in the issue. The original Mac's feature set, package timings and invocation remain unknown.

## Cache and final-binary controls

The first repeat release build took 142.70 seconds. During the cold build the shared Git history had been deepened for another verification. The version build script watches Git metadata including shallow boundaries and refs. Cargo reran the version build script, then invoked rustc for the project library (44.65 seconds) and binary (96.80 seconds). The worktree commit and source bytes stayed fixed. The immediately following repeat took 0.93 seconds, made no compiler calls and confirmed the warm-cache baseline. A nonempty target directory alone did not guarantee a cache hit.

With dependencies warm, two final-binary control builds used an identical inert cfg to force one fresh CLI rustc invocation. Explicit fat LTO took 102.28 seconds, including 0.10 seconds in the system link driver. Changing only the final CLI rustc option to LTO off took 60.00 seconds, including 36.88 seconds in that driver. Both reported the same source identity. This narrow control shows work shifts between the compiler and linker when previously built dependency artifacts are reused.

The whole-profile LTO-off repeat was excluded from this comparison because shared-host load changed substantially. The observed final-binary effect is specific to the instrumented CLI and this cache state. The Apple Silicon observation requires its own matched run.

## Reproduction

Unpack the [evidence archive](build-timings-224.tar.gz) into an empty directory with Python 3 and the pinned compiler. The archive contains the original Cargo HTML reports, per-process JSONL, shell-command arguments, exit status, machine identity, and measurement scripts. The cold builds have separate target directories. The emitted HTML may be opened locally. The system compiler wrappers target Linux.

```sh
mv evidence evidence-original
git clone https://github.com/Shorewood-Analytics/pdftextract.git source
git -C source checkout --detach 72890e6f9d23b1c10ee2cd9d368c7c0817319c10
(cd source && cargo metadata --locked --format-version=1 --filter-platform=x86_64-unknown-linux-gnu > /dev/null)
python3 run.py source
python3 probe-final.py source
python3 summarize.py
```

Use a fresh unpack directory when rerunning the cold measurements. The first command preserves the original reports. Further comparisons should record the original Mac invocation, feature set and timing HTML if available.
