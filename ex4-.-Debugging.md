### Using diff

diff ex3.c ex3_you.c

### Don't set value to an inital value

* Should be set initial value for a variable


## Ex4

### Using GDB

* sudo apt install gdb

* gdb ./ex3

* run
* Get a stack trace 
> bt (back trace)
* Putting break point
> break main (break main function)
> list 

CFLAGS="-Wall - g" make ex4

-g gives you debugging symbols.

Now you can run the object file with 
gdb ./ex4
break main
run

bt (back trace) 

step

step

next

cont

* gdb --btch --ex run --ex bt --ex q --args ./ex3

## Valgrind is a really great tool (Linux)

* sudo apt install valgrind


## splint is debugging


