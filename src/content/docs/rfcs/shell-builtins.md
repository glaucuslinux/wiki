---
title: shell builtins
description: An opinionated Linux® distribution based on musl libc and toybox
---

## Shell Builtins
- `.` (POSIX) (bash, dash, oksh, yash)
- `:` (POSIX) (bash, dash, oksh, yash)
- `alias`/`unalias` (bash, dash, oksh, yash)
- `bg` (bash, dash, oksh, yash)
- `break` (POSIX) (bash, dash, oksh, yash)
- `cd` (bash, dash, oksh, yash)
- `command` (bash, dash, oksh, yash)
- `continue` (POSIX) (bash, dash, oksh, yash)
- `echo` (bash, dash, oksh) (yash: substitutive built-in for `/usr/bin/echo`) (toybox)
- `eval` (POSIX) (bash, dash, oksh, yash)
- `exec` (POSIX) (bash, dash, oksh, yash)
- `exit` (POSIX) (bash, dash, oksh, yash)
- `export` (POSIX) (bash, dash, oksh, yash)
- `false` (bash, dash, oksh, yash) (toybox)
- `fc` (bash, dash, oksh, yash)
- `fg` (bash, dash, oksh, yash)
- `getopts` (bash, dash, oksh, yash)
- `hash` (bash, dash, yash) (oksh: alias for `alias -t`)
- `history` (bash, oksh, yash) (oksh: alias for `fc -l`)
- `jobs` (bash, dash, oksh, yash)
- `kill` (bash, dash, oksh, yash) (toybox)
- `local` (bash, dash, yash) (oksh: alias for `typeset`)
- `printf` (bash, dash, oksh, yash) (toybox)
- `pwd` (bash, dash, oksh) (yash: substitutive built-in for `/usr/bin/pwd`) (toybox)
- `read` (bash, dash, oksh, yash)
- `readonly` (POSIX) (bash, dash, oksh, yash)
- `return` (POSIX) (bash, dash, oksh, yash)
- `set` (POSIX) (bash, dash, oksh, yash)
- `shift` (POSIX) (bash, dash, oksh, yash)
- `suspend` (bash, oksh, yash)
- `test`/`[` (bash, dash, oksh) (yash: substitutive built-in for `/usr/bin/test` and `/usr/bin/[` respectively) (toybox)
- `times` (POSIX) (bash, dash, oksh, yash) (toybox `time`)
- `trap` (POSIX) (bash, dash, oksh, yash)
- `true` (bash, dash, oksh, yash) (toybox)
- `type` (bash, dash, oksh, yash)
- `typeset` (bash, oksh, yash)
- `ulimit` (bash, dash, oksh, yash) (toybox)
- `umask` (bash, dash, oksh, yash)
- `unset` (POSIX) (bash, dash, oksh, yash)
- `wait` (bash, dash, oksh, yash)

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
- `help` (bash, yash) (toybox)
- `let` (bash, oksh)
- `popd` (bash, yash)
- `pushd` (bash, yash)
