---
title: automake
description: An opinionated Linux® distribution based on musl libc and toybox
---

## Update
- https://ftpmirror.gnu.org/automake/

---

## Prepare
- Requires `autoreconf` to build with latest `automake`
- `autoreconf` requires `gzip` (for `amhello`) and `makeinfo`
- Does not support cross-compilation (`amhello` error)
