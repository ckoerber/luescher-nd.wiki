# Compiling the docs

```bash
make docs
```

# Deploying the docs to GitHub pages
```bash
git checkout gh-pages
cp -r docs/_build/html/* .
git commit -am "Deploying latest commit: <commit-name>"
git push
```