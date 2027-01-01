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
- "! $binary:":             "$binary" provided by another "## $package" (the original package in most cases) and not by "toybox"
- "* $binary:":             "$binary" is necessary regarding of implementation status by "toybox"
- "? $binary:":             "$binary" still being evaluated if necessary or not
```
- Packages were checked against `toybox` version `0.8.13` for implementations of their respective binaries

---

## acl
### Unnecessary
```
- chacl:   not
- getfacl: not
- setfacl: not
```

---

## attr
### Unnecessary
```
- attr:     not
- getfattr: pending
- setfattr: toybox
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
* bzip2:        planned       (see `status.html` as `roadmap.html` has not been updated yet)
- bunzip2:      toybox        (included in `bzcat.c`)
- bzcat:        toybox
```

### Unnecessary
```
- bzcmp:        planned
- bzdiff:       planned
- bzegrep:      planned
- bzexe:        not mentioned
- bzfgrep:      planned
- bzgrep:       planned
- bzip2recover: not           (fetch corrupt archive again instead of `bzip2recover`ing it)
- bzless:       planned
- bzmore:       planned
- bznew:        not mentioned
```

---

## coreutils (toybox)
### Necessary
```
- [:         toybox  (included in `test.c`, aka `TEST_GLUE`)
- arch:      toybox  (included in `uname.c`)
- base32:    toybox  (included in `base64.c`)
- base64:    toybox
- basename:  toybox
- cat:       toybox
- chgrp:     toybox
- chmod:     toybox
- chown:     toybox  (included in `chgrp.c`)
- chroot:    toybox
- cksum:     toybox
- comm:      toybox
- cp:        toybox
* csplit:    pending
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
- fmt:       toybox
- fold:      toybox
- groups:    toybox  (included in `id.c`) (same as `id -Gn`)
- head:      toybox
? hostid:    toybox  (example implementation as `status.html` says it has not been started yet)
- id:        toybox
- install:   toybox  (included in `cp.c`)
- ln:        toybox
- logname:   toybox  (included in `id.c`)
- ls:        toybox
- md5sum:    toybox  (included in `md5sum.c`)
- mkdir:     toybox
- mkfifo:    toybox
- mknod:     toybox
- mktemp:    toybox
- mv:        toybox  (included in `cp.c`)
- nice:      toybox
- nl:        toybox
- nohup:     toybox
- nproc:     toybox  (included in `taskset.c`)
- od:        toybox
- paste:     toybox
- printenv:  toybox
- printf:    toybox
- pwd:       toybox
- readlink:  toybox
- realpath:  toybox  (included in `readlink.c`)
- rm:        toybox
- rmdir:     toybox
- seq:       toybox  (requires floating point support `TOYBOX_FLOAT`)
- sha1sum:   toybox  (included in `md5sum.c`)
- sha224sum: toybox  (included in `md5sum.c`)
- sha256sum: toybox  (included in `md5sum.c`)
- sha384sum: toybox  (included in `md5sum.c`)
- sha512sum: toybox  (included in `md5sum.c`)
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
- whoami:    toybox  (included in `id.c`)
- yes:       toybox
```

### Unnecessary
```
- b2sum:     planned
- basenc:    not
- chcon:     toybox  (`selinux`)
- dir:       not
- dircolors: not
- factor:    toybox
- join:      planned
- link:      toybox  (use `ln` instead)
- numfmt:    planned
- pathchk:   not
- pinky:     planned (see `status.html` as `roadmap.html` has not been updated yet)
- pr:        not
- ptx:       not
- runcon:    toybox  (android) (`selinux`)
- shred:     toybox  (use `rm` instead)
- stdbuf:    not
- sum:       not     (deprecated, use `cksum` instead)
- unexpand:  planned
- unlink:    toybox  (use `ln` and `rm` instead)
- users:     planned (see `status.html` as `roadmap.html` has not been updated yet)
- vdir:      not     (use `ls` instead)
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
- diff3: planned
- sdiff: planned
```

---

## e2fsprogs
### Necessary
```
! badblocks:    not           (`e2fsck -c` requires `badblocks`)
- chattr:       toybox        (included in `lsattr.c`)
! e2fsck:       planned       (only for `ext2` and `ext3`) (see `toybox-0.8.13/www/roadmap.html`)
                              (`fsck.ext2`, `fsck.ext3` and `fsck.ext4` are symlinks to `e2fsck`)
- lsattr:       toybox
! mke2fs:       planned       (only for `ext2` and `ext3`) (see `toybox-0.8.13/www/roadmap.html`)
                              (`mkfs.ext2`, `mkfs.ext3` and `mkfs.ext4` are symlinks to `mke2fs`)
! resize2fs:    planned
! tune2fs:      planned       (`e2label` is a symlink to `tune2fs`)
```

### Unnecessary
```
- compile_et:   not
- debugfs:      not
- dumpe2fs:     not           (`e2mmpstatus` is a symlink to `tune2fs`)
- e2freefrag:   not
- e2image:      not
- e2scrub:      not
- e2scrub_all:  not
- e2undo:       not
- e4crypt:      not
- e4defrag:     not
- filefrag:     not
- fuse2fs:      not mentioned
- logsave:      not
- mk_cmds:      not
- mklost+found: not           (`mke2fs` creates `/lost+found` automatically at format time, and `e2fsck` also creates it if missing)
```

---

## file (toybox)
### Necessary
```
- file: toybox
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
- locate:   not
- updatedb: not
```

---

## git
- see if we can use `got` instead
### Necessary
```
! git:                pending (`gitclone`, `gitinit`, `gitremote`, `gitfetch` and `gitcheckout` included in `git.c` and require `wget`)
```

### Unnecessary
```
- git-cvsserver:      not mentioned
- git-receive-pack:   not mentioned
- git-shell:          not mentioned
- git-upload-archive: not mentioned
- git-upload-pack:    not mentioned
- gitk:               not mentioned
- scalar:             not mentioned
```

---

## grep (toybox)
### Necessary
```
- grep:  toybox
```

### Unnecessary
```
- egrep: toybox (included in `grep.c` and automatically uses `grep -E` instead)
- fgrep: toybox (included in `grep.c` and automatically uses `grep -F` instead)
```

---

## gzip (toybox)
### Necessary
```
- gzip:       toybox
- gunzip:     toybox  (included in `gzip.c`)
- zcat:       toybox  (included in `gzip.c`)
```

### Unnecessary
```
- gzexe:      not
- uncompress: not
- zcmp:       planned
- zdiff:      planned
- zegrep:     planned
- zfgrep:     planned
- zforce:     not
- zgrep:      planned
- zless:      planned
- zmore:      planned
- znew:       not
```

---

## iproute2 (toybox)
### Unnecessary
```
- arpd:      not mentioned
- bridge:    not mentioned (use `brctl` instead)
- ctstat:    not mentioned (symlink to `lnstat`)
- dcb:       not mentioned (requires `libmnl`)
- devlink:   not mentioned (requires `libmnl`)
- dpll:      not mentioned (requires `libmnl`, added in `6.19.0`)
- genl:      not mentioned
- ifcfg:     not mentioned (removed in `5.16.0`)
- ifstat:    not mentioned
- ip:        pending       (use `ifconfig` instead)
- ipaddr:    pending       (included in `ip.c`)
- iplink:    pending       (included in `ip.c`)
- iproute:   pending       (included in `ip.c`)
- iprule:    pending       (included in `ip.c`)
- iptunnel:  pending       (included in `ip.c`)
- lnstat:    not mentioned
- netshaper: not mentioned (requires `libmnl`)
- nstat:     not mentioned
- rdma:      not mentioned (requires `libmnl`)
- routef:    not mentioned (removed in `5.16.0`)
- routel:    not mentioned (rewritten in `python`)
- rtacct:    not mentioned
- rtmon:     not mentioned
- rtpr:      not mentioned (removed in `5.16.0`)
- rtstat:    not mentioned (symlink to `lnstat`)
- ss:        not mentioned (use `netstat` instead)
- tc:        not mentioned
- tipc:      not mentioned (requires `libmnl`)
- vdpa:      not mentioned (requires `libmnl`)
```

---

## iputils (toybox)
### Necessary
```
- ping:        toybox (`ping4` and `ping6` are legacy symlinks to `ping`)
- ping6:       toybox (included in `ping.c`)
```

### Unnecessary
```
- arping:      pending
- clockdiff:   not mentioned
- ifenslave:   not mentioned
- ipg:         not mentioned
- ninfod:      not mentioned
- rarpd:       not mentioned
- rdisc:       not mentioned
- tftpd:       pending
- tracepath:   planned (see `status.html`) (`tracepath6` is a legacy symlink to `tracepath`)
- traceroute:  pending
- traceroute6: pending (included in `traceroute.c`)
```

---

## kbd
### Necessary
```
- chvt:            toybox        (included in `openvt.c`)
- deallocvt:       toybox        (included in `openvt.c`)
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
- vlock:           not mentioned (requires `pam`)
```

---

## kmod (toybox)
### Necessary
```
* depmod:   planned (mentioned in `modprobe.c`) (see `status.html` as `roadmap.html` has not been updated yet)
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

## libarchive (toybox)
### Necessary
```
- bsdcpio:  toybox        (use `cpio` instead)
- bsdtar:   toybox        (use `tar` instead)
! bsdunzip: planned       (use `cmake -E tar xf archive.zip` instead)
                          (see `status.html` as `tests/unzip.test` are for hosts with `libziparchive` like Android)
```

### Unnecessary
```
- bsdcat:   not mentioned (use `zcat` or `bzcat` instead)
```

---

## libressl
### Necessary
```
! openssl:   not
```

### Unnecessary
```
- nc:        (included in `netcat.c`) (prefer `libressl nc` aka `openbsd nc` instead)
- netcat:    toybox
- ocspcheck: not mentioned
```

---

## ncurses (netbsd-curses)
- glaucus uses `netbsd-curses`
### Necessary
```
! clear:            toybox (use `netbsd`'s `tput clear` instead)
! reset:            toybox (symlink to `tset`)
! tic:              not mentioned
! tput:             planned (see `status.html`)
! tset:             not mentioned
```

### Unnecessary
```
- captoinfo:        not mentioned (symlink to `tic`)
! infocmp:          not mentioned
- infotocap:        not mentioned (symlink to `tic`)
- ncursesw6-config: not mentioned
! tabs:             planned (see `status.html`)
- tack:             not mentioned
- toe:              not mentioned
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
- lspci:         toybox (included in `lsusb.c`)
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
- pgrep:   toybox        (included in `ps.c`)
- pidof:   toybox        (provide `pidof` but use `pgrep` instead)
- pkill:   toybox        (included in `ps.c`)
- pmap:    toybox
- ps:      toybox
- pwdx:    toybox
- sysctl:  toybox
- top:     toybox        (included in `ps.c`)
- uptime:  toybox
- vmstat:  toybox
- watch:   toybox
```

### Unnecessary
```
- hugetop: not mentioned
- skill:   not mentioned
- slabtop: planned
- snice:   not mentioned
- tload:   not
- w:       toybox        (`utmp`)
```

---

## psmisc (toybox)
### Necessary
```
* fuser:      planned
- killall:    toybox
* prtstat:    planned
* pstree:     planned
```

### Unnecessary
```
- peekfd:     planned
- pslog:      not
- pstree.x11: not
```

---

## sdhcp (toybox)
### Necessary
```
* dhcp:       pending
* dhcp6:      pending
* udhcpc:     planned (see `status.html`)
```

### Unnecessary
```
- dhcpd:      pending
- dumpleases: pending
- udhcpd:     planned (see `status.html`)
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
* addgroup:  pending (included in `groupadd.c`)
* adduser:   pending (included in `useradd.c`)
* chsh:      pending
* delgroup:  pending (included in `groupdel.c`)
* deluser:   pending (included in `userdel.c`)
- gpasswd:   not
* groupadd:  pending
* groupdel:  pending
* groupmod:  planned
- groups:    toybox        (included in `id.c`) (same as `id -Gn`) (`id` and `groups` were removed from `shadow` in `4.17.0`)
- login:     toybox        (`utmp`)
- mkpasswd:  toybox        (`mkpasswd` was removed from `shadow` in `4.0.10` but is still provided by `whois` project)
                           (`openssl passwd` from `libressl` does not support `sha256` or `sha512`)
- nologin:   toybox        (see `news.html` as `roadmap.html` has not been updated yet)
- passwd:    toybox        (do not enable `PASSWD_SAD` as it adds code for no major benefits)
- su:        toybox
* useradd:   pending
* userdel:   pending
* usermod:   planned
```

### Unnecessary
```
- chage:     not
- chfn:      planned
- chgpasswd: not
- chpasswd:  planned       (may be needed to set passwords automatically when installing)
                           (see `roadmap.html` as `status.html` has not been updated yet)
- dpasswd:   not mentioned (`dpasswd` was removed from `shadow` in `4.0.4`)
- expiry:    not           (`expiry` was removed from `shadow` in `4.20.0`)
- faillog:   not
- getsubids: not mentioned (to be used with `newgidmap` and `newuidmap`, requires `nss`)
- groupmems: not           (`groupmems` was removed from `shadow` in `4.20.0`)
- grpck:     not
- grpconv:   not           (`lfs` enables `shadow`ed group passwords using `pwconv`)
- grpunconv: not
- lastlog:   planned       (`utmp`) (see `roadmap.html` as `status.html` has not been updated yet)
- logoutd:   not           (`logoutd` was removed from `shadow` in `4.20.0`)
- newgidmap: planned       (containers) (requires `nss`)
- newgrp:    planned       (`sg` is a symlink to `newgrp`) (may be needed for `docker`)
                           (see `status.html` as `roadmap.html` has not been updated yet)
- newuidmap: planned       (containers) (requires `nss`)
- newusers:  planned
- pwck:      not
- pwconv:    not           (`lfs` enables `shadow`ed passwords using `pwconv`)
- pwunconv:  not
- vipw:      not           (`vigr` is a symlink to `vipw`)
```

---

## shell builtins (toybox)
- Providing these as standalone binaries is mandated by POSIX (with the exception of `help` and `time`?)
- Without these `exec $tool` (e.g. `$tool` is `true`) fails as shell builtins can not be `exec`ed into
- The following is a list of the builtins implemented by toybox
```
- [ (same as `test`)
- echo
- false
- help
- kill
- printf
- pwd
- test
- time
- true
- ulimit
```

---

## sysvinit (toybox)
### Unnecessary
```
- killall5: toybox (included in `kill.c`)
```

---

## toybox
- additional utilities provided by toybox
### Useful to have
```
- acpi
- crc32:         (included in `cksum.c`)
? crond:         pending
? crontab:       pending
- dnsdomainname: (included in `hostname.c`)
- fsync:         (complements `sync`)
- getconf:       (complements `musl`)
- host
- hostname
- iconv:         (complements `musl`)
- ifconfig
- iotop:         (included in `ps.c`) (may also add `btop`)
? klogd:         pending
- lsof:          pending
- netstat
- pwgen:         (`openssl rand` could work with `-base64` and `-hex`)
? sntp
- strace:        pending
? syslogd:       pending
- time:          (not provided by `yash`)
- ts
? watchdog
- xxd:           (complements `neatvi` and `od`)
```

### Unnecessary
```
- arp:         pending
- ascii
- bootchartd:  pending
- brctl:       pending
- count:       (use `wc` instead)
- devmem:      (not for desktop use)
- dos2unix:    (`windows`)
- freeramdisk: (for the older `initrd`, modern `initramfs` use `tmpfs`)
- ftpget
- ftpput:      (included in `ftpget.c`)
- getfattr:    pending (`attr`)
- gpiodetect:  (included in `gpiod.c`) (not for desktop use)
- gpiofind:    (included in `gpiod.c`) (not for desktop use)
- gpioget:     (included in `gpiod.c`) (not for desktop use)
- gpioinfo:    (included in `gpiod.c`) (not for desktop use)
- gpioset:     (included in `gpiod.c`) (not for desktop use)
! halt:        (included in `reboot.c`) (use `finit`'s `halt` symlink to `initctl` instead)
- hd:          (use `od` instead)
! help:        (reserve `help` for the shell builtin instead) (use `toybox --help $command` or `toybox $command --help` instead)
- hexedit:     (use `od` instead)
- httpd
- i2cdetect:   (included in `i2ctools.c`) (not for desktop use)
- i2cdump:     (included in `i2ctools.c`) (not for desktop use)
- i2cget:      (included in `i2ctools.c`) (not for desktop use)
- i2cset:      (included in `i2ctools.c`) (not for desktop use)
- i2ctransfer: (included in `i2ctools.c`) (not for desktop use)
- inotifyd
- makedevs:    (use `mknod` instead)
- mdev:        pending (use `finit`'s `keventd` instead)
- memeater:    (debugging)
- microcom:    (not for desktop use)
- mix:         (`oss`)
- nbd-client:  (included in `nbd_client.c`)
- nbd-server:  (included in `nbd_server.c`)
- nbd_client
- nbd_server
- oneit:       (use the custom `init` script in our `initramfs` to `switch_root` instead then use `finit`)
- poweroff:    (included in `reboot.c`) (use `finit`'s `poweroff` symlink to `initctl` instead)
- readahead
! readelf:     (necessary for now until `filc` is capable of building `llvm binary utilities`) (use `llvm-readelf` instead)
! reboot:      (use `finit`'s `reboot` symlink to `initctl` instead)
- route:       pending (use `netstat -r` instead)
- setfattr:    (`attr`)
- sha3sum
! strings:     (necessary for now until `filc` is capable of building `llvm binary utilities`) (use `llvm-strings` instead)
- tcpsvd:      pending
- telnet:      pending
- telnetd:     pending
- tftp:        pending
- tunctl:      (containers)
- udpsvd:      pending (included in `tcpsvd.c`)
- unicode:     (included in `ascii.c`)
- unix2dos:    (included in `dos2unix.c`) (`windows`)
- usleep:      (use `sleep` instead as it supports fractions and is POSIX)
- uudecode
- uuencode
- vconfig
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
- `toybox` provides the binaries while `util-linux` provides the libraries `libblkid` and `libuuid`
### Necessary
```
* agetty:        not           (use `getty` instead) (`utmp`)
- blkdiscard:    toybox        (necessary because `fstrim` is planned)
- blkid:         toybox
- blockdev:      toybox
- cal:           toybox
- chrt:          toybox
* chsh:          pending
- dmesg:         toybox
- eject:         toybox
- fallocate:     toybox
* fdisk:         pending       (use `gptfdisk` instead?)
- flock:         toybox
* fsck:          pending
- fsfreeze:      toybox
* fstrim:        planned       (`util-linux` version requires `libmount`)
- fstype:        toybox        (included in `blkid.c`)
- getopt:        toybox
* getty:         pending
? hwclock:       toybox        (use `finit`'s `rtc` plugin instead?)
- ionice:        toybox
- iorenice:      toybox        (included in `ionice.c`)
- kill:          toybox
- logger:        toybox
- login:         toybox        (`utmp`)
- losetup:       toybox
* lsblk:         planned       (use `blkid` and `cat /proc/partitions` instead)
                               (see `roadmap.html` as `status.html` has not been updated yet)
- mcookie:       toybox        (may be needed for `xwayland`)
- mkswap:        toybox
- mount:         toybox
- mountpoint:    toybox
- nologin:       toybox        (see `news.html` as `roadmap.html` has not been updated yet)
- pivot_root:    toybox        (provide `pivot_root` but use `switch_root` instead)
- prlimit:       toybox        (included in `ulimit.c`)
- renice:        toybox
- rev:           toybox
- rfkill:        toybox        (see `news.html` as `roadmap.html` has not been updated yet)
- rtcwake:       toybox
- setsid:        toybox
- su:            toybox
- swapoff:       toybox
- swapon:        toybox
- switch_root:   toybox
- taskset:       toybox
- uclampset:     toybox
- umount:        toybox
- uuidgen:       toybox
```

### Unnecessary
```
- addpart:       planned       (use `partprobe` or `blockdev --rereadpt` instead)
                               (see `roadmap.html` as `status.html` has not been updated yet)
- bits:          not
- blkpr:         not mentioned
- blkzone:       not
- cfdisk:        not
- chcpu:         not
- chfn:          planned
- chmem:         not
- choom:         not
- clock:         not mentioned (use `hwclock` instead)
- col:           not
- colcrt:        not
- colrm:         not
- column:        not
- copyfilerange: not mentioned (see `toybox-0.8.13/lib/portability.c`)
                               (`toybox` checks for `__NR_copy_file_range` which `musl` supports and uses this optimization internally)
- coresched:     not mentioned
- ctrlaltdel:    not
- delpart:       not           (use `partprobe` or `blockdev --rereadpt` instead)
- enosys:        not mentioned
- exch:          not mentioned
- fadvise:       not mentioned
- fdformat:      not
- fincore:       not
- findfs:        planned       (use `blkid` instead) (see `roadmap.html` as `status.html` has not been updated yet)
- findmnt:       planned       (use `cat /proc/mounts`, `df`, `mount` or `mountpoint` instead)
                               (see `roadmap.html` as `status.html` has not been updated yet)
- fsck.cramfs:   not
- fsck.minix:    not
- getino:        not mentioned
- hardlink:      not mentioned
- hexdump:       pending       (use `od` instead)
- ipcmk:         not
- ipcrm:         pending
- ipcs:          pending
- irqtop:        not mentioned
- isosize:       not
- last:          pending       (`utmp`)
- lastb:         not           (`utmp`) (`lastb` is a symlink to `last`)
- lastlog2:      not mentioned (`utmp`)
- ldattach:      not
- line:          not mentioned (use `sed 1q` or `head -n 1` instead)
- look:          not           (use `grep '^pattern'` instead)
- lsclocks:      not mentioned
- lscpu:         planned (use `cat /proc/cpuinfo` instead)
- lsfd:          not mentioned (use `lsof` instead)
- lsipc:         not
- lsirq:         not mentioned
- lslocks:       not
- lslogins:      not           (`utmp`)
- lsmem:         not
- lsns:          planned (see `roadmap.html` as `status.html` has not been updated yet)
- mesg:          planned (see `status.html` as `roadmap.html` has not been updated yet)
- mkfs.bfs:      not
- mkfs.cramfs:   not
- mkfs.minix:    not
- mkfs:          not
- more:          pending (use `less` instead)
- namei:         not
- newgrp:        not           (`sg` is a symlink to `newgrp`)
- nsenter:       toybox
- partx:         not           (use `partprobe` or `blockdev --rereadpt` instead)
- pg:            not mentioned
- pipesz:        not mentioned
- pylibmount:    not mentioned
- raw:           not
- readprofile:   not
- rename:        not mentioned (use `mv` instead as `roadmap.html` has not been updated yet)
- resizepart:    not           (use `partprobe` or `blockdev --rereadpt` instead)
- runuser:       not mentioned (use `su` instead)
- script:        not
- scriptlive:    not mentioned
- scriptreplay:  not
- setarch:       planned       (`i386`, `linux32`, `linux64`, `uname26` and `x86_64` are all symlinks to `setarch`)
                               (`linux32` is done and `linux64` is planned)
                               (`i386`, `uname26` and `x86_64` are not planned)
- setpriv:       not mentioned
- setterm:       not
- sfdisk:        planned       (may be needed when installing) (see `status.html` as `roadmap.html` has not been updated yet)
- sulogin:       pending
- swaplabel:     not
- tunelp:        not mentioned
- ul:            not
- unshare:       toybox        (included in `nsenter.c`)
- utmpdump:      not           (`utmp`)
- uuidd:         not
- uuidparse:     not
- vipw:          not           (`vigr` is a symlink to `vipw`)
- waitpid:       not
- wall:          not           (`utmp`)
- wdctl:         not
- whereis:       not           (use `command -v` instead)
- wipefs:        not           (use `dd` instead)
- write:         not mentioned
- zramctl:       not
```

---

## which (toybox)
### Necessary
```
- which: toybox (use `command -v` instead and keep `which` for some broken build scripts)
```

---

## xz
### Necessary
```
! unxz:     planned       (symlink to `xz`) (see `roadmap.html` as `status.html` has not been updated yet)
! xz:       not mentioned
! xzcat:    pending       (symlink to `xz`)
```
### Unnecessary
```
- lzcat:    planned       (symlink to `xz`)
- lzcmp:    planned       (symlink to `xzdiff`) (see `roadmap.html` as `status.html` has not been updated yet)
- lzdiff:   planned       (symlink to `xzdiff`) (see `roadmap.html` as `status.html` has not been updated yet)
- lzegrep:  planned       (symlink to `xzgrep`) (see `roadmap.html` as `status.html` has not been updated yet)
- lzfgrep:  planned       (symlink to `xzgrep`) (see `roadmap.html` as `status.html` has not been updated yet)
- lzgrep:   planned       (symlink to `xzgrep`) (see `roadmap.html` as `status.html` has not been updated yet)
- lzless:   planned       (symlink to `xzless`) (see `roadmap.html` as `status.html` has not been updated yet)
- lzma:     not mentioned (symlink to `xz`)
- lzmadec:  planned       (see `roadmap.html` as `status.html` has not been updated yet)
- lzmainfo: planned       (see `roadmap.html` as `status.html` has not been updated yet)
- lzmore:   planned       (symlink to `xzmore`) (see `roadmap.html` as `status.html` has not been updated yet)
- unlzma:   planned       (symlink to `xz`) (see `roadmap.html` as `status.html` has not been updated yet)
- xzcmp:    planned       (symlink to `xzdiff`) (see `roadmap.html` as `status.html` has not been updated yet)
- xzdec:    planned       (see `roadmap.html` as `status.html` has not been updated yet)
- xzdiff:   planned       (see `roadmap.html` as `status.html` has not been updated yet)
- xzegrep:  planned       (symlink to `xzgrep`) (see `roadmap.html` as `status.html` has not been updated yet)
- xzfgrep:  planned       (symlink to `xzgrep`) (see `roadmap.html` as `status.html` has not been updated yet)
- xzgrep:   planned       (see `roadmap.html` as `status.html` has not been updated yet)
- xzless:   planned       (see `roadmap.html` as `status.html` has not been updated yet)
- xzmore:   planned       (see `roadmap.html` as `status.html` has not been updated yet)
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
- https://pubs.opengroup.org/onlinepubs/9799919799/utilities/od.html
- https://wiki.archlinux.org/title/core_utilities
- https://wiki.gentoo.org/wiki/Project:Base/Alternatives
