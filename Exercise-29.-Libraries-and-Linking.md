### What is library?
`https://medium.com/@eightlimbed/static-vs-shared-libraries-a0c622e7c1d5`

***.a***: Short for archive
***.so***: Shared object

There are two general types of libraries: Static and shared

* Static libraries (Output form C complication the object files) get linked in to an application during the time of compilation so the executable file contains the * application and the data from the library.
* Shared libraries (dynamic lib), on the other hand, are linked in when application is running.

### Static Libraries: How do they work?

Static libraries can be built by using the GNU programs **_gcc_** and **_ar_**

* Step1: `gcc -c *.c` will create object files for all c files in the current directory. They will have the same basename by default, with the .o extension.
`cc -c libex29.c -o libex29.o`
* Step2: Now that yo have object files you can create a library with the following command: `ar -rcs libsample.a *.o`
`r` automatically replaces any object files with the same name
`c` creates a new archive, and s indexes the archive. libsample.a is the new of the library, and `*.o` tells `ar ` to include all files that end in `.o` in the current directory.
* Step3: To complie a program and statically link it in with a library.

`gcc my_programe.c -L. -lsample -o myprograme`
* * -L says “look in directory for library files”
* * .(the dot after ‘L’) represents the current working directory
* * -l says “link with this library file”
* * sample is the name of our library. Note that we omitted the “lib” prefix and “.a” extension. The linker attaches these parts back to the name of the library to create a name of a file to look for.
### Creating a Shared Library

`gcc -shared -fPIC -c *.c -o libsample.so`

`-c` creates the object files with .o extension

`-fPIC` makes the object files position independent. Shared libraries can be loaded i memory at any address, so the object code must not rely on one particular location.  Position Independent Code can be mapped to different memory addresses without needing to be changed.
`-shared` creates a shared library so more than one application can use it.