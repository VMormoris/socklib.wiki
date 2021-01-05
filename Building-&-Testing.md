# Building & Testing
socklib comes with [premake](https://github.com/premake/premake-core) and uses it to generate a project. Please [read this](https://github.com/premake/premake-core/wiki/Using-Premake) if you need more information about how to use premake.

## Windows
The only officially supported compiler for socklib on Windows is MVSC.

* To generate a project open the command line on the apropriate directory and type:<br>
```3rdParty\premake\Windows\premake5.exe vs20**``` _where ** the version of Visual Studio you have._

* After premake is done there should be an .sln file on your directory that you can use to build and test socklib using Visual Studio.

## Linux
The officially supported compilers for socklib on Linux are GCC and Clang.
In order to use socklib you will also need to have make.

* To generate a MakeFile(s) open the terminal on the apropriate directory and type:<br>
```3rdParty/premake/Linux/premake5 gmake```

* After you created the MakeFile(s) you type:<br>
```make``` in order to build the library along with the tests

* You can run the tests anytime by typing:<br>
```./bin/Debug-linux/tests```