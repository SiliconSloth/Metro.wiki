## What is Metro?
Metro is a Git wrapper to vastly simplify its use. It intends to steer away from details and confusing tags to make repository management something the user controls, reducing the number of commands to remember to a few intuitive ones, and treating the repository as something continually worked on.

## What's wrong with Git?
Here is common scene when trying to commit a file:
```bash
> git add -A
> git commit -m "Changed file"
> git push
Updates were rejected because the remote contains work that you do not have locally
> git pull
Merge into master
> git push
```
Having to do so much is difficult to learn and not at all intuitive. Why do you need to add files? What does -m do? What order do I pull and push? It also takes up time working out all the commands each time. Now what if that was:
```bash
> metro checkpoint "Changed file"
> metro sync
Conflict Found:
[0] Absorb local master line into remote master line
[1] Move local changes to new line master-local
> 0
Successfully Absorbed Changes
```

## Features
We've tried to reduce the number of inconveniences you encounter with git as much as possible while still keeping the functionality you need:
* As a Git wrapper, Metro is fully compatible with all Git tools
* No staging area or adding files - all files are automatically added to checkpoints
* Push and pull combined into one command to sync the current line with the remote
* Simple method to delete or return to past checkpoints
* Patching last checkpoint with current work to fix mistakes or reduce small checkpoints
* Ignores files recently added to .ignore's rather than deleting them from other machines that then sync
* Locking lines to avoid new users checkpointing all their code to the production line