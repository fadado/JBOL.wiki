This wiki is the main **JBOL** documentation source (after the _code_ itself, of course).

## ≈ JBOL ≈

**JBOL** is a collection of modules for the **JQ** language.

`jq` is a lightweight and flexible command-line JSON processor, and to use
`jq` you must program in the **JQ** language, a pure and lazy functional language with an evaluation
model based in (choose one option) 1) the _backtrack monad with state_ or, 2) the _goal-directed style_
of the **SNOBOL** and **Icon** languages.

The name **JBOL** has been chosen to honor the inspirational **SNOBOL** influence.

### Installation

All modules provided are in the repository `fadado.github.io` directory. Copy this
directory to your top-level **jq** modules path with a command equivalent to

```sh
$ cp -r fadado.github.io TOP-PATH
```

Of course, replace _TOP-PATH_ with a real path in your system.

You must use this path when running your scripts with `jq`, 
adding the appropriated `-L` option to the command line:

```sh
$ jq -LTOP-PATH -f script.jq
```

### Usage

In your **jq** scripts include or import modules with directives like

```jq
import "fadado.github.io/regexp" as re;
import "fadado.github.io/string" as str;
```

and then use the modules services in your code:

```jq
def remove_digits($s):
    $s | str::translate("01234567890"; "")
;
def normalize_space($s):
    $s | [re::split] | str::join(" ")
;
```

<!--
vim:syntax=markdown:et:ts=4:sw=4:ai:fileencoding=utf8
-->
