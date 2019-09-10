Here's some examples to show you how to get started with Metro quickly:
```bash
> metro create                    # Creates a repository
# Create a file README.md
> metro commit "Added Readme"     # Saves work
> metro line lemons               # Creates a new line, lemons, to work in
# Create a file lemon.txt
> metro switch master             # Switches back to master, saving work
                                  # on lemons in WIP commit
# Create a file LICENCE.md
> metro commit "Added Licence"
> metro switch lemons             # Recovers lemon.txt into working folder
> metro commit "Made lemon"
> metro switch master
> metro absorb lemons             # Absorbs lines to make one line
Line absorbed into master
> metro sync lemons@user.git      # Syncs with remote
```