# Why `eh` rocks: a small editor with a focused purpose

`eh` is a small vi-like editor for people who want to edit text, not configure an editor.

It keeps the useful parts of `vi`:

modal editing, keyboard commands, motions, search, marks, yank, delete, paste, undo, and shell filters

It does not try to be Vim, an `IDE`, or a complete `vi`/ex replacement. No plugins. No runtime directory. No configuration required.

## `START` `HERE`

```sh
eh file.txt
```

```text
i       insert text
ESC     return to command mode
h j k l move
w / b   move by word
dd      delete a line
yy      copy a line
p       paste
/word   search
u       undo
W       write the file
Q       quit
```

Commands can be combined with counts and motions. For example:

```text
5j      move down five lines
2dw     delete two words
3yy     copy three lines
```

## `WHY` `USE` `EH`?

* small enough to read
* fast and keyboard-driven
* UTF-8 aware
* useful over `SSH` and inside `tmux`
* works with the Unix toolbox

Use `nvi` when full `vi`/ex compatibility matters. Use `eh` when a focused, understandable editor is enough.

## `MORE`

- `eh`: https://github.com/r1w1s1/eh
- upstream: https://codeberg.org/SirWumpus/eh
- why `vi`: https://why-vi.rocks/
