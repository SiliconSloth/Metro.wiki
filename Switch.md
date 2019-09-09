Switch switches between existing lines and can be done as such:
```bash
metro switch <line-name>
```
When a switch occurs, all progress will be saved and restored when you switch back.

This is similar to Gits checkout:
```bash
git checkout <line-name>
```
However including save functionality, it looks more like:
```bash
git stash
git checkout <line-name>
# Do Stuff
git checkout <initial-line>
git stash apply
```

### Note for Git Users and Troubleshooting:
Data is internally saved via a commit on a branch called `branch-name#wip`