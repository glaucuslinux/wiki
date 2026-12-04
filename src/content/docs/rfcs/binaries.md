---
title: Binaries
description: An opinionated Linux® distribution based on musl libc and toybox
---

- Below are the binaries glaucus needs listed with their provider(s)
- We also mention the provider for binaries not currently used if we ever need them in the future for whatever reason
- toybox: currently implemented by `toybox`
- planned: planned by `toybox`
- not: not planned at all by `toybox`

## coreutils
### Necessary
- [:         toybox (`[` included in `test.c`)
- arch:      toybox (`arch` included in `uname.c`)
- base32:    toybox (`base32` included in `base64.c`)
- base64:    toybox
- basename:  toybox
- cat:       toybox
- chgrp:     toybox
- chmod:     toybox
- chown:     toybox (`chown` included in `chgrp.c`)
- chroot:    toybox
- cksum:     toybox
- comm:      toybox
- cp:        toybox
- cut:       toybox
- date:      toybox
- dd:        toybox
- df:        toybox
- dirname:   toybox
- du:        toybox
- echo:      toybox
- env:       toybox
- expand:    toybox
- expr:      toybox (pending)
- false:     toybox
- fold:      toybox
- groups:    toybox (`groups` included in `id.c`) (same as `id -Gn`)
- head:      toybox
- id:        toybox
- install:   toybox (`install` included in `cp.c`)
- link:      toybox (prefer `ln` instead)
- ln:        toybox
- logname:   toybox (`logname` included in `id.c`)
- ls:        toybox
- md5sum:    toybox (`md5sum` included in `md5sum.c`)
- mkdir:     toybox
- mkfifo:    toybox
- mknod:     toybox
- mktemp:    toybox
- mv:        toybox (`mv` included in `cp.c`)
- nice:      toybox
- nl:        toybox
- nohup:     toybox
- nproc:     toybox (`nproc` included in `taskset.c`)
- od:        toybox
- paste:     toybox
- printenv:  toybox
- printf:    toybox
- pwd:       toybox
- readlink:  toybox
- realpath:  toybox (`realpath` included in `readlink.c`)
- rm:        toybox
- rmdir:     toybox
- seq:       toybox
- sha1sum:   toybox (`sha1sum` included in `md5sum.c`)
- sha224sum: toybox (`sha224sum` included in `md5sum.c`)
- sha256sum: toybox (`sha256sum` included in `md5sum.c`)
- sha384sum: toybox (`sha384sum` included in `md5sum.c`)
- sha512sum: toybox (`sha512sum` included in `md5sum.c`)
- shred:     toybox (prefer `rm` instead)
- shuf:      toybox
- sleep:     toybox
- sort:      toybox
- split:     toybox
- stat:      toybox
- stty:      toybox (pending)
- sync:      toybox
- tac:       toybox
- tail:      toybox
- tee:       toybox
- test:      toybox
- timeout:   toybox
- touch:     toybox
- tr:        toybox (pending)
- true:      toybox
- truncate:  toybox
- tsort:     toybox
- tty:       toybox
- uname:     toybox
- uniq:      toybox
- unlink:    toybox (prefer `ln` and `rm` instead)
- wc:        toybox
- whoami:    toybox (`whoami` included in `id.c`)
- yes:       toybox

### Unnecessary
- b2sum:     planned (see `toybox-0.8.13/www/roadmap.html`)
- basenc:    not     (see `toybox-0.8.13/www/roadmap.html`)
- chcon:     toybox  (android) (`selinux`)
- csplit:    toybox  (pending)
- dir:       not     (see `toybox-0.8.13/www/roadmap.html`)
- dircolors: not     (see `toybox-0.8.13/www/roadmap.html`)
- factor:    toybox
- fmt:       toybox
- hostid:    toybox  (example)
- join:      planned (see `toybox-0.8.13/www/roadmap.html`)
- numfmt:    planned (see `toybox-0.8.13/www/roadmap.html`)
- pathchk:   not     (see `toybox-0.8.13/www/roadmap.html`)
- pinky:     not     (see `toybox-0.8.13/www/roadmap.html`)
- pr:        not     (see `toybox-0.8.13/www/roadmap.html`)
- ptx:       not     (see `toybox-0.8.13/www/roadmap.html`)
- runcon:    toybox  (android) (`selinux`)
- stdbuf:    not     (see `toybox-0.8.13/www/roadmap.html`)
- sum:       not     (see `toybox-0.8.13/www/roadmap.html`) (deprecated, use `cksum` instead)
- unexpand:  planned (see `toybox-0.8.13/www/roadmap.html`)
- users:     not     (see `toybox-0.8.13/www/roadmap.html`)
- vdir:      not     (see `toybox-0.8.13/www/roadmap.html`) (use `ls` instead)
- who:       toybox  (`utmp`)

---

## procps
### Necessary
- free:      toybox
- kill:      toybox
- pgrep:     toybox (`pgrep` included in `ps.c`)
- pkill:     toybox (`pkill` included in `ps.c`)
- pmap:      toybox
- ps:        toybox
- pwdx:      toybox
- sysctl:    toybox
- top:       toybox (`top` included in `ps.c`)
- uptime:    toybox
- vmstat:    toybox
- watch:     toybox

### Unnecessary
- hugetop
- pidof:     toybox (use `pgrep` instead)
- skill
- slabtop:   planned (see `toybox-0.8.13/www/roadmap.html`)
- snice
- tload:     not (see `toybox-0.8.13/www/roadmap.html`)
- w:         toybox (`utmp`)

---

## psmisc
### Necessary
- fuser:      planned (see `toybox-0.8.13/www/roadmap.html`)
- killall:    toybox
- prtstat:    planned (see `toybox-0.8.13/www/roadmap.html`)
- pstree:     planned (see `toybox-0.8.13/www/roadmap.html`)

### Unnecessary
- peekfd:     planned (see `toybox-0.8.13/www/roadmap.html`)
- pslog:      not (see `toybox-0.8.13/www/roadmap.html`)
- pstree.x11: not (see `toybox-0.8.13/www/roadmap.html`)

---

## kmod
### Necessary
- depmod:     not (see `toybox-0.8.13/www/roadmap.html`) (mentioned in `modprobe.c`)
- lsmod:      toybox
- modinfo:    toybox
- modprobe:   toybox (pending)

### Unnecessary
- insmod:     toybox (necessary for now because `modprobe` is pending)
- rmmod:      toybox (necessary for now because `modprobe` is pending)

---

## diffutils
### Necessary
- cmp:        toybox
- diff:       toybox (pending)

### Unnecessary
- diff3:      planned (see `toybox-0.8.13/www/roadmap.html`)
- sdiff:      planned (see `toybox-0.8.13/www/roadmap.html`)

---

## findutils
### Necessary
- find:       toybox
- xargs:      toybox

### Unnecessary
- locate:     not (see `toybox-0.8.13/www/roadmap.html`)
- updatedb:   not (see `toybox-0.8.13/www/roadmap.html`)

---

## patch
### Necessary
- patch:      toybox (does `--no-backup-if-mismatch` by default)

---

## sed
### Necessary
- sed:        toybox

---

## grep
### Necessary
- grep:       toybox

### Unnecessary
- egrep:      toybox (`egrep` included in `grep.c` and automatically uses `grep -E` instead)
- fgrep:      toybox (`fgrep` included in `grep.c` and automatically uses `grep -F` instead)

---

## e2fsprogs
### Necessary
- badblocks:  e2fsprogs (`e2fsck -c` requires `badblocks`)
              toybox not (see `toybox-0.8.13/www/roadmap.html`)
- chattr:     toybox (`chattr` included in `lsattr.c`)
- e2fsck:     e2fsprogs (`fsck.ext2`, `fsck.ext3` and `fsck.ext4` are symlinks to `e2fsck`)
              toybox planned only for `ext2` and `ext3` (see `toybox-0.8.13/www/roadmap.html`)
- lsattr:     toybox (`lsattr` included in `lsattr.c`)
- mke2fs:     e2fsprogs (`mkfs.ext2`, `mkfs.ext3` and `mkfs.ext4` are symlinks to `mke2fs`)
              toybox planned only for `ext2` and `ext3` (see `toybox-0.8.13/www/roadmap.html`)
- resize2fs:  e2fsprogs
              toybox planned (see `toybox-0.8.13/www/roadmap.html`)
- tune2fs:    e2fsprogs (`e2label` is a symlink to `tune2fs`)
              toybox planned (see `toybox-0.8.13/www/roadmap.html`)

### Unnecessary
- compile_et:   e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- debugfs:      e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- dumpe2fs:     e2fsprogs (`e2mmpstatus` is a symlink to `tune2fs`)
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- e2freefrag:   e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- e2image:      e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- e2scrub:      e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- e2scrub_all:  e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- e2undo:       e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- e4crypt:      e2fsprgs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- e4defrag:     e2fsprgs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- filefrag:     e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- fuse2fs:      e2fsprogs
- logsave:      e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- mk_cmds:      e2fsprogs
                toybox not (see `toybox-0.8.13/www/roadmap.html`)
- mklost+found: e2fsprogs (`mke2fs` creates `/lost+found` automatically at format time, and `e2fsck` also creates it if missing)
                toybox not (see `toybox-0.8.13/www/roadmap.html`)

---

## bc
### Necessary
- bc:           toybox (pending)

### Unnecessary
- dc            (use `bc` instead)

---

## pciutils
### Necessary
- lspci:        toybox (`lspci` included in `lsusb.c`)

### Unnecessary
- pcilmr
- setpci
- update-pciids

---

## usbutils
### Necessary
- lsusb:        toybox

### Unnecessary
- lsusb.py
- usb-devices   (use `lsusb -t` instead)
- usbhid-dump
- usbreset

---

## util-linux
### Necessary

### Unnecessary
- uuidd:        util-linux
- uuidgen:      toybox

---

## References
- https://en.wikipedia.org/wiki/E2fsprogs
- https://en.wikipedia.org/wiki/List_of_GNU_Core_Utilities_commands
- https://en.wikipedia.org/wiki/Util-linux
- https://github.com/chimera-linux/chimerautils
- https://github.com/dcantrell/bsdutils
- https://heirloom-ng.pindorama.net.br
- https://landley.net/toybox/index.html
- https://landley.net/toybox/roadmap.html
- https://landley.net/toybox/status.html
- https://packages.gentoo.org/categories/app-alternatives
- https://wiki.gentoo.org/wiki/Project:Base/Alternatives
- https://wiki.archlinux.org/title/core_utilities
