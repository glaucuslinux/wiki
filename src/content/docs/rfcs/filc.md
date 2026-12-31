---
title: filc
description: An opinionated Linux® distribution based on musl libc and toybox
---

## final verdict
- abandoned

## packages that build
- even if a package built successfully there is no guarantee it will run as intended
- many packages like `slibtool`, plenty of `toybox` applets like `top`, `iotop` simply panic
- this still requires a decent degree of modifications to the source code

### no changes
- autoconf
- bzip2 (`pizlonated-bzip2` has no changes)
- expat
- flex
- gettext-tiny
- libedit
- libz
- m4
- make
- netbsd-curses
- slibtool
- util-linux
- wak
- xxhash
- xz
- yash

### with changes
- toybox
  - `filc`'s `unistd.h` does not declare `vfork()`

## current status
- `pizfix` (which targets `musl`) only runs on `glibc` hosts (issue #218) (may have to copy the loader into chroot for now)
- `pizfix` is still unable to build `clang`/`llvm` for the target (the same binaries may be used to cross compile for stage 1 then natively compile for stage 2 given what set of flags is passed)
- `pizfix` does not come with a linker or binary utilities, instead it leverages the ones provided by the host (this does not affect the safety guarantees it offers)
- `mesa` support and the rest of the graphics stack is still lacking

## binary drops
- glaucus will attempt to use a `pizfix` slice for bootstrap stages 1 and 2:
  - we can keep the directory structure of `pizfix/` and do relevant `/usr` symlinks like `pizlix`
  - or we can modify with `patchelf` and merge our cross compiled stuff with `pizfix/`'s but that is cumbersome
  - or we can relocate the entries under `pizfix/` to our filesystem using a `clang` wrapper with the following:
    ```
    --filc-crt-path=<value> Override Fil-C CRT object files directory (default: pizfix/lib)
    --filc-dynamic-linker=<value>
                            Override Fil-C dynamic linker path (default: pizfix/lib/ld-fil1-<arch>.so)
    --filc-include=<value>  Override Fil-C libc include directory (default: pizfix/include)
    --filc-os-include=<value>
                            Override Fil-C OS include directory (default: pizfix/os-include)
    --filc-resource-dir=<value>
                            Override Fil-C pizfix directory location (default: <binary>/../../../pizfix)
    --filc-stdfil-include=<value>
                            Override Fil-C stdfil include directory (default: pizfix/stdfil-include)
    ```
- `pizlix` still does binary drops for stuff like `libpizlo.so`, `libc++` and `libc++abi`
- will remove `fortify-headers` once `filc` is used as it will become redundant

## key
- the term plain `c` is used instead of `yoloc` for clarity
- the term `sysroot` is used instead of `pizfix` slice

## runtime
### sandwich
- `filc` runtime is `libpizlo.so` and `filc_crt.o` combined
- runtime is written in plain `c`
- runtime links against plain `libc`
- runtime is bigger and involves a different `abi` than plain `c`
- "x" `libc` compiled with `filc` sits on top of the runtime
- "y" userland sits on top of the "x" libc
- `filc` uses the same `libc` twice (where `x` could be `musl`):
  - "x" `libc` compiled with plain `c` compiler for plain `c` userland
  - "x" `libc` compiled with `filc` for "y" userland
- `filc` requires `libm` as runtime calls a few math functions (`musl` includes `libm` in `libc`)

### components
- `ld-fil1-x86_64.so`:
  - `elf` loader
  - symlinks to `libyoloc.so` when `x` is `musl` (`musl`ism)
  - previously known as `ld-yolo-x86_64.so`
  - compiled with plain `c` compiler
- `libyoloc.so`:
  - mostly unmodified `musl` libc (`filc` uses `musl` by default)
  - provides some functionality required to implement `libpizlo.so`
  - may be removed when `libpizlo.so` is capable of making syscalls directly
  - compiled with plain `c` compiler
- `libyolort.a`:
  - `llvm compiler-rt`
  - provides functionality always expected by the compiler like complex math
  - `filc` always uses `llvm compiler-rt` versions of `crt` and builtins (`crtbegin.o`, `crtend.o`, and `libyolort.a`)
  - compiled with plain `c` compiler
- `libyolounwind.a`:
  - dummy `llvm libunwind`
  - all functionality is stubbed
  - `filc` supports unwinding for "y" userland but not for plain `c` userland
  - provided only to prevent link errors if `libc` has dead code that uses unwinding like `glibc`
  - `musl` does not use unwinding causing this library to get dead code eliminated by the linker
- `crt*.o`:
  - plain `c` program startup trampolines
  - call `musl` start function and manage global constructors and destructors
- `libpizlo.so`:
  - `filc` runtime
  - programs compiled with `filc` "strongly" depend on it
  - symbols prefixed with `filc_`
  - some code is written in `filc`
- `filc_crt.o`:
  - `main()` from plain `c` that `musl` start function expects to call
  - imports `pizlonated_main()` that a `filc` program defines
  - calls `filc_start_program()` from `libpizlo.so` and passes the program arguments and pointer to `pizlonated_main()`
  - `filc_crt.o` is for normal builds and `filc_mincrt.o` is for `-nodefaultlibs` builds
- `libc.so`:
  - modified `musl`
  - replaces inline assembly for system calls with calls to `libpizlo.so`'s syscall api
  - compiled with `filc`
- `libc++abi.so`:
  - modified `llvm libc++abi`
  - uses `filc` variant of `libunwind`
  - `libpizlo.so` provides the core unwind functionality, like `_Unwind_RaiseException`
  - `libc++abi.so` provides the `c++` personality function which is compiled with `filc`
  - compiled with `filc`
- `libc++.so`:
  - modified `llvm libc++`
  - compiled with `filc`

## abi modifications
- mangling:
  - symbols are prepended with `pizlonated_`
  - prevents `libc` symbols from colliding with `libyoloc` symbols
  - also prevents "y" userland code from colliding with `libpizlo`
- getter indirection:
  - `pizlonated_` symbols like `pizlonated_main` are getters that return `invisicaps`
- demotion of `odr` to `any`:
  - `filc` does not allow the compiler or linker to assume that multiple definitions by the same name are equivalent
  - forces the more conservative assumption that they may differ
- The compiler and `ld-fil1-x86_64.so` both search for headers and libraries in `pizfix`:
  - `filc` gets its slice separate from system libraries that follow plain `c` abi rather than `filc` ABI

## pizfix anatomy
- `fil-c/build/`: contains `clang`, `clang++` and their headers
- `fil-c/pizfix/`: contains `filc` headers and libraries
  - `include/`: contains `musl` headers
  - `stdfil-include/`: contains `filc` headers like `stdfil.h` and `unwind.h`
  - `os-include/`: contains symlinks to kernel headers
  - `lib/`: contains `filc` libraries including `libc.so` and `libpizlo.so`
  - `lib_test/`: contains a version of `libpizlo.so` with internal assertions enabled when pointed to using `LD_LIBRARY_PATH` (can cost a lot of perf)
  - `lib_gcverify/`: contains a version of `libpizlo.so` with `gc` verifier enabled when pointed to using `LD_LIBRARY_PATH` (makes the `gc` a lot slower) (can also be enabled using `FUGC_VERIFY=1`)
  - `lib_test_gcverify/`: contains a version of `libpizlo.so` with internal assertions and the `gc` verifier enabled

## misc
- `filc` handles linking using a combination of the `filc` runtime and a modified `elf` linker
- `minilute` is a minimal `luau` interpreter for running `sarcasm`'s `.luau` scripts
- avoid using `filcpp` and `clang-cpp` because of ambiguity (`c++` or `c` preprocessor) and use `$CC -E` and `$CXX -E` instead

## References
- https://fil-c.org/
- https://fil-c.org/calling_convention
- https://fil-c.org/compiler
- https://fil-c.org/compiler_example
- https://fil-c.org/constant_time_crypto
- https://fil-c.org/context_switches
- https://fil-c.org/documentation
- https://fil-c.org/extern_fil
- https://fil-c.org/fugc
- https://fil-c.org/gimso
- https://fil-c.org/how
- https://fil-c.org/install_pizfix
- https://fil-c.org/installation
- https://fil-c.org/invisicaps
- https://fil-c.org/invisicaps_by_example
- https://fil-c.org/optfil
- https://fil-c.org/peregrine
- https://fil-c.org/pizfix
- https://fil-c.org/pizlix
- https://fil-c.org/pizlix#details
- https://fil-c.org/programs_that_work
- https://fil-c.org/runtime
- https://fil-c.org/safepoints
- https://fil-c.org/seccomp
- https://fil-c.org/stdfil
- https://github.com/mbrock/filnix
- https://github.com/mbrock/filnix/blob/main/docs/filroot.md
- https://github.com/pizlonator/fil-c/blob/deluge/package-build.sh
- https://github.com/pizlonator/fil-c/issues/218
- https://github.com/pizlonator/fil-c/tree/deluge/projects
- https://gitlab.cr.yp.to/djb/filian
