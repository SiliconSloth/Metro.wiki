## Creating a Checkpoint
To create a checkpoint you can use:
```bash
metro checkpoint "Message"
```
Which is equivalent to:
```bash
git add -A
git commit -m "Message"
```

## Patching a Checkpoint
You can patch a checkpoint by using patch:
```bash
metro patch <message>
```
With <message> replacing the checkpoint message if added

This is the same as `amend` in Git:
```bash
git commit --amend [--no-edit]
```

## Deleting a Checkpoint
You can also delete a checkpoint by using delete:
```bash
metro delete checkpoint <num>
```
Using <num> to specify how far back to go (Or leave blank for last)

Which is the alternative to `reset` in Git:
```bash
git reset --soft HEAD~1
```

Keep in mind your changes for all those checkpoints will still be stored in the WIP checkpoint.

However you can delete that too using:
```bash
metro delete checkpoint WIP
```
This will return the repository to the last commit