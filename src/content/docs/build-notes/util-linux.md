---
title: util-linux
description: An opinionated Linux® distribution based on musl libc and toybox
---

## Update
- https://kernel.org/pub/linux/utils/util-linux/

## Prepare
- Depends on `bison`; not `byacc`?
- Depends on `gawk`? `tools/all_syscalls` hardcodes `gawk`
- Depends on `libcap-ng` to build `setpriv` which we do not need
- Depends on `python`?
- Use `autoreconf -vfis` as `./autogen.sh` requires GNU `gettext` (not `gettext-tiny`), `gtkdocize` and `bison`

## Configure
- `jobserver` is disabled by default (see `configure`)
- `werror` is disabled by default (see `configure.ac`)
- `fuzzing-engine` and `coverage` are disabled by default (see `configure.ac`)
- `asan` and `ubsan` are disabled by default (see `configure.ac`)
- `gtk-doc` is disabled by default (see `configure`)
- `largefile` support is enabled by default (see `configure`)
- `--disable-all-programs` disables all binaries and libraries including:
  - `liblastlog2` and its utilities and `pam_lastlog2` (see `configure.ac`)
  - `libmount` and its utilities including `pylibmount` (see `configure.ac`)
  - `libsmartcols` and its utilities (see `configure.ac`)
  - `libfdisk` and its utilities (see `configure.ac`)
- `chfn-chsh-password` and `chsh-only-listed` check for `UL_REQUIRES_HAVE([chfn_chsh])` (see `configure.ac`)
- `hwclock-cmos` also checks for `hwclock`
- `hwclock-gpl3` sets `USE_HWCLOCK_GPLv3_DATETIME` and is only relevant if `hwclock` is being built (see `configure.ac` and `hwclock.c`)
- `pg-bell` sets `PG_BELL` and is only relevant if `pg` is being built (see `configure.ac` and `pg.c`)
- `login-chown-vcs` sets `LOGIN_CHOWN_VCS` which is only relevant if `login` is being built (see `configure.ac` and `login.c`)
- `login-stat-mail` sets `LOGIN_STAT_MAIL` which is only relevant if `login` is being built (see `configure.ac` and `login.c`)
- `login-lastlog` sets `USE_LOGIN_LASTLOG` which is only relevant if `login` is being built (see `configure.ac` and `login.c`)
- Explicitly disable `bash-completion` as it is enabled by default (see `configure.ac`)
- `UL_REQUIRES_BUILD` shows what utilities depend on what libraries/utilities (see `configure.ac`)
- Explicitly disable `asciidoc` and `poman` as the default is to `check` (see `configure.ac`)
- Explicitly disable `widechar` as it defaults to `check` and we disable all programs (including ones that check for it)
- Do not enable `libuuid-force-uuidd` as we do not provide `uuidd` and the default is disabled
- Explicitly disable `makeinstall-chown`, `makeinstall-setuid` and `makeinstall-tty-setgid` as they are enabled by default (see `configure.ac`)
- `vendordir` defaults to an empty value and is only relevant when `libeconf` is enabled (see `configure.ac`)
- Both `fs-paths-default` and `fs-paths-extra` feed the same `FS_SEARCH_PATH` macro and are only relevant when `libmount` is enabled (see `configure.ac` and `libmount/src/context.c`)
- `libmount-mountfd-support` sets `HAVE_MOUNTFD_API` which is only relevant when `libmount` is enabled (see `configure.ac`)
- No need to `--disable-static-programs` as it defaults to an empty value and we already `--disable-all-programs` (see `configure.ac`)

- Explicitly specify `--bindir` and `--libdir` as it defaults to `/bin` and `/lib` even with `--prefix=/usr`
- `/etc/adjtime` should be `/var/lib/hwclock/adjtime` according to FHS (both Alpine and Arch are using an old directory version) https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch05s08.html#varlibhwclockStateDirectoryForHwclo
- If the `adjtime` file does not exist, the default is `utc`
- `musl` provides its own `sys/ttydefaults.h`, while Alpine provides a separate version
- `raw` requires `raw.h` which is only provided by `glibc` as `linux/raw.h` was removed in `5.14`
- `col` requires `glibc` (disabled by default on `musl`)
- `more` depends on `libmagic` from `file`
- Uses `ncursesw` over `ncurses` so do not pass `--with-curses`
- Use `su` from `toybox` or `util-linux` as recommended by `shadow`
- `runuser` and `su` from `util-linux` both require `pam`
- Disable `pg` as it uses `vidputs()` which is not provided by `netbsd-curses`
- Alpine and Arch use `login` and `su` from `util-linux`
- `--enable-sulogin-emergency-mount`: check if it requires `pam` and if `shadow` provides it
- `--disable-year2038`: check if it requires `logind` and `pam`
- `--without-libmagic`: check if it requires `file`
- `--with-cryptsetup`: check if it requires `systemd`; only works with `systemd`
- Check `--disable-use-tty-group`
- `lsblk` requires `/sys/dev/block`?

## Other
- glaucus only provides `libblkid` and `libuuid` from `util-linux`

## References
- https://bugzilla.redhat.com/show_bug.cgi?id=1984771
- https://github.com/sabotage-linux/sabotage/commit/1f3b7032769f0ce27cde3ac7490d02f0393c9a5a
- https://github.com/shadow-maint/shadow/issues/464
- https://gitlab.alpinelinux.org/alpine/aports/-/issues/11730
