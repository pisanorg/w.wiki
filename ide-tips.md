# IDE Tips and Hints

Each IDE is a bit different. Find one you like and learn its features. If you don’t configure your IDE properly, you will be fighting an uphill battle each time you write code.

## Tips & Hints for Windows

The IDEs on windows rely on the compiler. Some have the compiler as part of the IDE installation, others have it as an optional item and still others expect you to download it yourself. You can check the version of your g++ compiler by using g++ --version from the command line. MSYS2 from http://www.msys2.org/ provides a unix-like system under Windows. Make sure you are always compiling with at least -std=c++14

## Tips & Hints for CLion
Installation, see https://www.jetbrains.com/help/clion/install-and-set-up-product.html For Windows you need Cygwin x64 with installed packages: GCC/G++, make, gdb 7.8+ . For Mac, you need Xcode as well as executing ‘xcode-select —install’ from the command line.

Several people have reported that CLion fails to compile projects when the project is stored on an external USB drive. Unclear whether this is is an issue with USB drives being slow. Solution: Move your project to your computer’s hard drive.

Modify CMakeLists.txt file to include the flags you want for compilation, for example

set (CMAKE_CXX_FLAGS "-g -std=c++14 -Wall -Wextra")
To create unix makefiles that work in linux labs. You need to comment out the cmake version in CMakeLists.txt since cmake in CSS Labs is 3.5.1

```
# cmake_minimum_required(VERSION 3.9)
```
To generate a unix make file, use cmake -G "Unix Makefiles" and afterward you can use make. If you have already built the project, use make clean to clean up the files.

To create .h and .cpp files that are lowercase, Settings > Code Style > C/C++ > New File Extensions > File Naming Convention

Use `set(CMAKE_VERBOSE_MAKEFILE ON)` to see the exact compilation instructions

Restricting line length to 80 char on Mac: `CLion -> Preferences -> Editor -> Code Style -> Right margin (columns)` to 80

## Tips & Hints for Code::Blocks
You can rename the default file main.cpp to ass1.cpp by right clicking on it and choosing first Close File and then Rename File

You can configure the compilation flags under Settings >Compiler

Code::Blocks as well as other IDEs can ceate a new class file with some default code. If you are using Code::Blocks, in the File->New->Class dialogue, make sure the following options are checked:
```
Header and Implementation file shall be in the same folder
Header and Implementation file shall always be lowercase
```

![code-blocks-screenshot.png](/files/code-blocks-screenshot.png)
```
File->New->Class dialogue
```
Code::Blocks categorizes files by type on he left hand side. If you do not want this, unselect Project->Project Tree->Categorize by File Types to see all files as one list.

Tips & Hints for Eclipse
You can configure the compilation flags under Project > Properties > Cross G++ Compiler.

You can rename the default file which is the name of the project from projectname.cpp to ass1.cpp by right clicking on it and choosing first Rename

To make the class and header files lowercase, change it under Preferences > C/C++ > Code Style > Name Style > C++ Header File > Capitalization and Preferences > C/C++ > Code Style > Name Style > C++ Source File > Capitalization

## Tips & Hints for Visual Studio
Make Visual Studio keep the output window open, but only under WIN32
```
int main() {
    cout << "Hello World" << endl;
#ifdef _WIN32 
    std::cout << "Press return to exit" << std::endl;
    getchar();
#endif
    return 0;
}
```

## Tips & Hints for XCode
I don’t have any. Email me some.

## Tips & Hints for emacs/vi and g++
If you are using emacs/vi and g++ from the command line, you don’t need tips and hints, but if you have a good setup, email it to me.