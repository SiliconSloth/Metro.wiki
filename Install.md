#### Required Libraries:
 - CMake 2.6+
 - libgit2-dev 26+ (either downloaded with package manager or built from source)

#### Install using libgit2 from package manager:
 - Clone the Metro repository and open a terminal inside the repo directory
 - `mkdir build && cd build`
 - `cmake ..`
 - `make metro`
 
#### Install after building libgit2 from source:
 - Clone the Metro repository
 - Set the environment variables `LIBGIT_INCLUDE_DIR` and `LIBGIT_BUILD_DIR` to point to your libgit2 include and build directories
 - `mkdir build && cd build` (from the Metro directory)
 - `cmake ..`
 - `make metro`
 
This creates a file called 'metro' in `build`, run with `./metro`.
 
**Note:** You can use CLion to avoid running the CMake commands manually.