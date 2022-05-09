# Git

## Global `.gitignore`

Sometimes individual developers have different environments which create different "helper" files and directories.
You can use a global `.gitignore` to catch those files without extending the project `.gitignore`.

`git config --global core.excludesFile '~/.gitignore'`

## Using [git-crypt](https://www.agwa.name/projects/git-crypt/)

Git crypt can be used to encrypt files in a git repo

