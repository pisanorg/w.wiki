# Setting up your Development Environment

**The below information is a bit dated (was written in 2018), but included here as it might still be useful for many people.**

Setting up your development environment is not a quick task, but if done right it can save you hundreds of hours.

My preferred development environment for C++ is CLion running on Mac. I have also included details of my Windows development environment since lots of people use Windows. Visual Studio, Eclipse and other IDEs have similar features to CLion, so modify the instructions as needed to get the same functionality.

## Msys2 (Windows)
CLion relies on external programs for compilation which means you need to have g++ and gcc already installed. There are multiple options (MinGw, Cygwin, etc) but my preferred one is Msys2 which provides a unix like environment under Windows. It also helps install additional programs easily.

1. Right Click on `Start > System > Search` for View Advanced System Settings > Environment Variables, Add new user variable HOME with %USERPROFILE% - this will make Msys2 start in the windows directory (if you do this after installing Msys2, move files from C:\msys64\home\pisan to  C:\Users\pisan manually https://github.com/valtron/llvm-stuff/wiki/Set-up-Windows-dev-environment-with-MSYS2 

2. Install Git for Windows https://git-scm.com/downloads

3. Install MSys2 https://www.msys2.org/ on default directory C:\msys64 Follow the instructions on the web page, especially about 'pacman -Syu' to update package database and core system

```
pacman -S --needed mingw-w64-x86_64-emacs mingw64/mingw-w64-x86_64-gcc python3 mingw64/mingw-w64-x86_64-putty mingw64/mingw-w64-x86_64-cmake mingw-w64-x86_64-toolchain msys/unzip python3-pip mingw32/mingw-w64-i686-make msys/git
pip install --upgrade pip
```

4. Run `c:\msys64\mingw64.exe` to get started and pin it to the taskbar for future
5. Make sure the compilers are installed, try `which g++` to find the location of g++
6. You can configure Putty under Windows as well as ssh under Msys2 to use public/private keys to allow login without using password. Run `C:\Program Files\PuTTY\puttygen.exe` to generate a private key. Save it to your windows machine. Copy the "public key" (starts with ssh-rsa ....). On the linux server, such as `uw1-320-01.uwb.edu`, edit the file `~/.ssh/authorized_keys` and paste the "public key" to this file. Configure Putty on windows to use your netid as the auto-login username (under Connection > Data) and Connection > SSH > Auth should have the private key file for authentication. You can now login to uw1-320-01 without entering a password. Repeat editing the authorized_keys file for each of the CSS Linux machines as needed.

## Cygwin (Windows)

An alternate to MSys2. Download page at https://www.cygwin.com/ and tutorial to get g++ compiler at https://cs.calvin.edu/courses/cs/112/resources/installingEclipse/cygwin/


## Mac
Mac relies on Xcode for compilers or you can install g++ and gcc via brew

1. Install Xcode -- we need it for the command line tools
2. Start XCode and agree to Terms and Conditions
3. Open terminal use: "xcode-select --install" This will install comman-line interface (CLI)
4. Install homebrew
5. Open terminal use: brew install valgrind gcc make cmake emacs gdb wget python3

## CLion

Install CLion, assuming Msys2 has already been set as above for Windows or necessary programs installed for Mac
Settings > Editor > Live Templates > CMake -- create a new shortcut named "wall" as follows
```
# CSS Linux Lab only has cmake 3.5
cmake_minimum_required(VERSION 3.5)

# Minimum c++14
set(CMAKE_CXX_STANDARD 14)

# have compiler give warnings, but not for signed/unsigned
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -g -Wall -Wextra -Wno-sign-compare")
```

4. Add Ctrl-R as a Clion shortcut for Run
5. Ctrl-I as Auto-Indent Lines (instead or inaddition to Ctrl-Alt-I)
6. Check that you can use different toolchaings
- g++ for regular Windows development
- wsl for compiling things under ubuntu and using valgrind
- Visual Studio's compiler -- if necessary

7. If you are using GitHub
Download gitignore for JetBrains.CLion from https://github.com/github/gitignore/tree/master/Global and save it to ~/.gitignore_global
File > Settings > Plugins -- enable GitHub and Git Integration plugins
File > Settings > Version Control > GitHub -- add your github account
File > Settings > Version Control > Git -- add executable to git program, something like c:\msys64\usr\bin\git.exe

Confirm that Using VCS menu option, files can be committed and pushed to repository
If you have installed WSL (Windows Subsystem for Linux)
Follow instructions on https://www.jetbrains.com/help/clion/how-to-use-wsl-development-environment-in-clion.html and https://blog.jetbrains.com/clion/2018/01/clion-and-linux-toolchain-on-windows-are-now-friends/ to setup ubuntu-clion connection
sudo apt-get install cmake gcc clang gdb build-essential
wget https://raw.githubusercontent.com/JetBrains/clion-wsl/master/ubuntu_setup_env.sh && bash ubuntu_setup_env.sh



