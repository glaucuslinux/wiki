---
title: toybox
description: An opinionated Linux® distribution based on musl libc and toybox
---

## Update
- https://landley.net/toybox/downloads/
- https://github.com/landley/toybox/tags

## Prepare
- Depends on `linux-headers`

- Do we need to run `scripts/genconfig.sh` before `make`?
- `scripts/genconfig.sh` and tests depend on `bash`
- `toybox`'s `ip` is unable to set interfaces up
- `musl` recommends using `getconf` (and `iconv`?) from `toybox`
- `toybox`'s `sysctl —system` vs `-p`
- `sysctl.d` directory is better than `sysctl.conf` file as you're just dropping files in there instead of editing a file in place
- `sysctl` configuration: https://github.com/k4yt3x/sysctl
- This symbol is always set: `TOYBOX_UTMPX=y`
- Provides better SELinux support compared to `busybox`
- `toybox`'s commands for android only show when cross-compiling for android
- `sbase` utilities (e.g. `rm`) do not work well with autotools
- `sbase` and `ubase` utilities can be built as single binaries (`sbase-box` and `ubase-box` respectively) similar to busybox and toybox
- consider enabling `tree` and other useful utilities without bloating the overall size of the final executable

## Replaces
- `bc`
  - `toybox`'s `bc` is at least 20 times slower for larger numbers despite being based on gavin's implementation
  - `toybox` also does not provide `dc`
- `bzip2`
- `coreutils`
- `diffutils`
- `findutils`
  - `toybox`'s `find` is approximately two times slower
  - `find -delete` is not POSIX but `toybox find` supports it still
- `grep`
  - `toybox`'s `grep` is at least 10 times slower
- `gzip`
- `kmod`
- `libarchive`'s `bsdcpio`
  - `toybox`'s `cpio` defaults to `newc`, and is as fast as `bsdcpio`
  - `-H newc` causes a kernel panic
  - not using `-H newc` causes cpio magic coruption instead (does not panic though)
- `parted`'s `partprobe`
- `patch`
  - `toybox`'s `patch` already does `--no-backup-if-mismatch` by default
- `pciutils`
  - `hwdata` provides the necessary `.ids` files
- `procps-ng`
  - `toybox` provides `top` but not `hugetop`, `pidwait`, `slabtop` (planned) and `tload` (not planned)
- `psmisc`
  - `toybox` is planning on providing `fuser`, `pstree`, `peekfd` and `prtstat` (but not `pslog` or `pstree.x11`)
- `sed`
- `shadow`
  - no `usermod` or `gpasswd`
  - buggy `useradd` and `userdel` (use `groupadd` and `groupdel` to add/remove existing users to existing groups)?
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
- `file`
  - limited `file` implementation
- `fping`
  - limited `ping` implementation
- `git`
  - use `got` instead?
- `iproute2`
- `kbd`
  - busybox has `loadkmap` which "works" with the older `bkeymaps` (`kbd`'s predecessor)
- `less`
  - limited implementation
- `mandoc`
  - limited `man` implementation, but we don't provide `man` pages so it doesn't matter
- `neatvi`
  - limited `vi` implementation
- `sdhcp`
- `wget2`
  - limited `wget` implementation
  - use `curl` instead
- `xz`

## Shell Builtins
- `.` (POSIX) (bash, dash, oksh, yash)
- `:` (POSIX) (bash, dash, oksh, yash)
- `alias`/`unalias` (bash, dash, oksh, yash)
- `bg` (bash, dash, oksh, yash)
- `break` (POSIX) (bash, dash, oksh, yash)
- `cd` (bash, dash, oksh, yash)
- `command` (bash, dash, oksh, yash)
- `continue` (POSIX) (bash, dash, oksh, yash)
- `echo` (bash, dash, oksh) (yash: substitutive built-in for `/usr/bin/echo`)
- `eval` (POSIX) (bash, dash, oksh, yash)
- `exec` (POSIX) (bash, dash, oksh, yash)
- `exit` (POSIX) (bash, dash, oksh, yash)
- `export` (POSIX) (bash, dash, oksh, yash); execline has an `export` builtin?
- `false` (bash, dash, oksh, yash)
- `fc` (bash, dash, oksh, yash)
- `fg` (bash, dash, oksh, yash)
- `getopts` (bash, dash, oksh, yash)
- `hash` (bash, dash, yash) (oksh: alias for `alias -t`)
- `history` (bash, oksh, yash) (oksh: alias for `fc -l`)
- `jobs` (bash, dash, oksh, yash)
- `kill` (bash, dash, oksh, yash)
- `local` (bash, dash, yash) (oksh: alias for `typeset`)
- `printf` (bash, dash, oksh, yash)
- `pwd` (bash, dash, oksh) (yash: substitutive built-in for `/usr/bin/pwd`)
- `read` (bash, dash, oksh, yash)
- `readonly` (POSIX) (bash, dash, oksh, yash)
- `return` (POSIX) (bash, dash, oksh, yash)
- `set` (POSIX) (bash, dash, oksh, yash)
- `shift` (POSIX) (bash, dash, oksh, yash)
- `suspend` (bash, oksh, yash)
- `test`/`[` (bash, dash, oksh) (yash: substitutive built-in for `/usr/bin/test` and `/usr/bin/[` respectively)
- `times` (POSIX) (bash, dash, oksh, yash)
- `trap` (POSIX) (bash, dash, oksh, yash)
- `true` (bash, dash, oksh, yash)
- `type` (bash, dash, oksh, yash)
- `typeset` (bash, oksh, yash)
- `ulimit` (bash, dash, oksh, yash)
- `umask` (bash, dash, oksh, yash)
- `unset` (POSIX) (bash, dash, oksh, yash)
- `wait` (bash, dash, oksh, yash)

### Shell Builtins Provided by toybox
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

### Uncommon Builtins Not Found in Different shells
- `abbr` (bash, dash, oksh, yash)
- `alloc` (bash, dash, oksh, yash)
- `autoload` (bash, dash, yash) (oksh: alias for `typeset -fu`)
- `bindkey` (bash, dash, oksh) (yash: elective builtin)
- `bye` (bash, dash, oksh, yash)
- `cap` (bash, dash, oksh, yash)
- `chdir` (bash, oksh, yash) (`dash` surprisingly provides this builtin)
- `clone` (bash, dash, oksh, yash)
- `comparguments` (bash, dash, oksh, yash)
- `compcall` (bash, dash, oksh, yash)
- `compctl` (bash, dash, oksh, yash)
- `compdescribe` (bash, dash, oksh, yash)
- `compfiles` (bash, dash, oksh, yash)
- `compgroups` (bash, dash, oksh, yash)
- `compound` (bash, dash, oksh, yash)
- `compquote` (bash, dash, oksh, yash)
- `comptags` (bash, dash, oksh, yash)
- `comptry` (bash, dash, oksh, yash)
- `compvalues` (bash, dash, oksh, yash)
- `disable` (bash, dash, oksh, yash)
- `dosh` (bash, dash, oksh, yash)
- `dot` (bash, dash, oksh, yash)
- `echotc` (bash, dash, oksh, yash)
- `echoti` (bash, dash, oksh, yash)
- `enum` (bash, dash, oksh, yash)
- `float` (bash, dash, oksh, yash)
- `foreach` (bash, dash, oksh, yash)
- `hist` (bash, dash, oksh, yash)
- `limit` (bash, dash, oksh, yash)
- `map` (bash, dash, oksh, yash)
- `nameref` (bash, dash, oksh, yash)
- `notify` (bash, dash, oksh, yash)
- `rehash` (bash, dash, oksh, yash)
- `repeat` (bash, dash, oksh, yash)
- `savehistory` (bash, dash, oksh, yash)
- `setenv` (bash, dash, oksh, yash)
- `stop` (bash, dash, yash) (oksh: alias for `kill -STOP`)
- `unhash` (bash, dash, oksh, yash)
- `unlimit` (bash, dash, oksh, yash)

### Shell Keywords
- `case` (bash, dash, oksh, yash)
- `do` (bash, dash, oksh, yash)
- `done` (bash, dash, oksh, yash)
- `elif` (bash, dash, oksh, yash)
- `else` (bash, dash, oksh, yash)
- `esac` (bash, dash, oksh, yash)
- `fi` (bash, dash, oksh, yash)
- `for` (bash, dash, oksh, yash)
- `function` (bash, oksh, yash)
- `if` (bash, dash, oksh, yash)
- `in` (bash, dash, oksh, yash)
- `select` (bash, oksh)
- `then` (bash, dash, oksh, yash)
- `time` (bash, oksh)
- `until` (bash, dash, oksh, yash)
- `while` (bash, dash, oksh, yash)

### Bashisms Builtins
- `caller`
- `compgen`
- `declare`
- `enable`
- `logout`
- `mapfile`
- `readarray`
- `shopt`
- `source`

### Okshisms Builtins
- `integer` (alias for `typeset -i`)
- `print`
- `whence`

### Custom Builtins
- `bind` (bash, oksh)
- `builtin` (bash, oksh)
- `complete` (bash, yash)
- `dirs` (bash, yash)
- `disown` (bash, yash)
- `help` (bash, yash)
- `let` (bash, oksh)
- `popd` (bash, yash)
- `pushd` (bash, yash)

## References
- https://android.googlesource.com/platform/system/core/+/master/shell_and_utilities/README.md
- https://apertis.org/concepts/distribution/coreutils-replacement/
- https://codeberg.org/sewn/kiss-repo/commit/c7449c660d048034b3da358efe0a4d8526c8019b
- https://core.suckless.org/sbase/
- https://core.suckless.org/ubase/
- https://github.com/chimera-linux/chimerautils
- https://github.com/dcantrell/bsdutils
- https://github.com/evilusean/Pysean/blob/main/NoBloatTools
- https://github.com/ibara/baseutils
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
- https://landley.net/toybox/help.html
- https://landley.net/toybox/index.html
- https://landley.net/toybox/roadmap.html
- https://landley.net/toybox/status.html
- https://lists.landley.net/pipermail/toybox/2024-February/009084.html
- https://openwall.com/lists/musl/2013/11/09/3
- https://packages.gentoo.org/categories/app-alternatives
- https://source.android.com/security/selinux/device-policy
- https://tools.suckless.org/9base/
- https://youtube.com/@roblandley1154
- https://youtube.com/watch?v=Sk9TatW9ino
