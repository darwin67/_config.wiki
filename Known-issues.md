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

## [Origami][2]
Origami is used as the syntax folding for emacs. There is one problem when installing that states,
```
origami-<version> is not found on melpha.
```
A way to get around this problem is to use the plain `package.el` to install the plugin instead of just letting `el-get` to install it.


[1]: https://www.gnu.org/software/texinfo/
[2]: https://github.com/gregsexton/origami.el

