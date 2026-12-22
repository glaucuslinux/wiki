---
title: util-linux
description: An opinionated Linux® distribution based on musl libc and toybox
---

## TODO
### Prepare
- Check if `util-linux` builds fine with `byacc` and `wak` or are `bison` and `gawk` required?
- Check if we can use `./autogen.sh` or stick with `autoreconf -vfis` as `./autogen.sh` requires GNU `gettext` (not `gettext-tiny`), `gtkdocize` and `bison`
- Check if we can remove `util-linux` completely:
  - Currently we disable all binaries from `util-linux` and use `toybox` as the main provider
  - We only require `libblkid` for `finit`'s `keventd` (if we decide to stick with `mdevd` then `keventd` and `libblkid` will not be needed)
  - We only require `libuuid` for `erofs-utils` (which is optional and can be removed as well?)

---

## Update
- https://kernel.org/pub/linux/utils/util-linux/
- https://github.com/util-linux/util-linux/tags

---

## Prepare
- No need to provide `sys/ttydefaults.h` as `musl` provides its own copy
- `col` requires `glibc` (disabled by default on `musl`)
- `lsblk` requires `/sys/dev/block`
- `more` has an optional dependency on `libmagic` from `file`
- `pg` uses `vidputs()` which is not provided by `netbsd-curses`
- `raw` requires `raw.h` which is only provided by `glibc` as `linux/raw.h` was removed in `5.14`
- `runuser` and `su` from `util-linux` both require `pam`
- `shadow` recommends against using its own `su` and suggests `util-linux su` (we use `toybox su` instead)

---

## Configure
- `UL_REQUIRES_BUILD` shows what utilities depend on what libraries/utilities (see `configure.ac`)
- `jobserver` is disabled by default (see `configure`)
- `werror` is disabled by default (see `configure.ac`)
- `asan` and `ubsan` are disabled by default (see `configure.ac`)
- `fuzzing-engine` and `coverage` are disabled by default (see `configure.ac`)
- `gtk-doc` is disabled by default (see `configure`)
- `largefile` support is enabled by default (see `configure`)
- No need to `--disable-static-programs` as it defaults to an empty value and we already `--disable-all-programs` (see `configure.ac`)
- `--disable-all-programs` disables all binaries and libraries including:
  - `liblastlog2` and its utilities and `pam_lastlog2` (see `configure.ac`)
  - `libmount` and its utilities including `pylibmount` (see `configure.ac`)
  - `libsmartcols` and its utilities (see `configure.ac`)
  - `libfdisk` and its utilities (see `configure.ac`)
- Explicitly disable `asciidoc` and `poman` as the default is to `check` (see `configure.ac`)
- Explicitly disable `widechar` as it defaults to `check` and we disable all programs (including ones that check for it)
- Do not enable `libuuid-force-uuidd` as we do not provide `uuidd` and the default is disabled
- `libmount-mountfd-support` sets `HAVE_MOUNTFD_API` which is only relevant when `libmount` is enabled (see `configure.ac`)
- `plymouth_support` sets `USE_PLYMOUTH_SUPPORT` which is only relevant when `agetty` and `sulogin` are being built (see `configure.ac`, `agetty.c` and `sulogin.c`)
- `hwclock-cmos` also checks for `hwclock`
- `hwclock-gpl3` sets `USE_HWCLOCK_GPLv3_DATETIME` and is only relevant if `hwclock` is being built (see `configure.ac` and `hwclock.c`)
- `chfn-chsh-password` and `chsh-only-listed` check for `UL_REQUIRES_HAVE([chfn_chsh])` (see `configure.ac`)
- `login-chown-vcs` sets `LOGIN_CHOWN_VCS` which is only relevant when `login` is being built (see `configure.ac` and `login.c`)
- `login-stat-mail` sets `LOGIN_STAT_MAIL` which is only relevant when `login` is being built (see `configure.ac` and `login.c`)
- `login-lastlog` sets `USE_LOGIN_LASTLOG` which is only relevant when `login` is being built (see `configure.ac` and `login.c`)
- Explicitly disable `bash-completion` as it is enabled by default (see `configure.ac`)
- `pg-bell` sets `PG_BELL` and is only relevant if `pg` is being built (see `configure.ac` and `pg.c`)
- Both `fs-paths-default` and `fs-paths-extra` feed the same `FS_SEARCH_PATH` macro and are only relevant when `libmount` is enabled (see `configure.ac` and `libmount/src/context.c`)
- `use-tty-group` sets `USE_TTY_GROUP` which is only relevant when `wall` and `write` are being built (see `configure.ac` and `Makefile.in`)
- `sulogin-emergency-mount` sets `USE_SULOGIN_EMERGENCY_MOUNT` which is only relevant when `sulogin` is being built (see `configure.ac` and `sulogin.c`)
- `usrdir-path` sets `USE_USRDIR_PATHS_ONLY` which removes `/bin` and `/sbin` from `PATH` which is only irrelevant as we `--disable-all-programs` and we already provide `/bin` and `/sbin` as symlinks to `/usr/bin` (see `configure.ac`)
- Explicitly disable `makeinstall-chown`, `makeinstall-setuid` and `makeinstall-tty-setgid` as they are enabled by default (see `configure.ac`)
- `colors-default` sets `USE_COLORS_BY_DEFAULT` which is irrelevant as we `--disable-all-programs` (see `configure.ac`)
- No need to set `--with-pkgconfigdir` as `usrlib_execdir` resolves to `/usr/lib` (see `config.status`)
- No need to pass `--without-html-dir` as we `gtk-doc` is already disabled by default and passing `--without-html-dir` causes `HTML_DIR` to be set to `no` which is wrong (see `config.log` and `config.status`)
- `--without-util` disables `libutil` support which is irrelevant as we `--disable-all-programs` including `script`, `scriptlive` and `scriptreplay` and `musl` already provides `openpty` (see `configure.ac`)
- `selinux` support is disabled by default (see `configure.ac`)
- `audit` support is disabled by default (see `configure.ac`)
- Explicitly disable `udev` support as it defaults to `auto` and `HAVE_UDEV` is only relevant when `findmnt` and `lsblk` are being built (see `configure.ac` and `Makefile.in`)
- Explicitly disable `ncurses` and `ncursesw` support as they default to `auto` and `HAVE_NCURSES` and `HAVE_NCURSESW` are irrelevant as we `--disable-all-programs` (see `configure.ac`)
- `slang` support is disabled by default and sets `HAVE_SLANG` which is irrelevant as we already `--disable-all-programs` (see `configure.ac`)
- Explicitly disable `tinfo` and `readline` support as they default to `auto` and `HAVE_TINFO` and `HAVE_READLINE` are irrelevant as we `--disable-all-programs` (see `configure.ac` and `Makefile.in`)
- `utempter` support is disabled by default (see `configure.ac`)
- Explicitly disable `cap-ng` as `HAVE_CAP_NG` is only relevant when `setpriv` is being built (see `configure.ac` and `setpriv.c`)
- Explicitly disable `libz` support as it defaults to `auto` which is only relevant when `crc32` support is needed for `cramfs` both the `fsck` and `mkfs` (see `configure.ac`)
- Explicitly disable `libmagic` support as it defaults to `auto` and sets `HAVE_MAGIC` which is irrelevant with `--disable-all-programs` (see `configure.ac`)
- Explicitly disable `user` support as it defaults to `check` and `libuser` is only relevant when `chsh` is being built (see `configure.ac` and `chsh.c`)
- Explicitly disable `btrfs` support as it defaults to `check` for `linux/btrfs.h` for `libmount` which is not being built (see `configure.ac` and `libmount/src/`)
- Explicitly disable `systemd` support as the default is to `check` (see `configure.ac`)
- No need to pass `--without-systemdsystemunitdir`, `--without-tmpfilesdir` and `--without-sysusersdir` as they are only checked when `systemd` support is enabled (see `configure.ac`)
- `smack` support is disabled by default (see `configure.ac`)
- Explicitly disable `econf` support as the default is to `check` for `libeconf` to provide an alternate method to parse configuration files instead of the built-in parser (`libblkid` checks for it and currently `util-linux` has no plans of deprecating the older built-in parser) (see `configure.ac` and `libblkid/src/`)
- `vendordir` defaults to an empty value and is only relevant when `libeconf` is enabled (see `configure.ac`)
- No need to pass `--without-bashcompletiondir` as it is only checked when `bash-completion` support is enabled (see `configure.ac`)
- `--without-python` unsets `python-sys-prefix`, `python_prefix` and `python_exec_prefix` (see `configure`, `config.log` and `config.status`)
- `cryptsetup` defaults to `no` and it sets `HAVE_CRYPTSETUP` which is only relevant when `libmount` is being built (see `configure.ac` and `libmount/src/`)
- No need to set `SOLIB_CFLAGS` and `SOLIB_LDFLAGS` as they only get appended to the default `CFLAGS` and `LDFLAGS` which we already export
- No need to set `ADJTIME_PATH` as we already `--disable-all-programs` and `toybox hwclock` defaults to `utc` and does not read or write to `adjtime` while `toybox rtcwake` does read `/etc/adjtime` and defaults to `utc` when `/etc/adjtime` is absent

---

## Package
- `install` and `install-strip` targets create a `$dir/usr/sbin` directory unless `usrsbin_execdir=/usr/bin` is passed to `make` (passing it to `configure` does nothing)

---

## Other
- glaucus only provides `libblkid` and `libuuid` from `util-linux`

---

## References
- https://bugzilla.redhat.com/show_bug.cgi?id=1984771
- https://github.com/sabotage-linux/sabotage/commit/1f3b7032769f0ce27cde3ac7490d02f0393c9a5a
- https://github.com/shadow-maint/shadow/issues/464
- https://gitlab.alpinelinux.org/alpine/aports/-/issues/11730
