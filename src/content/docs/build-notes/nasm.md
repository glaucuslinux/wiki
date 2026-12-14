---
title: nasm
description: An opinionated Linux® distribution based on musl libc and toybox
---

## Update
- https://www.nasm.us/pub/nasm/releasebuilds/

---

## Configure
- Do not use `--disable-gc` as it disables `--gc-sections` which prevents the linker from stripping dead code
- `--without-zlib` does not disable `zlib` and instead switches to the bundled version

---

## Package
- Remove `ndisasm` as `llvm-objdump` and `llvm-mc` are already present
- The `strip` target needs to be called separately before `install` to avoid race conditions with multiple `make` jobs
- `--enable-lto` appends `-flto` to *FLAGS

---

## Other
- Only provided to satisfy `limine`'s `bios` for `iso`
