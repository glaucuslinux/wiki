---
title: libevdev
description: An opinionated Linux® distribution based on musl libc and toybox
---

## Update
- https://gitlab.freedesktop.org/libevdev/libevdev/-/tags

---

## Prepare
- Avoid `./autogen.sh` as it runs `git config ...`
- The `.bz2` tarball is smaller without `autotools` being `autoreconf`ed

---

## Configure
- Configure and build with `muon` and not `autotools` as we can disable `tools`
- `gcov` and `coverity` support are disabled by default
