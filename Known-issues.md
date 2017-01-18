## [Texinfo][1]
Some plugins will not build if `texinfo` is not installed. So make sure to install it in the computer before starting Emacs on a new computer.
#### Ubuntu
```
sudo apt-get install texinfo
```
#### Mac
```
brew install texinfo
```

## bzr
A version control system sponsored by Canonical.
```
sudo apt install bzr
```

## [Origami][2]
Origami is used as the syntax folding for emacs. There is one problem when installing that states,
```
origami-<version> is not found on melpha.
```
A way to get around this problem is to use the plain `package.el` to install the plugin instead of just letting `el-get` to install it.

## NeoVim
When running `nvim` doesn't seem to download the plugins, make sure there is a `~/.config/nvim` directory and `.vimrc` is linked to it.

## Tmux
If tmux exists right after it starts, check the `.zshrc` file for the plugins. So far, I've confirmed that the `aws` plugin is the cause of failure if you don't have `awscli` install through `apt-get` or `homebrew`.

## Outdated version?
When started from a fresh install. Packages that are available from repos might not be the most recent version (including `el-get`). When something is not loading properly and adding
```el
(require 'package-name)
```
makes it work, that might be a version problem.

Comment out the part of config where is causing the load to fail and do an `el-get-update-all` to update all the packages to the most recent version. Then uncomment the configs and try starting Emacs again.

[1]: https://www.gnu.org/software/texinfo/
[2]: https://github.com/gregsexton/origami.el

