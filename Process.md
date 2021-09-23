```sh
# Remove all other branches to speed up process
git checkout -b asys
git branch | grep -v "asys" | xargs git branch -D

# Remove everything except std
rm -rf _build CONTRIBUTING.md dune* extra haxe* libs lib.sexp Make* opam plugins README.md src src* tests tmp.tmp
git add .
git commit -m "Remove other files"

# First filter-branch: ignore everything outside std
git filter-branch -f --tag-name-filter cat --prune-empty --subdirectory-filter std HEAD

# Clean up
git reset --hard
git for-each-ref --format="%(refname)" refs/original/ | xargs -n 1 git update-ref -d
git reflog expire --expire=now --all
git gc --aggressive --prune=now

# Move everything back to std/
git filter-branch -f --prune-empty --tree-filter '
mkdir -p .sub;
mv * .sub;
mv .sub std        
' -- --all

# Remove parts of std we don't want to keep
rm -rf std
# TODO
git checkout std/...

# Second filter-branch
git filter-branch -f --tag-name-filter cat --prune-empty --subdirectory-filter std HEAD

# Clean up
git reset --hard
git for-each-ref --format="%(refname)" refs/original/ | xargs -n 1 git update-ref -d
git reflog expire --expire=now --all
git gc --aggressive --prune=now

# Move everything back to std/
git filter-branch -f --prune-empty --tree-filter '
mkdir -p .sub;
mv * .sub;
mv .sub std        
' -- --all
```