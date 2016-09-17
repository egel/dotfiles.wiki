### Table of contents

1.  Terminal
    -   [Why I have wrong characters in my terminal (vim/tmux)](#why-i-have-wrong-characters-in-my-terminal-vimtmux)
    -   [Fix default terminal key mapping](#fix-default-terminal-key-mapping)
    -   [Terminal color pallete (gruvbox)](#terminal-color-pallete-gruvbox)

2.  Vim
    -   [Different PATH for Vim and MacVim](#different-path-for-vim-and-macvim)
3.  Tmux
    -   [Resizing pane is not working for tmux on mac](#resizing-pane-is-not-working-for-tmux-on-mac)
    -   [Tmux has weird dots inside terminal window (force rezise)]()
    

* * *

### Why I have wrong characters in my terminal (vim/tmux)
Available solutions:
-   Set terminal/guake font that has **powerline fonts** support, like a `Hack` font 
    (it should be installed during installation process of this dotfiles).
    
    <a href="http://i.imgur.com/7lSVvIw.png"><img src="http://i.imgur.com/7lSVvIw.png" title="Set terminal font for Mac OSX" width="300" /></a>
    <a href="http://i.imgur.com/jmWHIwQ"><img src="http://i.imgur.com/jmWHIwQ.png" title="Set terminal font for Linux" width="300" /></a>

This issue is not caused by this setup. Here is reference <http://stackoverflow.com/a/24542893/1977012>

-   Reload current configuration `source ~/.zshrc`. 

### Fix default terminal key mapping
-   Enable "Use Option as Meta Key"
-   Fix default behaviour of default Mac terminal key mapping `Ctrl` + `<arrow keys>`:
    -    `Ctrl` + `←` map to: `\033[1;5D`
    -    `Ctrl` + `↑` map to: `\033[1;5A`
    -    `Ctrl` + `→` map to: `\033[1;5C`
    -    `Ctrl` + `↓` map to: `\033[1;5B` 

<a href="http://i.imgur.com/5vCrhnF"><img src="http://i.imgur.com/5vCrhnF.png" title="Terminal key mapping" width="300" /></a>

### Terminal color pallete (gruvbox)
For Mac OSX there is a nice repository <https://github.com/flipxfx/gruvbox-terminal>

<a href="http://i.imgur.com/uI6GukA"><img src="http://i.imgur.com/uI6GukA.png" title="Default Mac OSX terminal pallete" width="300" /></a>

For Linux distros I made simple mirror of grovbox colors. Use some color picker (ex: [gcolor2](http://gcolor2.sourceforge.net/)) to get same results.

<a href="http://i.imgur.com/HGJqkJW"><img src="http://i.imgur.com/HGJqkJW.png" title="Default Mint terminal pallete" width="300" /></a>

***

### Different PATH for Vim and MacVim
Solution: <https://github.com/egel/dotfiles/wiki/4.-Mac-configuration#different-path-for-vim-and-macvim>

***

### Resizing pane is not working for tmux on mac
Solution: <http://superuser.com/questions/660013/resizing-pane-is-not-working-for-tmux-on-mac>

### Tmux has weird dots inside terminal window (force rezise)
If something like this (image below) happen to you probably need to force resize window.

<a href="http://i.imgur.com/XsbT1DJ.png"><img src="http://i.imgur.com/XsbT1DJ.png" title="Tmux has weird dots inside terminal window" width="400" /></a>

Solution: `tmux attach -d`

More: <http://unix.stackexchange.com/questions/218815/tmux-force-resize-window>