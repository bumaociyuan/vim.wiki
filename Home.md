## Fold
[SO](http://stackoverflow.com/a/2362933/2480488)

```
    Vim folding commands
---------------------------------
zf#j creates a fold from the cursor down # lines.
zf/ string creates a fold from the cursor to string .
zj moves the cursor to the next fold.
zk moves the cursor to the previous fold.
za toggle a fold at the cursor.
zo opens a fold at the cursor.
zO opens all folds at the cursor.
zc closes a fold under cursor. 
zm increases the foldlevel by one.
zM closes all open folds.
zr decreases the foldlevel by one.
zR decreases the foldlevel to zero -- all folds will be open.
zd deletes the fold at the cursor.
zE deletes all folds.
[z move to start of open fold.
]z move to end of open fold.
```

## Key in vimrc
```
<CR> " Return key or <Return> or <Enter>
<Space> 
<Del> " Delete key
<S-?> " Shift ? key, like <S-h> (or just H) is Capital H, <S-CR> is Shift Return
<C-?> " Control ? key, line <C-h> is Control h
<BS> " Backspace
<ESC> " Esc
<Tab>

<Up>		cursor-up			*cursor-up* *cursor_up*
<Down>		cursor-down			*cursor-down* *cursor_down*
<Left>		cursor-left			*cursor-left* *cursor_left*
<Right>		cursor-right			*cursor-right* *cursor_right*
<S-Up>		shift-cursor-up
<S-Down>	shift-cursor-down
<S-Left>	shift-cursor-left
<S-Right>	shift-cursor-right
<C-Left>	control-cursor-left
<C-Right>	control-cursor-right

```

## Search and Replace
```
:%s/word-to-search/word-to-replace 
```
## Surround Words
```
one, two, three
one, two, three
one, two, three
...
```

* Select all lines with <S-V> and type in `:ys3W"⏎` or `:ys$"⏎`

## Range
* `help range`
* [http://vim.wikia.com/wiki/Ranges](http://vim.wikia.com/wiki/Ranges)

## Copy Content Using in Command Mode
1. Set `set clipboard=unnamed` in .vimrc

## Show Current Map List
```
:map
:imap
:vmap
```
