Clone or fork SuperKit. I'm still making lots of changes to it, so it's important to keep yourself up to date.

If you fork it, you'll already have a remote called `upstream` that points to the SuperKit repository. If you prefer to clone it, you should create an `upstream` remote yourself to merge new changes easily:

```bash
git remote add upstream git@github.com:Aluxian/electron-superkit.git
git merge upstream/master --no-commit --no-ff
```

More info from GitHub: [Syncing a fork](https://help.github.com/articles/syncing-a-fork/).