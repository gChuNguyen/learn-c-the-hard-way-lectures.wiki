### How to build a file with many sub-files

cc -Wall -g -DNDEBUG -c - o ex22.o ex22.c 

NEED ld(s); Linker file

1. First one you need to do is you make a .o file, like this
* cc -Wall -g -DNDEBUG -c - o ex22.o ex22.c 

2. Combine together 
* cc -Wall -g -DNDEBUG ex22_main.c ex22.o -o ex22_main 