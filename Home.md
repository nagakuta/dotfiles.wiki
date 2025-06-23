Welcome to the dotfiles wiki!

# How to set up
To setup environments, follow these steps.

0. Install `chezmoi` .
```console
$ brew install chezmoi
```

1. Pull files from remote.
```console
$ chezmoi init https://github.com/nagakuta/dotfiles.git
```

2. Apply dotfiles and run setup scripts.
```console
$ chezmoi apply --init
```
