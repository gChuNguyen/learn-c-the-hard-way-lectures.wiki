### Tactics
1. You can't debug code by just looking at it.
2. Repeat the debug with an automated test.
3. Run the program under a debugger and valgrind and lint.
4. Find the backtrace and print out all the variables on the path
5. Once you fix it, add check() to prevent it.

### Overwrite function

Step1 gdb ex20

step2 run (lists of numbers)

step3 put break point at the destroy function
break destroy 

step4 use print the varaibles to show the data