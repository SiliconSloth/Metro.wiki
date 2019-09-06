## Creating a Commit
To create a commit you can use:
```bash
metro commit "Message"
```
Which is equivalent to:
```bash
git add -A
git commit -m "Message"
```

## Patching a Commit
You can patch a commit by using patch:
```bash
metro patch <message>
```
With <message> replacing the commit message if added

This is the same as `amend` in Git:
```bash
git commit --amend [--no-edit]
```

## Deleting a Commit
You can also delete a commit by using delete:
```bash
metro delete commit <num>
```
Using <num> to specify how far back to go (Or leave blank for last)

Which is the alternative to `reset` in Git:
```bash
git reset --soft HEAD~1
```

Keep in mind your changes for all those commits will still be stored in the WIP commit.

However you can delete that too using:
```bash
metro delete checkpoint WIP
```
This will return the repository to the last commit