```
git clone --bare git@github.com:afq984/dotfiles ~/.dotfiles/repo
alias config='git --git-dir=$HOME/.dotfiles/repo --work-tree=$HOME'
config config core.excludesfile '~/.dotfiles/gitignore'
config restore --staged .
config restore .dotfiles/gitignore
config status
```