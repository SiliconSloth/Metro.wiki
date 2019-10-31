Required Libraries:
 - CMake 2.6+
 - libgit2-dev 26+

Install using library instructions:
 - Clone the repository
 - mkdir build && cd build
 - cmake ..
 - make metro
 
Install by source instructions:
 - Clone the repository
 - Set environmental variables LIBGIT_INCLUDE_DIR and LIBGIT_BUILD_DIR
 - mkdir build && cd build
 - cmake ..
 - make metro
 
This creates a file 'metro' in build
 
NOTE - You can use CLion to simplify the CMake commands