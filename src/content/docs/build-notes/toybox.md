---
title: toybox
description: An opinionated Linux® distribution based on musl libc and toybox
---

## Update
- https://landley.net/toybox/downloads/
- https://github.com/landley/toybox/tags

## Prepare
- Depends on `linux-headers`
- Depends on `libressl` when `TOYBOX_LIBCRYPTO` is enabled
- Depends on `libz` when `TOYBOX_LIBZ` is enabled

## Configure
- Do not run `scripts/genconfig.sh` before `make` as we already provide a working `make` in our `$PATH` (see `faq.html`)
- Do not disable `TOYBOX_LIBCRYPTO` as it pulls in `lib/hash.c` implementations which make `*sum` commands at least 6-8 times slower
- `md5sum.c` optionally links against `libcrypto` whereas `sha3sum.c` does not
- `defconfig` enables `gunzip` but not `gzip` or `TOYBOX_LIBZ`
- `musl` recommends using `getconf` (and `iconv`?) from `toybox`
- This symbol is always set: `TOYBOX_UTMPX=y`
- `toybox`'s android commands and configuration only show when cross-compiling for android
- `hostid` is an obsolete command still in POSIX and is still needed (see `toys/example/README`)
- Do not use `toybox init` and `oneit`:
  - we already provide a custom `init` script in our `initramfs` to `switch_root`
  - we are already using `finit` as the default init system later on
  - `oneit` spawns a single child process and reaps zombies until it exits
- Do not disable recursive execution optimization `CONFIG_TOYBOX_NORECURSE` as it is slower and disabling it is mainly for `android`

## Replaces
- `bc`
  - `toybox bc` is at least 20 times slower for larger numbers despite being based on gavin's implementation
  - `toybox` also does not provide `dc`
- `bzip2`
- `coreutils`
- `diffutils`
- `file`
  - no `libmagic`
- `findutils`
  - `toybox find` is approximately two times slower
  - `find -delete` is not POSIX but `toybox find` supports it still
- `fping`
- `grep`
  - `toybox grep` is at least 10 times slower
- `gzip`
- `iproute2`
- `kmod`
- `libarchive`
  - `toybox cpio`
    - as fast as `bsdcpio`
    - defaults to `newc`
    - `-H newc` causes a kernel panic
    - not using `-H newc` causes cpio magic coruption instead (does not panic though)
    - see `faq.html` as it mentions that `toybox cpio` does not accept synthetic filesystem metadata
  - `toybox tar`
    - roughly 1.5x slower when extracting archives
    - supports `--no-same-owner` as `o`
    - supports `-P` but only when creating archives
    - supports `--use-compress-program` but only with a single argument (we can use `ZSTD_NBTHREADS=0` instead of `-T0`)
- `parted`'s `partprobe`
- `patch`
  - `toybox`'s `patch` already does `--no-backup-if-mismatch` by default
- `pciutils`
  - `hwdata` provides the necessary `.ids` files
- `procps-ng`
  - `toybox` provides `top` but not `hugetop`, `pidwait`, `slabtop` (planned) and `tload` (not planned)
  - `toybox sysctl —system` vs `-p`
  - `sysctl.d` directory is better than `sysctl.conf` file as you're just dropping files in there instead of editing a file in place
  - `sysctl` configuration: https://github.com/k4yt3x/sysctl
- `psmisc`
  - `toybox` is planning on providing `fuser`, `pstree`, `peekfd` and `prtstat` (but not `pslog` or `pstree.x11`)
- `sdhcp`
  - limited `dhcp6` implementation (`sdhcp` does not support `dhcpv6`)
- `sed`
- `shadow`
  - no `usermod` or `gpasswd`
  - buggy `useradd` and `userdel` (use `groupadd` and `groupdel` to add/remove existing users to existing groups?)
- `usbutils`
  - `hwdata` provides the necessary `.ids` files
- `util-linux`
  - `toybox mount` does `--bind` by default and auto detects `loop`
  - `util-linux` is only provided for `libblkid` (`finit`'s `keventd`) and `libuuid` (`erofs-utils`)
- `which`

## Does Not Replace
- `e2fsprogs`
  - no `ext4` support
  - `chattr` and `lsattr` use `ioctl()` and not `xattr()`; unlike `getfattr` and `setfattr`
- `git`
  - use `got` instead?
- `kbd`
  - busybox has `loadkmap` which "works" with the older `bkeymaps` (`kbd`'s predecessor)
- `less`
  - limited `more` implementation
  - `less` is more convenient than `more`
- `mandoc`
  - limited `man` implementation, but we don't provide `man` pages so it doesn't matter
- `neatvi`
  - limited `vi` implementation
- `wget2`
  - limited `wget` implementation
  - use `curl` instead
- `xz`

## Shell Builtins Provided by toybox
- Providing these as standalone binaries is mandated by POSIX (with the exception of `help` and `time`?)
- Without these `exec $tool` (e.g. `$tool` is `true`) fails as shell builtins can not be `exec`ed into
- `[`
- `echo`
- `false`
- `help`
- `kill`
- `printf`
- `pwd`
- `test`
- `time`
- `true`
- `ulimit`

## Package
- `make list` can't be used in a loop when installing symlinks as it shows `defconfig` tools and not ours

## Other
- `sbase` utilities (e.g. `rm`) do not work well with autotools
- `sbase` and `ubase` can be built as multicall binaries (`sbase-box` and `ubase-box` respectively) similar to busybox and toybox

## References
### Offline
- kconfig/android_miniconfig
- kconfig/freebsd_miniconfig
- kconfig/macos_miniconfig

### Online
- https://android.googlesource.com/platform/system/core/+/master/shell_and_utilities/README.md
- https://apertis.org/concepts/distribution/coreutils-replacement/
- https://codeberg.org/sewn/kiss-repo/commit/c7449c660d048034b3da358efe0a4d8526c8019b
- https://core.suckless.org/sbase/
- https://core.suckless.org/ubase/
- https://github.com/chimera-linux/chimerautils
- https://github.com/dcantrell/bsdutils
- https://github.com/evilusean/Pysean/blob/main/NoBloatTools
- https://github.com/ibara/baseutils
- https://github.com/landley/toybox/issues/619
- https://github.com/matijaskala/coreutils-bsd
- https://github.com/mayfrost/guides/blob/master/ALTERNATIVES.md
- https://github.com/oracle/solaris-userland
- https://github.com/rofl0r/hardcore-utils
- https://github.com/ryanwoodsmall/toybox-misc/blob/master/scripts/toybox_config_script.sh
- https://heirloom-ng.pindorama.net.br
- https://heirloom.sourceforge.net/devtools.html
- https://heirloom.sourceforge.net/sh.html
- https://heirloom.sourceforge.net/tools.html
- https://landley.net/notes.html
- https://landley.net/toybox/code.html
- https://landley.net/toybox/faq.html
- https://landley.net/toybox/help.html
- https://landley.net/toybox/index.html
- https://landley.net/toybox/quick.html
- https://landley.net/toybox/roadmap.html
- https://landley.net/toybox/status.html
- https://lists.landley.net/pipermail/toybox/2024-February/009084.html
- https://openwall.com/lists/musl/2013/11/09/3
- https://packages.gentoo.org/categories/app-alternatives
- https://pubs.opengroup.org/onlinepubs/9799919799/utilities/od.html
- https://source.android.com/security/selinux/device-policy
- https://tools.suckless.org/9base/
- https://youtube.com/@roblandley1154
- https://youtube.com/watch?v=Sk9TatW9ino
