Currently you can only to build, install and use **Echo** library on Linux environments.

## Linux

To build **Echo**, you must type the `make` command at the project's folder as a follow:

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
  * A shared library named **libecho.so.1.0.0** <sup>1</sup>
  * A symbolic link named **libecho.so.1** <sup>1</sup> pointing to **libecho.so.1.0.0** <sup>1</sup>
  * A symbolic link named **libecho.so** pointing to **libecho.so.1** <sup>1</sup>

(1) Consider the following version values:
  * major = 1
  * minor = 0
  * patch = 0

The __major__, __minor__ and __patch__ values are stored in the **version** file, located at project's root with the following format: **major**.**minor**.**patch**.

Learn more about the **Echo**'s version model at [Semantic Versioning](https://semver.org/).