Sync is used to synchronize the repository with a remote version:
```bash
metro sync <remote>
```
It takes the changes from the remote and adds them to your own. If there is a conflict, it will ask if you want to [[Absorb]] or leave both versions in different branched.
Then it pushes changes you've made to the remote.
<remote> is the remote to sync with, or default if empty

In Git it's equivalent to:
```bash
git pull
git push
```