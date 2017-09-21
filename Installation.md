# Dependencies
### Ruby
```
sudo apt-get install -y git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev 
libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev
```

### Python
```
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils
```


## Setup Powerline fonts for both vim and tmux
```
git clone git@github.com:powerline/fonts.git
fonts/install.sh
```

Set font on iTerm or Terminal
```
Meslo LG S for Powerline
```

Additional resources
```
# indicator-multiload
sudo add-apt-repository ppa:indicator-multiload/stable-daily

# copyq https://github.com/hluk/CopyQ
sudo add-apt-repository ppa:hluk/copyq
```

# Searchers and Syntax checking
### Searchers
- [highway](https://github.com/tkengo/highway)
- [the sliver searcher (ag)](https://github.com/ggreer/the_silver_searcher)
- [the platinum searcher (pt)](https://github.com/monochromegane/the_platinum_searcher)
- [ack](http://beyondgrep.com/)

### External syntax checkers
- [GCC](https://github.com/scrooloose/syntastic/wiki/C--%3A---gcc) - C, C++
- [CppCheck](http://cppcheck.sourceforge.net/) - C++
- [Rubocop](https://github.com/bbatsov/rubocop) - Ruby
- [JSHint](https://github.com/eslint/eslint) - Javascript
- [ESLint](https://github.com/eslint/eslint) - Javascript
- [JSONLint](https://www.npmjs.com/package/jsonlint) - JSON
- [Recess](http://twitter.github.io/recess/) - CSS, LESS
- [scss-lint](https://github.com/brigade/scss-lint) - SCSS, SASS
- [slim-lint](https://github.com/sds/slim-lint) - Slim
- [dockerfile-lint](https://github.com/projectatomic/dockerfile_lint) - Docker
- [sqlint](https://github.com/purcell/sqlint) - SQL
- [golint](https://github.com/golang/lint) - Golng (installed with vim-go)
- [govet](https://golang.org/cmd/vet/) - Golng (installed with vim-go)
- [errcheck](https://github.com/kisielk/errcheck) - Golang (installed with vim-go)
- [markdownlint](https://github.com/mivok/markdownlint) - Markdown
- [shellcheck](https://github.com/koalaman/shellcheck) - Shell script
