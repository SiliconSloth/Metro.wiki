## What is Metro?
Metro is a Git wrapper to vastly simplify its use. It intends to steer away from details and confusing tags to make repository management something the user controls, reducing the number of commands to remember to a few intuitive ones, and treating the repository as something continually worked on.

## What's wrong with Git?
Here is common scene when trying to commit a file:
```bash
> git add -A

> git commit -m "Changed file"
[master 6c3a3de] Changed file
 1 file changed, 1 insertion(+), 1 deletion(-)

> git push
To github.com:Black-Photon/Git-Testing.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'git@github.com:Black-Photon/Git-Testing.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

> git pull
<Goes to vim to edit commit message>
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
From github.com:Black-Photon/Git-Testing
   4436cfd..f88f912  master     -> origin/master
Merge made by the 'recursive' strategy.
 Readme.md | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

> git push
Enumerating objects: 9, done.
Counting objects: 100% (8/8), done.
Delta compression using up to 4 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 588 bytes | 588.00 KiB/s, done.
Total 5 (delta 0), reused 1 (delta 0)
To github.com:Black-Photon/Git-Testing.git
   f88f912..4129e5e  master -> master
```
Having to do so much is difficult to learn and not at all intuitive. Why do you need to add files? What does -m do? What order do I pull and push? It also takes up time working out all the commands each time. Now what if that was:
```bash
> metro checkpoint "Changed file"
Checkpoint Created Successfully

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