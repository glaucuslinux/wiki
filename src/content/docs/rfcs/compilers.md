---
title: Compilers
description: An opinionated Linux® distribution based on musl libc and toybox
---

- We are constantly evaluating the use of new or alternative C compiler implementations in an attempt to further reduce the time required to bootstrap earlier stages of glaucus (stages that are temporary and do not require optimizations)
- Important notes to consider is that this "alternative" compiler should be able to compile (and/or cross compile) modern versions of `gcc` as it is what glaucus uses to optimize later stages of the bootstrap
- A basic test was attempted at the time of writing this article (attempt to compile a modern version of the GNU `grep` implementation) and compilers were sorted into categories accordingly
- Currently only clang and gcc are capable of building modern versions of gcc, so it appears the better approach would be to either leverage clang's cross compilation capabilities (which requires having `compiler-rt` and `libunwind` and `libc++` compiled for the target prior) or keep the current gcc cross compilation toolchain but utilize `-O0` or `-O1` to speed up build times early on; an important consideration to be made is that the time saved from early stages of the bootstrap process (stages 1 and 2) should exceed the time wasted by an unoptimized stage 2 gcc that will attempt to compile the rest of the bootstrap stages (3 and 4) with optimizations (quality of the final stages will not be affected, but compilation time will be)

## Compilers that can build `grep`
- clang:
  - fil-c (runtime guarantees):
    - https://fil-c.org/
    - pizfix musl slice can be used to further shorten the bootstrap
    - optfil and pizlix use glibc
    - peregrine filc (perefil) uses cosmopolitan libc
    - filc is capable of building lfs
      - up to 4 to 6 times slower
      - up to 8 to 20 times bigger (example below); probably due to "InvisiCaps"
      ```
      library             filc-size  regular-size
      libcurses.so        3.7M       246k
      libexpat.so.1.11.1  4.2M       243k
      libform.so          1.4M       82k
      libterminfo.so      865K       111k
      ```
  - safe-c (compile time guarantees):
    - https://safe-c-project.github.io/
    - requires more code modifications and patches
- cproc (QBE):
  - https://git.sr.ht/~mcf/cproc
  - https://man.sr.ht/~mcf/cproc/doc/software.md
  - https://github.com/oasislinux/oasis/issues/13
  - capable of building gcc-4.7 and binutils
- kefir: https://git.sr.ht/~jprotopopov/kefir
- slimcc: https://github.com/fuhsnn/slimcc
- tcc:
  - https://github.com/TinyCC/tinycc
  - https://repo.or.cz/w/tinycc.git
  - provides both an assembler and a linker; assembler does not support `avx` (`x86-64-v3`)
  - it is still unable to build a wide range of software (even with minimal configurations and most options disabled)
  - `pnut` (`c` -> `sh`) is capable of translating `tcc` to shell

## Compilers that can't build `grep`
### Active
- antcc: https://codeberg.org/lsof/antcc
- c2m (MIR): https://github.com/vnmakarov/mir/tree/master/c2mir
- cake: https://github.com/thradams/cake
- cparser (libfirm): https://pp.ipd.kit.edu/firm/index.html
- cuik: https://github.com/RealNeGate/Cuik
- cwerg: https://github.com/robertmuth/Cwerg
- scc (QBE): https://git.simple-cc.org/scc/
- ucc:
  - https://github.com/bobrippling/ucc-c-compiler
  - https://github.com/bobrippling/ucc-c-compiler/tree/feature/asm
- xcc: https://github.com/tyfkda/xcc
- zig:
  - uses clang and musl under the hood, has its own compiler-rt port from LLVM
  - not capable of building a full Linux distro: https://youtube.com/watch?v=1N85yU6RMcY
  - https://andrewkelley.me/post/zig-cc-powerful-drop-in-replacement-gcc-clang.html

### Inactive (ordered by personal preference)
- pcc-revived:
  - https://github.com/arnoldrobbins/pcc-revived
  - https://briancallahan.net/blog/20230723.html
- chibicc:
  - https://github.com/rui314/chibicc
  - https://briancallahan.net/blog/20220629.html
  - https://sr.ht/~ach/minias/
- neatcc: https://github.com/aligrudi/neatcc
- ucc162.3:
  - https://github.com/sheisc/ucc162.3
  - part of a book "The Dissection of C Compiler"
- qcc:
  - https://c9x.me/qcc/
  - written in ocaml
- lcc:
  - https://github.com/drh/lcc
  - part of a book "A Retargetable C Compiler: Design and Implementation"
- wgtcc: https://github.com/wgtdkp/wgtcc
- cc3: https://github.com/kukrimate/cc3

## Preprocessors
- fcpp: https://github.com/bagder/fcpp
- gpp: https://logological.org/gpp
- mcpp: https://mcpp.sourceforge.net/
- simplecpp: https://github.com/danmar/simplecpp
- tinycpp: https://github.com/rofl0r/tinycpp
- ucpp: https://github.com/lpsantil/ucpp

## Assemblers
- Only `llvm-mc` and `tcc as` are compatible with `gas` ATT syntax
- Only `llvm-mc` and `gas` support `avx` for `x86-64-v3`
- `fasm` and `fasm2` are not compatible with `nasm` and `gas`
- `yasm` is compatible with `nasm` only

## References
- https://maskray.me/blog/2023-05-08-assemblers
