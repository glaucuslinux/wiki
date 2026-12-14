---
title: e2fsprogs
description: An opinionated Linux® distribution based on musl libc and toybox
---

## TODO
### Configure
- To get rid of warnings:
  - Try `-j1` for both build and install
  - Try `MKDIR_P=mkdir -p`, because `install-sh` is buggy and only creates one directory according to Chimera
### Package
- Configure `/etc/mke2fs.conf`

---

## Update
- https://cdn.kernel.org/pub/linux/kernel/people/tytso/e2fsprogs/

---

## Prepare
- `autoreconf` breaks build
- Upstream recommends building in a separate directory
- Upstream recommends `uuid` and `blkid` from `util-linux`
- glaucus uses `chattr` and `lsattr` from `toybox`
- Depends on `texi2dvi`

---

## Configure
- `e2initrd_helper` and `fsck` are enabled by default
- Manually disable `debugfs` as glaucus does not use it
- Manually disable `fuse2fs` as glaucus does not use it
- Prevent the installation of `udev`, `cron.d`, and `systemd` directories using `--without-udev-rules-dir`/`--without-crond-dir`/`--without-systemd-unit-dir`
- It is safe to pass `--disable-tls` as `tls` is only used in the bundled `libuuid` which we disable as we prefer `util-linux`'s version

---

## Package
- Do not use `install-libs` (aka `install-libs-recursive`) as it installs `compile_et`, `mk_cmds` and static libraries
- Do not use `install-strip-libs-recursive` as it installs static libraries and headers
- `install-shlibs-libs-recursive` is identical to `install-shlibs-strip-libs-recursive` but the latter is stripped and smaller
- `install-progs-recursive` is identical to `install-strip-progs-recursive` but the latter is stripped and smaller
- Use `install-strip` as it strips binaries, shared libraries and does not install static libraries; it is similar to `install-strip-progs-recursive` and `install-shlibs-strip-libs-recursive` combined

---

## Purge
- Manually remove `dumpe2fs` and its `e2mmpstatus` symlink as glaucus does not need them and `--disable-mmp` does not remove it
- Manually remove `e2scrub` and `e2scrub_all` as they depend on `systemd`
- Manually remove legacy `e4crypt` as it was succeeded by `fscrypt`
- Manually remove `e2undo` and `logname` as glaucus does not need them
- Manually remove `e2freefrag` and `filefrag` as glaucus does not need them
- Manually remove `mklost+found` as `mke2fs` creates `/lost+found` at format time and `e2fsck` recreates it if missing

---

## Other
- `chattr` and `lsattr` are for `ext2/3/4` attributes and are not related to extended `attr` for `acl`
- `badblocks -w` is destructive and should be used with care (let `e2fsck -c` handle `badblocks`)

---

## References
- https://e2fsprogs.sourceforge.net/e2fsprogs-release.html#1.46.6
- https://forum.openwrt.org/t/unable-to-build-openwrt-image/133225/12
