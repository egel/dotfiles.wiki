Creating your personal theme for [dotfiles][egel-dotfiles] i pretty simple and you can create next one in minutes! Shall we begin? 

## Creating new theme

1. Install [dotfiles][egel-dotfiles] on you machine (desktop or server) where you want to have custom configuration.

2. Probably as you already know, the structure of dotfiles repository is straight, but we reming it to you briefly.

  **General structure**
  ```
  .
  ├── bin/
  │   ├── extras/
  │   └── dotfiles
  ├── lib/
  │   ├── conky-themes/
  │   └── dircolors-solarized/
  ├── LICENSE
  ├── README.md
  └── settings
      ├── common
      │   ├── .aliases
      │   ├── .editorconfig
      │   ├── .gitconfig
      │   ├── .gitconfig.local
      │   ├── .mutt
      │   │   └── themes
      │   ├── .muttrc
      │   ├── .tmux.conf
      │   ├── .vim
      │   │   ├── bundle   # this folder is created by NeoBundle manager; it's excluded from repo
      │   │   ├── colors
      │   │   ├── ftplugin
      │   │   ├── plugin
      │   │   ├── sessions
      │   │   └── spell
      │   ├── .vimrc
      │   └── .zshrc
      └── themes
          ├── desktop
          │   ├── .muttrc.local
          │   ├── .tmux.conf.local
          │   ├── .TmuxlineSnapshot
          │   ├── .vimrc.local
          │   └── .zshrc.local
          └── server
              ├── .muttrc.local
              ├── .tmux.conf.local
              ├── .TmuxlineSnapshot
              ├── .vimrc.local
              └── .zshrc.local
  ```

  - `bin/` - there are stored all programs and subprograms for dotfiles. One of them is `dotfiles` configurator itself (these one, which you will run from console)
  - `lib/` - It's a external library (mostly for submodules). It's a place where you should store all general stuff, which you will use for your further dotfiles configuration. 
  - `settings/` - It most interesting directory where are stored all configuration files separated for categories:
    - `common/` - this directory contains all general configuration for all themes. This files are directly simlinked to your `$HOME` (`~/`) directory.
    - `themes` - this directory contains all your themes (default `desktop` and `server`). Ever theme contains some files with basic naming convention (ex: `.vimrc.local` extends `.vimrc` from `settings/common` folder). So when you want to override some general settings you will put it into the `<name>.local` file. Pretty simple, isn't it? :smiley:

3. Create new directory into `settings/themes` folder or copy existed and save it with another name.

4. Into created folder make your config files and put override settings into them. Remember, every theme contains some files with basic naming convention (ex: `.vimrc.local` extends `.vimrc` from `settings/common` folder). So when you want to override some general settings you will put it into the `<name>.local` file and save into new theme folder. Pretty simple, isn't it? :smiley:

5. Into ~/.dotfiles.config set `DOTFILES_THEME` as your new theme folder.

6. Run
  ```
  dotfiles -c # clean current symlinks
  dotfiles -r # restructure new symlinks with new theme
  ```

Enjoy new theme!

[egel-dotfiles]: https://github.com/egel/dotfiles
