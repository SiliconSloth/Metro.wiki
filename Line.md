Line creates a new line at the current commit, and can be done as such:
```bash
metro line <line-name>
```

This is similar to Git branches:
```bash
git checkout -b <branch-name>
```

## Deleting a Line
You can also delete a line by using delete:
```bash
metro delete line <num>
```

Which and has the alternative in Git:
```bash
git branch -d branch_name
```

Be aware this means ALL data will be deleted from that branch - be very careful using it