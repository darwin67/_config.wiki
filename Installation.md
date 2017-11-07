# Dependencies
### Ruby
```
sudo apt-get install -y git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev \
libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev
```

### Python
```
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils
```

### JavaScript
```
npm install -g tern js-beautify eslint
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
- [the sliver searcher (ag)](https://github.com/ggreer/the_silver_searcher)
- [the platinum searcher (pt)](https://github.com/monochromegane/the_platinum_searcher) -> installed with zplug
- [ack](http://beyondgrep.com/)

### External syntax checkers
- [clang](http://apt.llvm.org/) - C, C++ with clang-format, cscope
- [Rubocop](https://github.com/bbatsov/rubocop) - Ruby
- [ESLint](https://github.com/eslint/eslint) - Javascript
- [JSONLint](https://www.npmjs.com/package/jsonlint) - JSON
- [dockerfile-lint](https://github.com/projectatomic/dockerfile_lint) - Docker
- [sqlint](https://github.com/purcell/sqlint) - SQL
- [markdownlint](https://github.com/mivok/markdownlint) - Markdown
- [shellcheck](https://github.com/koalaman/shellcheck) - Shell script
