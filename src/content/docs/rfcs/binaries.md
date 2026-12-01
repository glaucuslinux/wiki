---
title: Binaries
description: An opinionated Linux® distribution based on musl libc and toybox
---

## coreutils
### Required Binaries with Provider
- [:         toybox (`[` included in `test.c`)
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

### Unnecessary Binaries with Provider
* The current provider (if any) is listed in the case glaucus needs the binary in the future
* Some of the binaries are currently implemented by `toybox`, some are planned, and some will not be implemented at all

- arch:      toybox (same as `uname -m`)
- b2sum      (see `toybox-0.8.13/www/roadmap.html`)
- basenc     (see `toybox-0.8.13/www/roadmap.html`)
- chcon      (see `toybox-0.8.13/www/roadmap.html`) (`selinux`)
- csplit     (see `toybox-0.8.13/www/roadmap.html`)
- dir        (see `toybox-0.8.13/www/roadmap.html`)
- dircolors  (see `toybox-0.8.13/www/roadmap.html`)
- factor:    toybox
- fmt:       toybox
- hostid:    toybox (example)
- join       (see `toybox-0.8.13/www/roadmap.html`)
- logname:   toybox
- numfmt     (see `toybox-0.8.13/www/roadmap.html`)
- pathchk    (see `toybox-0.8.13/www/roadmap.html`)
- pinky      (see `toybox-0.8.13/www/roadmap.html`)
- pr         (see `toybox-0.8.13/www/roadmap.html`)
- ptx        (see `toybox-0.8.13/www/roadmap.html`)
- runcon:    toybox (android) (`selinux`)
- stdbuf     (see `toybox-0.8.13/www/roadmap.html`)
- sum        (see `toybox-0.8.13/www/roadmap.html`) (deprecated, use `cksum` instead)
- unexpand   (see `toybox-0.8.13/www/roadmap.html`)
- users      (see `toybox-0.8.13/www/roadmap.html`)
- vdir       (see `toybox-0.8.13/www/roadmap.html`)
- who:       toybox (`utmp`)

## procps
### Required Binaries with Provider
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

### Unnecessary Binaries with Provider
- hugetop
- pidof:     toybox (use `pgrep` instead)
- skill
- slabtop    (see `toybox-0.8.13/www/roadmap.html`)
- snice
- tload      (see `toybox-0.8.13/www/roadmap.html`)
- w:         toybox (`utmp`)

## psmisc
### Required Binaries with Provider
- killall:   toybox

### Unnecessary Binaries with Provider

## Old
No differences or additional tools in glaucus in:
- e2fsprogs (fuse2fs: additional in glaucus)
- psmisc (identical)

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
