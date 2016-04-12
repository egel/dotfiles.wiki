### Table of contents

1.  [Why I have wrong characters in my terminal (vim/tmux)](#why-i-have-wrong-characters-in-my-terminal-vimtmux)
2.  [Different PATH for Vim and MacVim](#different-path-for-vim-and-macvim)

* * *

### Why I have wrong characters in my terminal (vim/tmux)
Available solutions:
-   Set terminal/guake font that has **powerline fonts** support, like a `Hack` font 
    (it should be installed during installation process of this dotfiles).
    
    <a href="http://imgur.com/jmWHIwQ"><img src="http://i.imgur.com/jmWHIwQ.png" title="Set terminal font" width="350" /></a>

-   Reload current configuration `source ~/.zshrc`. 

### Different PATH for Vim and MacVim
Working solution for Mac OSX is to simple: `ln -s ~/.zshrc ~/.zprofile` 



