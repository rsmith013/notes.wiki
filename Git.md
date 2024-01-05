# Global `.gitignore`

Sometimes individual developers have different environments which create different "helper" files and directories.
You can use a global `.gitignore` to catch those files without extending the project `.gitignore`.

`git config --global core.excludesFile '~/.gitignore'`

# Using [git-crypt](https://www.agwa.name/projects/git-crypt/)

Git crypt can be used to encrypt files in a git repo

1. Install git-crypt `brew install git-crypt`
2. Setup git-crypt for repo
   ```bash
      cd repo
      git-crypt init
   ```
3. Create `.gitattributes` file
   ```
      secretfile filter=git-crypt diff=git-crypt
      *.key filter=git-crypt diff=git-crypt
      secretdir/** filter=git-crypt diff=git-crypt
   ```
4. Export key base64 format for CI
   - `git-crypt export-key - | base64 | pbcopy`
5. Unlock with`git-crypt unlock`
   - `echo "{key}" | base64 -d | git-crypt unlock`

# Searching for deleted code
Sometimes something has gone missing but you don't know when it was removed. You can search using this handy command:

```git log -S'missingtext' /path/to/file```
