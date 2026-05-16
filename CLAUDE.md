# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

The RAD Debugger project: a native Windows x64 graphical debugger (`raddbg`), the RAD Linker (`radlink`), the `radbin` binary utility, and the RAD Debug Info (RDI) format. Currently in alpha. Primary target is Windows x64 with PDB; Linux/DWARF support is in-progress (see `src/rdi_from_dwarf`, `src/os/core`, etc.).

## Build System

### Windows (primary)

All builds go through `build.bat` from an `x64 Native Tools Command Prompt for VS <year>` (or any shell where `cl` / `clang` is on PATH after `vcvarsall.bat x64`).

```
build                              :: builds raddbg in debug+msvc by default
build raddbg release               :: release build of the debugger
build radlink release              :: build the RAD Linker
build radbin release               :: build the binary utility
build raddump release              :: build raddump
build raddbg clang                 :: use clang instead of msvc
build raddbg asan                  :: enable address sanitizer
build raddbg telemetry             :: enable RAD telemetry profiling
build raddbg spall                 :: enable spall profiling
build meta raddbg                  :: force-rebuild the metagen first
```

Multiple flags can combine: `build raddbg clang release asan`. All build targets are listed in `build.bat` (search for `@build_targets`). Other targets include `mule_main`, `mule_module`, `mule_hotload`, `mule_peb_trample` (test executables under `src/mule`), `torture` (automated test runner), and assorted scratch programs.

`build.bat` always re-runs `metagen.exe` before compiling targets unless `no_meta=1` is set. Pass `meta` to force a metagen rebuild itself when metagen sources changed.

Build artifacts land in `build/` (gitignored). User-local config goes in `local/` (also gitignored, but on the include path via `/I..\local\`).

### Linux (work in progress)

`build.sh` exists and builds `raddbg`, `radbin`, or `radlink` with `clang` (default) or `gcc`. Many layers still lack Linux backends (`demon`, `render`, `font_provider`, `os/gfx`), so this is currently for porting work rather than producing a usable debugger.

### Testing

There is no unit-test framework. Automated testing happens through:

- `run_tests.bat` — runs the `torture` matrix (msvc/clang × debug/release) by rebuilding each combination with ASAN and invoking `build/torture.exe`. CI in `.github/workflows/builds.yml` mirrors this.
- `src/mule/*` — hand-written test executables used as debugger targets (`mule_main`, `mule_inline.cpp`, etc.).
- `src/torture` — fuzzing/torture executables (`torture_main.c`, `dwarf_expr_test.c`).
- `src/scratch` — performance and one-off test programs.

To exercise a specific scenario, build the appropriate `mule_*` target and attach `raddbg` to it.

## Codebase Architecture

The codebase is hand-written C, organized into ~50 **layers** (one folder under `src/`) arranged as a DAG — circular deps would defeat the point of layering. Each layer has a short 1–3 char namespace prefix (lowercase for funcs/globals, UPPERCASE for types/enums/macros). The full layer list and namespaces is in `README.md` — consult it before adding files.

A few key things to internalize:

### Unity builds

Each executable is a single translation unit. `src/raddbg/raddbg_main.c` is the only `.c` file fed to the compiler when building `raddbg`; it `#include`s every layer's `_inc.h` first, then every layer's `_inc.c`. Same pattern for `linker/lnk.c`, `radbin/radbin_main.c`, `metagen/metagen_main.c`, etc. This means:

- Adding new files: include them in the appropriate `<layer>_inc.h` / `<layer>_inc.c` rather than the top-level main.
- Function definitions can live in `.c` files but are still seen across the whole TU.
- `internal` (= `static`) functions are the default; visibility is more about intent than linkage.

### Metagen / Metadesk

`src/metagen` is a small metaprogram that scans `src/` for `.mdesk` files (Metadesk format — a JSON-superset text format also used for raddbg's project/user configs), parses tables / enum / struct / embed directives, and emits `.meta.h` / `.meta.c` files into each layer's `generated/` folder. These are checked in (or regenerated on build); hand-written code `#include`s them. Examples: `src/raddbg/raddbg.mdesk` → `src/raddbg/generated/raddbg.meta.{c,h}`.

When you see a `RD_CmdKind_*` enum, a giant table like `rd_cmd_kind_info_table`, or `@embed_file` references, look in the corresponding `.mdesk` first — don't edit the generated files.

`build.bat` builds `metagen.exe` once (or with `meta` flag) and runs it before the target build, so most edits to `.mdesk` files take effect on the next `build` invocation.

### Layer boundaries to know

- `base` (no prefix) — foundation: strings, math, arenas, threads, command line. No deps. Most other layers `#include "base/base_inc.h"`.
- `os/core` (`OS_`) and `os/gfx` (`OS_`) — OS abstraction. Add new OS-specific behavior behind these APIs, not via `#ifdef` sprinkled in higher layers.
- `demon` (`DMN_`) → `ctrl` (`CTRL_`) → `dbg_engine` (`D_`) → `raddbg` (`RD_`) — the debugger stack from low-level process control up to the graphical frontend. `ctrl` runs in lockstep with target processes; `dbg_engine` drives it from another thread.
- `content` / `artifact_cache` / `file_stream` — asynchronous data-hash-keyed caches. Many subsystems (debug info, text, disasm) sit on top of these to get streaming + automatic eviction.
- `eval` (`E_`) — a full lexer/parser/typechecker/IR/eval pipeline for the debugger's expression language. `eval_visualization` (`EV_`) sits on top for watch-table rendering.
- `metagen` / `mdesk` are themselves layered (see `metagen_base`, `metagen_os`); the metaprogram intentionally avoids depending on the main `base` layer so it can bootstrap.
- `lib_rdi`, `lib_rdi_make`, `lib_raddbg_markup` (`lib_*` prefix) — self-contained libraries with no deps on `base`, intended to be droppable into other codebases.

### Conventions / idioms

- `internal`, `global`, `local_persist` are the codebase's spellings of `static` in function, file-scope, and local-scope contexts. `read_only` puts data in `.rdata`/`.rodata`.
- Memory is arena-based. The standard idiom for a function that needs temporary allocation:
  ```c
  Temp scratch = scratch_begin(0, 0);
  // ... allocate from scratch.arena ...
  scratch_end(scratch);
  ```
  Pass the addresses of any arenas you *don't* want shadowed as the conflict list (e.g. `scratch_begin(&arena, 1)`).
- Strings are length-prefixed `String8` (and `String8List`/`String8Node`). Avoid C strings except at OS boundaries.
- File comments using `////////////` headers and `//~ rjf:` / `//-` section markers are the house style; mirror them when extending existing files.

## Working in this repo

- **Don't edit `*/generated/*.meta.{c,h}`** — change the `.mdesk` source and rebuild metagen.
- **Don't break the layer DAG** — if a new dependency would point "downward" (e.g. `base` depending on `raddbg`), the design needs rethinking.
- **Windows-only work is the default.** When touching `os/*`, `demon/*`, `render/*`, `font_provider/*`, `draw/*`, keep the abstraction clean so the Linux port can plug in a new backend rather than fork the upper layers.
- **CI matrix**: msvc/clang × debug/release × (build, torture). Anything that builds locally with one compiler should build with both; warnings are suppressed broadly in `build.bat` already, so a clean build is the bar.
