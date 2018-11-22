Currently, you can only to build, install and use **Echo** library on Linux environments.

# Linux

There are many forms of how to use the **Echo** library. In this document we will only cover the following forms:

1. Including the library's source code on your project
2. Linking the compiled static library to your program
___
## Including the library's source code on your project

To use the **Echo**'s functions this way, it's not necessary to execute the build process.

You only need to copy (or reference) the library's header and source code file to your project and integrate then to your building process.

### Example:

Copy the header file (**echo.h**) from the **Echo**'s *include* folder and the source code file (**echo.c**) from the **Echo**'s *src* folder to your project's folder in order to use then on your code.

Then, include it in your program source code:

`./main.c`

``` c
// Include the library log header file
#include "echo.h"

int main(int argc, char *argv[]) {

    // Init the log library (must be called inside a function)
    ECHO(init);

    // Using the "debug"
    ECHO(debug, "%s, line %i", __FUNCTION__, __LINE__);

    // Quit the log library
    ECHO(quit);

    // End of the program
    exit(0);
}
```
Considering that either **echo.h** and **echo.c** are in the same folder level of your **main.c** file, use the following command to compile your project:

``` shell
$ gcc -I./ -o main main.c echo.c
```
Note we include the **echo.c** at the end of command-line.

The command above should produces an executable named **main**.

Sets the execution permission on it using the following command:
``` shell
$ chmod +x ./main
```
Execute the program:

``` shell
$ ./main
```
The output should be similar to the below:
``` shell
DEBUG: main, line 10
```
___
## Linking the compiled static library to your program

To use the **Echo**'s functions this way, it's necessary to execute the build process.

After the end of the build process, you'll be able to link the static library on your projects only including it on the compile command-line as a follow:

``` shell
$ gcc -I./ -o main main.c libecho.a
```
You also may use the `-L` and `-l` special flags to instruct to the compiler where to find the library:

``` shell
$ gcc -I./ -o main main.c -L./ -lecho
```
\* Considering that either **echo.h** header file and **libecho.a** compiled file are located in the same folder as **main.c** file.

\*\* Note that with the `-l` flag we only use the name of the library (*echo*) excluding the *lib* prefix and the *.a* sufix.

The command above should produces an executable named **main**.

Sets the execution permission on it using the following command:
``` shell
$ chmod +x ./main
```
Execute the program:

``` shell
$ ./main
```
The output should be similar to the below:
``` shell
DEBUG: main, line 10
```