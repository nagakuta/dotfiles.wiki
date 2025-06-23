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

# How to add files
To Add files, follow these steps.

1. Add files.
```console
$ chezmoi add <file_path>
```

2. Commit changes.
```console
$ chezmoi git -- commit -m "MESSAGE"
```

3. Push changes to remote repository.
```console
$ chezmoi git push
```

# How to maintain
To maintain dotfiles, follow these steps.

1. Open a subshell in the source directory.
```console
$ chezmoi cd
```

2. Edit files.

3. Commit changes.
```console
$ git commit -m "MESSAGE"
```

4. Push changes to remote repository.
```console
$ git push
```
