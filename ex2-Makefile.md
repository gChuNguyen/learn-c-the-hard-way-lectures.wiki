# ex2. Makefile

> CFLAG is set options. Option for makefile 

all: ex1 This is a target will create to ex1 file

clean: This is a target. Will process the remove file with force
 rm -f ex1
ex: 
when call make  (run the first target it is all:) or make all it will create to ex1 filename object
when call make clear it will rm -f (force) ex1


> override 

$ CFLAG="-Wall" make ex1

> all: clean ex1 (Target can call each other) all target depends on clean and ex1
* NOTE: ex1 target implied dependences par in ancient lore. MAke already knows how to build C files

call make: implied that it will run into the first target all: 

1. It will clean the file
2. Build the ex1 object file

> man cc to find out more information on what the flags -Wall and -g do
