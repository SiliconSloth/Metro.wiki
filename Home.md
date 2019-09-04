![Metro-Logo](https://user-images.githubusercontent.com/28807595/64275051-9f5a6680-cf3c-11e9-89bd-2486f417c740.png)
## What is Metro?
Metro is a simple and flexible version control and file syncing system. Conceptually very similar to Git, it is designed to make it easy for teams of programmers of any size to keep track of how their code has changed over time and collaborate on different parts of the code in parallel. Having learned from Git's shortcomings, Metro has two central design philosophies that differentiate it from Git:
1. The repository is a tool to work on and transfer code between computers, not just an archive for finished code:
   Metro stores the very latest version of your code in the repo, allowing you to easily transfer it between machines
   without making a half-finished commit every time you have to leave in a hurry.
2. When things conflict, create new branches to resolve the issue rather than showing arcane error messages:
   Git is only meant for archiving finished code, so of course we wouldn't several ugly conflicting branches cluttering up 
   our beautiful archive; instead Git expects the issue to be fixed _before_ changing the repo, which often results in 
   users scouring Stack Overflow to find a complicated solution that involves internal parts of Git they've never heard 
   of. Metro, on the other hand, doesn't have this issue; the repository is a tool for working on the code, so why not fix 
   issues there too? When conflicts occur Metro will offer to make separate branches for each version, making it simple 
   and intuitive to fix the problem yourself. Unlike Git Metro doesn't expect you to keep every singe checkpoint and 
   branch in the repo forever, so you can do such things without forever leaving ugly mess in your repo. But don't worry, 
   Metro will still have support for "archived" checkpoints, designed to be more tidy and permanent, allowing to still 
   keep your archived code neat and tidy.

## Switching from Git?
See [this page](https://github.com/SiliconSloth/Metro/wiki/Metro-vs-Git) explaining the differences between Metro and Git in more depth.