### Table of contents

1.  Terminal
    -   [Why I have wrong characters in my terminal (vim/tmux)](#why-i-have-wrong-characters-in-my-terminal-vimtmux)
2.  Vim
    -   [Different PATH for Vim and MacVim](#different-path-for-vim-and-macvim)
3.  Tmux
    -   [Resizing pane is not working for tmux on mac](#resizing-pane-is-not-working-for-tmux-on-mac)
    

* * *

### Why I have wrong characters in my terminal (vim/tmux)
Available solutions:
-   Set terminal/guake font that has **powerline fonts** support, like a `Hack` font 
    (it should be installed during installation process of this dotfiles).
    
    <a href="http://i.imgur.com/7lSVvIw.png"><img src="http://i.imgur.com/7lSVvIw.png" title="Set terminal font for Mac OSX" width="300" /></a>
    <a href="http://i.imgur.com/jmWHIwQ"><img src="http://i.imgur.com/jmWHIwQ.png" title="Set terminal font for Linux" width="300" /></a>

This issue is not caused by this setup. Here is reference <http://stackoverflow.com/a/24542893/1977012>

-   Reload current configuration `source ~/.zshrc`. 

### Different PATH for Vim and MacVim
https://github.com/egel/dotfiles/wiki/4.-Mac-configuration#different-path-for-vim-and-macvim)


### Resizing pane is not working for tmux on mac
http://superuser.com/questions/660013/resizing-pane-is-not-working-for-tmux-on-mac