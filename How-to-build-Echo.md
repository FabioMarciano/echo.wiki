Currently, you can only to build, install and use **Echo** library on Linux environments.

# Linux

> This wiki will use the *GNU Compiler Collection* (**GCC**) to build the library's binaries and to compile the examples.

In oder to build **Echo**, you must use the `make` command as a follow:

1. Go to the **Echo** library's folder:
``` shell
$ cd echo/
```
2. Type `make` to run the **Makefile**:
``` shell
$ make
```
The command above creates the *bin* folder containing the following files:

  * A static library named **libecho.a**
  * A shared library named **libecho.so.x.y.z** <sup>1</sup>
  * A symbolic link named **libecho.so.x** <sup>1</sup> pointing to **libecho.so.x.y.z** <sup>1</sup>
  * A symbolic link named **libecho.so** pointing to **libecho.so.x** <sup>1</sup>

(1) Consider the following version values:
  * x = major
  * y = minor
  * z = patch

The **major**, **minor** and **patch** values are stored in the **version** file, located at project's root with the following format: **x**.**y**.**z**.

You can learn more about the version model used by **Echo**'s library at [Semantic Versioning](https://semver.org/).
___
# About Echo's binary files

After executing the `make` command to build the library's binary files, you will note there are two files (**libecho.so** and **libecho.a**) and two symbolic links (**libecho.so.x** and **libecho.so.x.y.z**) located inside the new-created *bin* directory.

These are the **Echo**'s library **shared** and **static** files and the symbolic links related with them.

In order to use the library's files, you will need to link them to your C/C++ application by the compile command line or through your IDE.

You may choose between the **static** or **shared** library to compile your program.

Static libraries \(**.a**\) will be included on main program by the linker as if where make part of it. However the shared files \(**.so**\) will not be included on main program and could be used by many sources on the same system.

Both, **static** and **shared** libraries, brings advantages and disadvantages, you are free to choose which you prefer.