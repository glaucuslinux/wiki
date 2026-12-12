---
title: Binaries
description: An opinionated Linux® distribution based on musl libc and toybox
---

- This page lists the binaries provided by glaucus with their respective provider(s)
- Providers are mentioned for both necessary and unnecessary binaries in case they are needed for whatever reason
- Key:
```
- "## $package (toybox)":   "$package" has been replaced by toybox
- "$binary: toybox":        "$binary" implemented by "toybox"
- "$binary: pending":       "$binary" has pending implementation by "toybox" (necessary ones are prefixed with a "*")
- "$binary: planned":       "$binary" planned but not implemented yet by "toybox"
- "$binary: not":           "$binary" not planned by "toybox"
- "$binary: not mentioned": "$binary" not mentioned at all by "toybox" ("grep" shows nothing)
- "* $binary:":             "$binary" is necessary regarding of implementation status by "toybox"
- "# $binary:":             "$binary" currently not necessary but may become necessary in the future
- "! $binary:":             "$binary" provided by its original "## $package" and not by "toybox"
```

---

## bc (toybox)
### Necessary
```
* bc: pending
```

### Unnecessary
```
- dc: planned (use `bc` instead)
```

---

## bzip2 (toybox for the binaries)
- `toybox` provides the binaries while `bzip2` provides the headers and libraries
### Necessary
```
* bzip2:        not           (see `toybox-0.8.13/www/roadmap.html`)
- bunzip2:      toybox        (`bunzip2` included in `bzcat.c`)
- bzcat:        toybox
```

### Unnecessary
```
- bzcmp:        planned       (see `toybox-0.8.13/www/roadmap.html`)
- bzdiff:       planned       (see `toybox-0.8.13/www/roadmap.html`)
- bzegrep:      planned       (see `toybox-0.8.13/www/roadmap.html`)
- bzexe:        not mentioned
- bzfgrep:      planned       (see `toybox-0.8.13/www/roadmap.html`)
- bzgrep:       planned       (see `toybox-0.8.13/www/roadmap.html`)
- bzip2recover: not           (see `toybox-0.8.13/www/roadmap.html`) (fetch corrupt archive again instead of `bzip2recover`ing it)
- bzless:       planned       (see `toybox-0.8.13/www/roadmap.html`)
- bzmore:       planned       (see `toybox-0.8.13/www/roadmap.html`)
- bznew:        not mentioned
```

---

## coreutils (toybox)
### Necessary
```
- [:         toybox  (`[` included in `test.c`, aka `TEST_GLUE`)
- arch:      toybox  (`arch` included in `uname.c`)
- base32:    toybox  (`base32` included in `base64.c`)
- base64:    toybox
- basename:  toybox
- cat:       toybox
- chgrp:     toybox
- chmod:     toybox
- chown:     toybox  (`chown` included in `chgrp.c`)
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
* expr:      pending
- false:     toybox
- fold:      toybox
- groups:    toybox  (`groups` included in `id.c`) (same as `id -Gn`)
- head:      toybox
- id:        toybox
- install:   toybox  (`install` included in `cp.c`)
- ln:        toybox
- logname:   toybox  (`logname` included in `id.c`)
- ls:        toybox
- md5sum:    toybox  (`md5sum` included in `md5sum.c`)
- mkdir:     toybox
- mkfifo:    toybox
- mknod:     toybox
- mktemp:    toybox
- mv:        toybox  (`mv` included in `cp.c`)
- nice:      toybox
- nl:        toybox
- nohup:     toybox
- nproc:     toybox  (`nproc` included in `taskset.c`)
- od:        toybox
- paste:     toybox
- printenv:  toybox
- printf:    toybox
- pwd:       toybox
- readlink:  toybox
- realpath:  toybox  (`realpath` included in `readlink.c`)
- rm:        toybox
- rmdir:     toybox
- seq:       toybox  (requires floating point support `TOYBOX_FLOAT`)
- sha1sum:   toybox  (`sha1sum` included in `md5sum.c`)
- sha224sum: toybox  (`sha224sum` included in `md5sum.c`)
- sha256sum: toybox  (`sha256sum` included in `md5sum.c`)
- sha384sum: toybox  (`sha384sum` included in `md5sum.c`)
- sha512sum: toybox  (`sha512sum` included in `md5sum.c`)
- shuf:      toybox
- sleep:     toybox
- sort:      toybox
- split:     toybox
- stat:      toybox
* stty:      pending
- sync:      toybox
- tac:       toybox
- tail:      toybox
- tee:       toybox
- test:      toybox
- timeout:   toybox
- touch:     toybox
* tr:        pending
- true:      toybox
- truncate:  toybox
- tsort:     toybox
- tty:       toybox
- uname:     toybox
- uniq:      toybox
- wc:        toybox
- whoami:    toybox  (`whoami` included in `id.c`)
- yes:       toybox
```

### Unnecessary
```
- b2sum:     planned (see `toybox-0.8.13/www/roadmap.html`)
- basenc:    not     (see `toybox-0.8.13/www/roadmap.html`)
- chcon:     toybox  (android) (`selinux`)
# csplit:    pending
- dir:       not     (see `toybox-0.8.13/www/roadmap.html`)
- dircolors: not     (see `toybox-0.8.13/www/roadmap.html`)
- factor:    toybox
# fmt:       toybox
# hostid:    toybox  (example)
- join:      planned (see `toybox-0.8.13/www/roadmap.html`)
- link:      toybox  (use `ln` instead)
- numfmt:    planned (see `toybox-0.8.13/www/roadmap.html`)
- pathchk:   not     (see `toybox-0.8.13/www/roadmap.html`)
- pinky:     not     (see `toybox-0.8.13/www/roadmap.html`)
- pr:        not     (see `toybox-0.8.13/www/roadmap.html`)
- ptx:       not     (see `toybox-0.8.13/www/roadmap.html`)
- runcon:    toybox  (android) (`selinux`)
- shred:     toybox  (use `rm` instead)
- stdbuf:    not     (see `toybox-0.8.13/www/roadmap.html`)
- sum:       not     (see `toybox-0.8.13/www/roadmap.html`) (deprecated, use `cksum` instead)
- unexpand:  planned (see `toybox-0.8.13/www/roadmap.html`)
- unlink:    toybox  (use `ln` and `rm` instead)
- users:     not     (see `toybox-0.8.13/www/roadmap.html`)
- vdir:      not     (see `toybox-0.8.13/www/roadmap.html`) (use `ls` instead)
- who:       toybox  (`utmp`)
```

---

## diffutils (toybox)
### Necessary
```
- cmp:   toybox
* diff:  pending
```

### Unnecessary
```
- diff3: planned (see `toybox-0.8.13/www/roadmap.html`)
- sdiff: planned (see `toybox-0.8.13/www/roadmap.html`)
```

---

## e2fsprogs
### Necessary
```
! badblocks:    not           (see `toybox-0.8.13/www/roadmap.html`) (`e2fsck -c` requires `badblocks`)
- chattr:       toybox        (`chattr` included in `lsattr.c`)
! e2fsck:       planned       (only for `ext2` and `ext3`) (see `toybox-0.8.13/www/roadmap.html`)
                              (`fsck.ext2`, `fsck.ext3` and `fsck.ext4` are symlinks to `e2fsck`)
- lsattr:       toybox        (`lsattr` included in `lsattr.c`)
! mke2fs:       planned       (only for `ext2` and `ext3`) (see `toybox-0.8.13/www/roadmap.html`)
                              (`mkfs.ext2`, `mkfs.ext3` and `mkfs.ext4` are symlinks to `mke2fs`)
! resize2fs:    planned       (see `toybox-0.8.13/www/roadmap.html`)
! tune2fs:      planned       (see `toybox-0.8.13/www/roadmap.html`) (`e2label` is a symlink to `tune2fs`)
```

### Unnecessary
```
- compile_et:   not           (see `toybox-0.8.13/www/roadmap.html`)
- debugfs:      not           (see `toybox-0.8.13/www/roadmap.html`)
- dumpe2fs:     not           (see `toybox-0.8.13/www/roadmap.html`) (`e2mmpstatus` is a symlink to `tune2fs`)
- e2freefrag:   not           (see `toybox-0.8.13/www/roadmap.html`)
- e2image:      not           (see `toybox-0.8.13/www/roadmap.html`)
- e2scrub:      not           (see `toybox-0.8.13/www/roadmap.html`)
- e2scrub_all:  not           (see `toybox-0.8.13/www/roadmap.html`)
- e2undo:       not           (see `toybox-0.8.13/www/roadmap.html`)
- e4crypt:      not           (see `toybox-0.8.13/www/roadmap.html`)
- e4defrag:     not           (see `toybox-0.8.13/www/roadmap.html`)
- filefrag:     not           (see `toybox-0.8.13/www/roadmap.html`)
- fuse2fs:      not mentioned
- logsave:      not           (see `toybox-0.8.13/www/roadmap.html`)
- mk_cmds:      not           (see `toybox-0.8.13/www/roadmap.html`)
- mklost+found: not           (see `toybox-0.8.13/www/roadmap.html`)
                              (`mke2fs` creates `/lost+found` automatically at format time, and `e2fsck` also creates it if missing)
```

---

## findutils (toybox)
### Necessary
```
- find:     toybox
- xargs:    toybox
```

### Unnecessary
```
- locate:   not (see `toybox-0.8.13/www/roadmap.html`)
- updatedb: not (see `toybox-0.8.13/www/roadmap.html`)
```

---

## grep (toybox)
### Necessary
```
- grep:  toybox
```

### Unnecessary
```
- egrep: toybox (`egrep` included in `grep.c` and automatically uses `grep -E` instead)
- fgrep: toybox (`fgrep` included in `grep.c` and automatically uses `grep -F` instead)
```

---

## gzip (toybox)
### Necessary
```
- gzip:       toybox
- gunzip:     toybox  (`gunzip` included in `gzip.c`)
- zcat:       toybox  (`zcat` included in `gzip.c`)
```

### Unnecessary
```
- gzexe:      not     (see `toybox-0.8.13/www/roadmap.html`)
- uncompress: not     (see `toybox-0.8.13/www/roadmap.html`)
- zcmp:       planned (see `toybox-0.8.13/www/roadmap.html`)
- zdiff:      planned (see `toybox-0.8.13/www/roadmap.html`)
- zegrep:     planned (see `toybox-0.8.13/www/roadmap.html`)
- zfgrep:     planned (see `toybox-0.8.13/www/roadmap.html`)
- zforce:     not     (see `toybox-0.8.13/www/roadmap.html`)
- zgrep:      planned (see `toybox-0.8.13/www/roadmap.html`)
- zless:      planned (see `toybox-0.8.13/www/roadmap.html`)
- zmore:      planned (see `toybox-0.8.13/www/roadmap.html`)
- znew:       not     (see `toybox-0.8.13/www/roadmap.html`)
```

---

## kbd
### Necessary
```
- chvt:            toybox        (`chvt` included in `openvt.c`)
- deallocvt:       toybox        (`deallocvt` included in `openvt.c`)
! loadkeys:        not mentioned
- openvt:          toybox
! setfont:         not mentioned
```

### Unnecessary
```
- clrunimap:       not mentioned
- codepage:        not mentioned
- dumpkeys:        not mentioned
- fgconsole:       not mentioned
- getkeycodes:     not mentioned
- getunimap:       not mentioned
- kbd_mode:        not mentioned
- kbdinfo:         not mentioned
- kbdrate:         not mentioned
- loadunimap:      not mentioned
- mapscrn:         not mentioned
- mk_modmap:       not mentioned
- outpsfheader:    not mentioned
- psfxtable:       not mentioned (`psfaddtable`, `psfgettable` and `psfstriptable` are symlinks to `psfxtable`)
- resizecons:      not mentioned
- screendump:      not mentioned
- setkeycodes:     not mentioned
- setleds:         not mentioned
- setlogcons:      not mentioned
- setmetamode:     not mentioned
- setpalette:      not mentioned
- setvesablank:    not mentioned
- setvtrgb:        not mentioned
- showconsolefont: not mentioned (previously known as `showfont`)
- showkey:         not mentioned
- spawn_console:   not mentioned
- spawn_login:     not mentioned
- unicode_start:   not mentioned
- unicode_stop:    not mentioned
- vlock:           not mentioned (requires pam)
```

---

## kmod (toybox)
### Necessary
```
* depmod:   not     (see `toybox-0.8.13/www/roadmap.html`) (mentioned in `modprobe.c`)
- lsmod:    toybox
- modinfo:  toybox
* modprobe: pending
```

### Unnecessary
```
- insmod:   toybox  (necessary for now because `modprobe` is pending)
- rmmod:    toybox  (necessary for now because `modprobe` is pending)
```

---

## parted (toybox)
### Necessary
```
- partprobe: toybox
```

### Unnecessary
```
- parted:    not mentioned
```

---

## patch (toybox)
### Necessary
```
- patch: toybox (does `--no-backup-if-mismatch` by default)
```

---

## pciutils (toybox)
### Necessary
```
- lspci:         toybox (`lspci` included in `lsusb.c`)
```

### Unnecessary
```
- pcilmr:        not mentioned
- setpci:        not mentioned
- update-pciids: not mentioned
```

---

## procps (toybox)
### Necessary
```
- free:    toybox
- kill:    toybox
- pgrep:   toybox        (`pgrep` included in `ps.c`)
- pidof:   toybox        (provide `pidof` but use `pgrep` instead)
- pkill:   toybox        (`pkill` included in `ps.c`)
- pmap:    toybox
- ps:      toybox
- sysctl:  toybox
- top:     toybox        (`top` included in `ps.c`)
- uptime:  toybox
- vmstat:  toybox
- watch:   toybox
```

### Unnecessary
```
- hugetop: not mentioned
- pwdx:    toybox
- skill:   not mentioned
- slabtop: planned       (see `toybox-0.8.13/www/roadmap.html`)
- snice:   not mentioned
- tload:   not           (see `toybox-0.8.13/www/roadmap.html`)
- w:       toybox        (`utmp`)
```

---

## psmisc (toybox)
### Necessary
```
* fuser:      planned (see `toybox-0.8.13/www/roadmap.html`)
- killall:    toybox
* prtstat:    planned (see `toybox-0.8.13/www/roadmap.html`)
* pstree:     planned (see `toybox-0.8.13/www/roadmap.html`)
```

### Unnecessary
```
- peekfd:     planned (see `toybox-0.8.13/www/roadmap.html`)
- pslog:      not     (see `toybox-0.8.13/www/roadmap.html`)
- pstree.x11: not     (see `toybox-0.8.13/www/roadmap.html`)
```

---

## sed (toybox)
### Necessary
```
- sed: toybox
```

---

## shadow (toybox)
### Necessary
```
* chsh:      pending
- gpasswd:   not           (see `toybox-0.8.13/www/roadmap.html`)
* groupadd:  pending
* groupdel:  pending
* groupmod:  planned       (see `toybox-0.8.13/www/roadmap.html`)
- groups:    toybox        (`groups` included in `id.c`) (same as `id -Gn`) (`id` and `groups` were removed from `shadow` in `4.17.0`)
- login:     toybox
- nologin:   toybox        (see `toybox-0.8.13/www/news.html`) (`toybox-0.8.13/www/roadmap.html` has not been updated yet)
- passwd:    toybox        (do not enable `PASSWD_SAD` as it adds code for no major benefits)
- su:        toybox
* useradd:   pending
* userdel:   pending
* usermod:   planned       (see `toybox-0.8.13/www/roadmap.html`)
```

### Unnecessary
```
- chage:     not           (see `toybox-0.8.13/www/roadmap.html`)
- chfn:      planned       (see `toybox-0.8.13/www/roadmap.html`)
- chgpasswd: not           (see `toybox-0.8.13/www/roadmap.html`)
- chpasswd:  planned       (see `toybox-0.8.13/www/roadmap.html`) (may be needed to set passwords automatically when installing)
- dpasswd:   not mentioned (`dpasswd` was removed from `shadow` in `4.0.4`)
- expiry:    not           (see `toybox-0.8.13/www/roadmap.html`) (`expiry` was removed from `shadow` in `4.20.0`)
- faillog:   not           (see `toybox-0.8.13/www/roadmap.html`)
- getsubids: not mentioned (to be used with `newgidmap` and `newuidmap`, requires `nss`)
- groupmems: not           (see `toybox-0.8.13/www/roadmap.html`) (`groupmems` was removed from `shadow` in `4.20.0`)
- grpck:     not           (see `toybox-0.8.13/www/roadmap.html`)
- grpconv:   not           (see `toybox-0.8.13/www/roadmap.html`) (`lfs` enables `shadow`ed group passwords using `pwconv`)
- grpunconv: not           (see `toybox-0.8.13/www/roadmap.html`)
- lastlog:   planned       (see `toybox-0.8.13/www/roadmap.html`) (`utmp`)
- logoutd:   not           (see `toybox-0.8.13/www/roadmap.html`) (`logoutd` was removed from `shadow` in `4.20.0`)
- mkpasswd:  toybox        (`mkpasswd` was removed from `shadow` in `4.0.10` but is still provided by `whois` project)
- newgidmap: planned       (see `toybox-0.8.13/www/roadmap.html`) (for containers, requires `nss`)
- newgrp:    not           (see `toybox-0.8.13/www/roadmap.html`) (`sg` is a symlink to `newgrp`) (may be needed for `docker`)
- newuidmap: planned       (see `toybox-0.8.13/www/roadmap.html`) (for containers, requires `nss`)
- newusers:  planned       (see `toybox-0.8.13/www/roadmap.html`)
- pwck:      not           (see `toybox-0.8.13/www/roadmap.html`)
- pwconv:    not           (see `toybox-0.8.13/www/roadmap.html`) (`lfs` enables `shadow`ed passwords using `pwconv`)
- pwunconv:  not           (see `toybox-0.8.13/www/roadmap.html`)
- vipw:      not           (see `toybox-0.8.13/www/roadmap.html`) (`vigr` is a symlink to `vipw`)
```

---

## sysvinit (toybox)
### Unnecessary
```
- killall5: toybox (`killall5` included in `kill.c`)
```

---

## usbutils (toybox)
### Necessary
```
- lsusb:       toybox
```

### Unnecessary
```
- lsusb.py:    not mentioned
- usb-devices: not mentioned (use `lsusb -t` instead)
- usbhid-dump: not mentioned
- usbreset:    not mentioned
```

---

## util-linux (toybox for the binaries)
### Necessary
```
* agetty:        not           (see `toybox-0.8.13/www/roadmap.html`) (use `getty` instead) (`utmp`)
- blkdiscard:    toybox
- blkid:         toybox
- blockdev:      toybox
- cal:           toybox
- chrt:          toybox
* chsh:          pending
- dmesg:         toybox
- eject:         toybox
- fallocate:     toybox
* fdisk:         pending
* findmnt:       planned       (see `toybox-0.8.13/www/roadmap.html`)
- flock:         toybox
* fsck:          pending
* fstrim:        planned       (see `toybox-0.8.13/www/roadmap.html`)
- getopt:        toybox
- getty:         toybox
- hwclock:       toybox
- ionice:        toybox
- iorenice:      toybox        (`iorenice` included in `ionice.c`)
- kill:          toybox
- login:         toybox
- losetup:       toybox
* lsblk:         planned       (see `toybox-0.8.13/www/roadmap.html`)
- mcookie:       toybox        (may be needed for `xwayland`)
- mkswap:        toybox
- mount:         toybox
- mountpoint:    toybox
- nologin:       toybox        (see `toybox-0.8.13/www/news.html`) (`toybox-0.8.13/www/roadmap.html` has not been updated yet)
- prlimit:       toybox        (`prlimit` included in `ulimit.c`)
- renice:        toybox
- rfkill:        toybox        (see `toybox-0.8.13/www/news.html`) (`toybox-0.8.13/www/roadmap.html` has not been updated yet)
- setsid:        toybox
* sfdisk:        not           (see `toybox-0.8.13/www/roadmap.html`) (use `getty` instead) (`utmp`)
- su:            toybox
- swapoff:       toybox
- swapon:        toybox
- switch_root:   toybox
- taskset:       toybox
- umount:        toybox
- uuidgen:       toybox
```

### Unnecessary
```
- addpart:       planned       (see `toybox-0.8.13/www/roadmap.html`) (use `partprobe` or `blockdev --rereadpt` instead)
- bits:          not           (see `toybox-0.8.13/www/roadmap.html`)
- blkpr:         not mentioned
- blkzone:       not           (see `toybox-0.8.13/www/roadmap.html`)
- cfdisk:        not           (see `toybox-0.8.13/www/roadmap.html`)
- chcpu:         not           (see `toybox-0.8.13/www/roadmap.html`)
- chfn:          planned       (see `toybox-0.8.13/www/roadmap.html`)
- chmem:         not           (see `toybox-0.8.13/www/roadmap.html`)
- choom:         not           (see `toybox-0.8.13/www/roadmap.html`)
- clock:         not mentioned (use `hwclock` instead)
- col:           not           (see `toybox-0.8.13/www/roadmap.html`)
- colcrt:        not           (see `toybox-0.8.13/www/roadmap.html`)
- colrm:         not           (see `toybox-0.8.13/www/roadmap.html`)
- column:        not           (see `toybox-0.8.13/www/roadmap.html`)
- copyfilerange: not mentioned (see `toybox-0.8.13/lib/portability.c`)
                               (`toybox` checks for `__NR_copy_file_range` which `musl` supports and uses this optimization internally)
- coresched:     not mentioned
- ctrlaltdel:    not           (see `toybox-0.8.13/www/roadmap.html`)
- delpart:       not           (see `toybox-0.8.13/www/roadmap.html`) (use `partprobe` or `blockdev --rereadpt` instead)
- enosys:        not mentioned
- exch:          not mentioned
- fadvise:       not mentioned
- fdformat:      not           (see `toybox-0.8.13/www/roadmap.html`)
- fincore:       not           (see `toybox-0.8.13/www/roadmap.html`)
- findfs:        planned       (see `toybox-0.8.13/www/roadmap.html`) (use `blkid` instead)
- fsck.cramfs:   not           (see `toybox-0.8.13/www/roadmap.html`)
- fsck.minix:    not           (see `toybox-0.8.13/www/roadmap.html`)
- fsfreeze:      toybox
- getino:        not mentioned
- hardlink:      not mentioned
- hexdump:       pending       (use `od` instead)
- ipcmk:         not           (see `toybox-0.8.13/www/roadmap.html`)
- ipcrm:         pending
- ipcs:          pending
- irqtop:        not mentioned
- isosize:       not           (see `toybox-0.8.13/www/roadmap.html`)
- last:          pending       (`utmp`)
- lastb:         not           (see `toybox-0.8.13/www/roadmap.html`) (`utmp`) (`lastb` is a symlink to `last`)
- lastlog2:      not mentioned (`utmp`)
- ldattach:      not           (see `toybox-0.8.13/www/roadmap.html`)
- logger:        toybox
- look:          not           (see `toybox-0.8.13/www/roadmap.html`) (use `grep '^pattern'` instead)
- lsclocks:      not mentioned
- lscpu:         planned       (see `toybox-0.8.13/www/roadmap.html`)
- lsfd:          not mentioned (toybox provides the older `lsof` instead)
- lsipc:         not           (see `toybox-0.8.13/www/roadmap.html`)
- lsirq:         not mentioned
- lslocks:       not           (see `toybox-0.8.13/www/roadmap.html`)
- lslogins:      not           (see `toybox-0.8.13/www/roadmap.html`) (`utmp`)
- lsmem:         not           (see `toybox-0.8.13/www/roadmap.html`)
- lsns:          planned       (see `toybox-0.8.13/www/roadmap.html`)
- mesg:          not           (see `toybox-0.8.13/www/roadmap.html`)
- mkfs.bfs:      not           (see `toybox-0.8.13/www/roadmap.html`)
- mkfs.cramfs:   not           (see `toybox-0.8.13/www/roadmap.html`)
- mkfs.minix:    not           (see `toybox-0.8.13/www/roadmap.html`)
- mkfs:          not           (see `toybox-0.8.13/www/roadmap.html`)
- namei:         not           (see `toybox-0.8.13/www/roadmap.html`)
- newgrp:        not           (see `toybox-0.8.13/www/roadmap.html`) (`sg` is a symlink to `newgrp`)
- nsenter:       toybox
- partx:         not           (see `toybox-0.8.13/www/roadmap.html`) (use `partprobe` or `blockdev --rereadpt` instead)
- pg:            not mentioned
- pipesz:        not mentioned
- pivot_root:    toybox        (use `switch_root` instead)
- readprofile:   not           (see `toybox-0.8.13/www/roadmap.html`)
- rename:        not mentioned (use `mv` instead) (`toybox-0.8.13/www/roadmap.html` has not been updated yet)
- resizepart:    not           (see `toybox-0.8.13/www/roadmap.html`) (use `partprobe` or `blockdev --rereadpt` instead)
- rev:           toybox        (use `switch_root` instead)
- rtcwake:       toybox
- runuser:       not mentioned (use `su` instead)
- script:        not           (see `toybox-0.8.13/www/roadmap.html`)
- scriptlive:    not mentioned
- scriptreplay:  not           (see `toybox-0.8.13/www/roadmap.html`)
- setarch:       planned       (see `toybox-0.8.13/www/roadmap.html`)
                               (`i386`, `linux32`, `linux64`, `uname26` and `x86_64` are all symlinks to `setarch`)
                               (`linux32` is done and `linux64` is planned)
                               (`i386`, `uname26` and `x86_64` are not planned)
- setpriv:       not mentioned
- setterm:       not           (see `toybox-0.8.13/www/roadmap.html`)
- sulogin:       pending
- swaplabel:     not           (see `toybox-0.8.13/www/roadmap.html`)
- tunelp:        not mentioned
- uclampset:     toybox
- ul:            not           (see `toybox-0.8.13/www/roadmap.html`)
- unshare:       toybox        (`unshare` included in `nsenter.c`)
- utmpdump:      not           (see `toybox-0.8.13/www/roadmap.html`) (`utmp`)
- uuidd:         not           (see `toybox-0.8.13/www/roadmap.html`)
- uuidparse:     not           (see `toybox-0.8.13/www/roadmap.html`)
- vipw:          not           (see `toybox-0.8.13/www/roadmap.html`) (`vigr` is a symlink to `vipw`)
- waitpid:       not           (see `toybox-0.8.13/www/roadmap.html`)
- wall:          not           (see `toybox-0.8.13/www/roadmap.html`) (`utmp`)
- wdctl:         not           (see `toybox-0.8.13/www/roadmap.html`)
- whereis:       not           (see `toybox-0.8.13/www/roadmap.html`) (use `command -v` instead)
- wipefs:        not           (see `toybox-0.8.13/www/roadmap.html`) (use `dd` instead)
- write:         not mentioned
- zramctl:       not           (see `toybox-0.8.13/www/roadmap.html`)
```

---

## which (toybox)
### Necessary
```
- which: toybox (use `command -v` instead and keep `which` for some broken build scripts)
```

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
