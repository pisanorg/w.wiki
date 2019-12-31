
# CSS Linux Labs

The CSS Linux labs are located at UW1-320. The official page for all CSS labs is at https://www.uwb.edu/css/facilities

Connecting to the CSS Lab machines is similar to connecting to homer (one of the main UW machines). The instructions from [IT Connect are here](https://itconnect.uw.edu/wares/uware/putty-software/putty-for-homer-users/)

[UWB ACM](https://uwbacm.com/) runs linux workshop in the beginning of the quarter. Their [GitHub page](https://github.com/UWB-ACM) has good information.

[CSS Linux Lab Wiki](http://depts.washington.edu/cssuwb/wiki/linux_lab) has a list of installed software and other goodies.

To work on the Linux machines, you need to 1) Establish a secure connection, 2) Transfer your files, and 3) Compile your program.

A video demonstrating how to connect is available for [Mac](https://youtu.be/GXepXdYn2Xg) and [Windows](https://youtu.be/MnVFQtyPs38)


***

CSS Linux Lab is moving **from one cloud to another** in Winter 2020. Follow the instructions below to connect to the old CSS Linux Lab with machines named `uw1-320-XX` where `XX` stands for a machine number `01-15`.

To connect to the new CSS Linux Lab, with machines named `csslabX.uwb.edu` where `X` stands for machine number `1-12`, follow the instructions below with the new machine names. If you connect to `csslab1` (or any of its siblings) AND you want to use `clang++` and `clang-tidy`, after you log in, execute the following command to use the new toolset. You will have to execute this command **every time** you log in and want to use `clang++`

```
$ scl enable llvm-toolset-7.0 bash
$ which clang++
```

I finally got tired of typing the above command each time I logged into the CSS Linux Lab, so I put the following code ***at the every end of*** my `.bash_profile`

```bash
# switch to clang++ if necessary
WHEREISCLANG=`which clang++ 2> /dev/null `
MACHINENAME=`uname -n`

[ -z "$WHEREISCLANG" ] && \
    echo "switching to clang++: scl enable llvm-toolset-7.0 bash" && \
    scl enable llvm-toolset-7.0 bash && echo "*****" && \
    echo "Type exit a second time to logout out of $MACHINENAME" && \
    echo "*****"
```

It is not pretty, but it works!

If you are into using aliases and bash scripts, here is another optional one

```bash
# NETID for CSS machines, set manually if necessary
NETID=`whoami`

uptimecmd=""

# To log into another CSS machine
# $ uwbR1
# $ uwbR8

for i in {12..1}
do
    cmd="uwbR$i='ssh $NETID@csslab$i.uwb.edu'"
    eval "alias $cmd"
    uptimecmd="ssh $NETID@csslab$i.uwb.edu 'uname -n; uptime'; $uptimecmd"
done

# To get the uptime and the number of users on each CSS machine
# $ uwbRuptime
eval "alias uwbRuptime=\"$uptimecmd\""
```

***

### 1. Establish a secure connection

If you are on-campus, you already have a secure connection. If you are working from home or Starbucks, keep reading.

Download and install Husky OnNet https://itconnect.uw.edu/connect/uw-networks/about-husky-onnet/use-husky-onnet/

### 2. Transfer your files

UW provides [U Drive](https://itconnect.uw.edu/wares/online-storage/u-drive-central-file-storage-for-users/) with up to 50GB of storage space. You can access the U Drive multiple ways (see link above). When you log in to the CSS Linux Lab if all is working well, U Drive should appear as a directory (aka folder).

#### 2a. Transfer your files

Install a program to transfer your files and make sure you can connect to `uw1-320-lab.uwb.edu`. FTP (file transfer protocol) is one of the oldest protocols for the internet for transferring files. SFTP is the secure FTP protocol. The recommended programs are:

- For Windows, MobaXterm allows shell access as well as an easy way to transfer files, download from https://mobaxterm.mobatek.net/
- For Windows, to transfer files you can also use WinSCP https://winscp.net/eng/download.php
- For Mac or Windows, FileZilla https://filezilla-project.org/
- On Mac and Unix, you can also use the terminal to transfer your files
```
$ scp -pr myprojectfolder netid@uw1-320-01.uwb.edu:
```

`-p` flag preserves file permissions, so files that are executable are still executable on the CSS Linux Lab after copying.

`-r` flag makes it recursive, so everything in myprojectfolder will get copied.

`netid@uw1-320-01.uwb.edu:` where `netid` has to be replaced by your actual UW netid is the destination. The final `:` (colon) is important. If you forget it, `scp` will just make a local copy of `myprojectfolder`. You could also indicate the exact folder destination, if you know the directory structure on the CSS Linux Lab machine, using:
```
$ scp -pr myprojectfolder netid@uw1-320-01.uwb.edu:courses/css343/ass1/
```

SFTP uses port 22 which you might have to specify on some programs.

#### 2b. Transfer your files

If you are on the UW wifi or if you have a fast internet connection with Husky OnNet (VPN) running, you can also mount [U drive](https://itconnect.uw.edu/wares/online-storage/u-drive-central-file-storage-for-users/). Mounting U drive lets you see U drive as if it was on your local computer. You can then drag files into any folder in U drive.

- For Windows, in `File Explorer`, select `This PC` on the left hand side, and then on the Computer tab, select `Map Network Drive` to map `udrive.uw.edu` https://support.microsoft.com/en-us/help/4026635/windows-map-a-network-drive. If it does not work, see (Microsoft)[https://support.microsoft.com/en-us/help/323420/how-to-share-files-folders-over-a-network-for-workgroups-in-windows] web page on connecting to servers.

- For Mac, in Finder, choose menu option `Go > Connect to Server` (shortcut Option-K) and enter `smb://udrive.uw.edu`. If all goes well, you should see U drive as Network folder in the Sidebar of Finder.

- For Unix, you might have to search the internet. [Here](https://unix.stackexchange.com/questions/62677/best-way-to-mount-remote-folder) is an article to get you started.

Mapping of files from U drive to your PC requires a secure connection and high-speed internet. May not work reliably from off-campus. Once files are mapped, you can move files around, but you cannot execute commands on the linux machine this way, so you will still need to use Terminal and ssh to compile your program and run your program on the server.

### 3. Compile your program

Before you can compile your program on the linux machine, you need a terminal window.

- For Windows, MobaXterm allows shell access as well as an easy way to transfer files, download from https://mobaxterm.mobatek.net/
- For Windows, PuTTY https://itconnect.uw.edu/wares/uware/putty-software/
- For Mac, Terminal (located in /Applications/Utilities) and use `ssh uwid@uw1-320-lab.uwb.edu`

Putting all your programs into the same folder will quickly get messy, so follow the instructions below to create folders.

1. `ls -al` -- look at all the files and directories on the linux machine
2. `mkdir ucourses` -- create a directory called ucourses.
3. `cd ucourses` -- change into the directory ucourses
4. `ls -al` -- look at the files in ucourses, should be empty
5. `mkdir css133` -- create a directory called css133
6. `cd css133` -- change into directory css133
7. `mkdir labs` -- make a directory called labs
8. `pwd` -- check out out current directory, should be /home/NETID/uwid/ucourses/css133/labs
9. `cd labs` -- change into directory called labs
10. `mkdir lab1` -- make a directory, you have probably caught on to the pattern by now
11. `cd lab1` -- yep, now we are in /home/NETID/uwid/ucourses/css133/labs/lab1

Using your FTP program (WinSCP or FileZilla), transfer your program, let's call it `hello.cpp` to the lab1 directory you just created.

Compile your program using
```
$ g++ -std=c++14 -g -Wall -Wextra hello.cpp -o hello
```
or
```
$ clang++ -std=c++14 -g -Wall -Wextra hello.cpp -o hello
```

or if you have `simplecompile.sh` for your program

```
$ ./simplecompile.sh
```

Make sure that your program works as expected. Do not type the `$` sign. That is the shell prompt. Depending on your configuration you might see `>` instead.

```bash
> ls -al
> ./hello
```

Assuming your program compiled without warnings and executed as expected. Let's create an output file that shows it all.

If you have `simplecompile.sh` for your program

```
$ ./simplecompile.sh > output.txt 2>&1
```

The above command runs `simplecompile.sh`, `>` redirects all text that would normally go to standard output (STDOUT) to the file `output.txt`. The `2>&1` redirects all text that would go to standard error (STDERR) to the file `output.txt`. When you run `simplecompile.sh` just by itself, both STDOUT and STDERR gets printed on the console together.

an alternative using basic unix commands is as follows:

```bash
> script output.txt
> g++ -std=c++14 -g -Wall -Wextra hello.cpp -o hello
> ./hello
> valgrind ./hello
CTRL-d
```

The `script` command captures everything displayed at the screen (until CTRL-d is entered) into the file `output.txt`. We can see the contents of this file using `cat output.txt` and `more output.txt`. Try them both to see the difference. `valgrind` examines if the program has any memory leaks. More information on valgrind is [here](valgrind.html)

To change back to our HOME directory, use
```bash
> cd
> ls -al
```

Unix shells are often configured to complete when tab is pressed, so if you are in the HOME directory. You can use
```bash
> cd uc[TAB]
```
which will complete to ucourses. This allows us to type the starting letters and use [TAB] to complete directory names.
```bash
> cd ucourses/css133/labs/lab1/ 
```

## Additional Unix Commands

`help` -- list of commands defined in the shell

`help help` -- get help on the `help` command

`echo "Hello"` -- prints "Hello" to the terminal window

`help cd` -- get help on the `cd` (change directory) command

`rm filename` -- remove filename. Does not print a message, just does it.

`ls -al ~/ucourses/css133/` -- list all files in the directory ~/ucourses/css133/ The `~` means HOME directory

`cd ..` -- move to the parent directory. If we were in `~/ucourses/css133/` we would now be in `~/ucourses/`

`nano hello.cpp` -- a simple text editor

`head hello.cpp` -- print the first couple of lines of the file `hello.cpp`

`tail hello.cpp` -- print the last couple of lines of the file `hello.cpp`

`cat hello.cpp` -- print all of the file

`cp hello.cpp hello2.cpp` -- copy hello.cpp to hello2.cpp. Will overwite hello2.cpp if it exists

`mv hello2.cpp moved.cpp` -- move hello2.cpp to moved.cpp. Will overwite moved.cpp if it exists

`cp lab1/*.cpp lab2/` -- copy all files with extension cpp from lab1 directory to lab2 directory

`ls -al > allfiles.txt` -- execute `ls -al` which lists all files in directory, but instead of printing to screeen, redirect the output to a file called allfiles.txt

`./hello > hello-out.txt` -- execute our program hello and redirect all output to file. The program hello must be in the current directory.

`wc hello.cpp` -- print newline, word, and byte counts for each file given

`cat hello.cpp | wc ` - print the file hello.cpp, but instead of printing to the screen, pipe the output to be the input for `wc` command

`grep int hello.cpp` -- print all the lines that have the string `int` in them

`grep int hello.cpp | wc ` -- print all the lines that have the string `int` in them and feed the woutput to `wc` to count the lines

`cat /etc/passwd` -- print the file /etc/passwd which has information on all users on this system

`grep ma /etc/passwd` -- print all the lines in /etc/passwd that has the string `ma` in it

`du -sh ~` -- display the disk usage as summary (`-s`) in a human readable format (`-h`) of the user's home directory (`~`). Useful to find out if you are close to disk quota. U-drive[1](https://www.uwb.edu/it/service-catalog/file-storage/uw-hosted-storage/uw-udrive), [2](https://itconnect.uw.edu/wares/online-storage/u-drive-central-file-storage-for-users/) has 50 GB quota. The B-drive (network drive for the csslabX machines) has a 2 GB quota.

`sftp <netid>@sftp.udrive.uw.edu:udrive` -- connect to U-Drive using the secure ftp protocol. Change into the `udrive` directory which should have the user's files. You can then use `ls` to list files, `get <filename>` to transfer a file to the local computer, `get -r <directory>` to transfer a directory to the local computer.

## Unix Shell

The unix shell is itself a program with lots of functionality. A comprehensive guide can be found from [GNU](https://www.gnu.org/software/bash/manual/html_node/Command-Line-Editing.html) page and a short reference list is available from http://teohm.com/blog/shortcuts-to-move-faster-in-bash-command-line/ but the important ones are
```
arrow keys to move forward, backward, previous command in history
CTRL-A  - move to beginning of line
CTRL-E  - move to end of line
CTRL-K  - kill line, from cursor forward
CTRL-Y  - yank line (paste it back)
```


## Makefiles

Under unix you can use a `Makefile` to compile your programs. 

In most cases, you should not write a Makefile by hand. There are lots of programs that will generate a Makefile for you.

For example, given a `CMakeLists.txt` file with the following content
```
# CSS Linux Lab only has cmake 3.5
cmake_minimum_required(VERSION 3.5)

project(factorial)

# Minimum c++14
set(CMAKE_CXX_STANDARD 14)

# have compiler give warnings, but not for signed/unsigned
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -g -Wall -Wextra -Wno-sign-compare")

add_executable(factorial main.cpp factorialtest.cpp factorial.cpp)
```

You can execute `cmake CMakelists.txt` to get a [239 line Makefile](files/sample-Makefile.txt)

If you want to learn about MakeFiles, there are multiple tutorials available (e.g [1](https://www.cs.fsu.edu/~myers/howto/makefiles.txt), [2](https://web.stanford.edu/class/cs193d/handouts/make.pdf), [3](http://mrbook.org/blog/tutorials/make/), etc)

Here is a simple Makefile:
```
EXECUTABLE = ass1
SOURCES = ass1.cpp dollaramount.cpp

CC = g++
CXXFLAGS = -std=c++14 -g -Wall -Wextra

all:
	$(CC) $(CXXFLAGS) $(SOURCES) -o $(EXECUTABLE)

clean:
	rm *.o $(EXECUTABLE)
```

You place the Makefile in the same directory as your source code.

`make clean` - deletes any .o files and the executable
`make` - creates the executable calling `g++ -std=c++14 -g -Wall -Wextra ass1.cpp dollaramount.cpp -o ass1` in this example

TABs are significant in Makefile, so if you copy-paste the above code it may not work. You can download it from here <a href="Makefile.sample" download>Makefile.sample</a>, rename it and use any text editor to modify it.

## Debugging

I cannot debug your code, but can give you some general help in debugging programs:

1. Add `cout`  statements to find out exactly what line is causing the problem by printing out the relevant variables. Once you find the problematic line, break that line into its components. If it is an "if" statement, separate each of the conditions into different "if" statements. If it is an assignment statement, use `cout` to print right hand side and left hand side of the statement separately. If the line is calling another function, add `cout` statements to that other function. You want to find the exact line between 2 `cout` statements that is causing the error.

2. Include the `cassert` library and add assert statements into your code. The assert statement will make your program stop if the assertion is false. http://en.cppreference.com/w/cpp/error/assert

3. Use breakpoints and debugging offered by your IDE. How to do this depends on your IDE

4. Used "gdb" under linux, or on your system if it is available. "gdb" is a powerful, but also complex text based debugger. The tutorial at https://www.cs.umd.edu/~srhuang/teaching/cmsc212/gdb-tutorial-handout.pdf and other internet tutorials might be required to get started.

## Memory Leak

`cout` statements every time the object is created/deleted can be helpful

Keeping a static class variable that counts up/down every time an object is created will let you check that all created objects have been destroyed, or how many are in existence at a given time.

Passing objects by value creates a shallow copy of the object. Compiler automatically generates:

- default no argument constructor
- default destructor
- copy constructor
- assignment operator

so write your own versions, that prints out messages or uses `assert` to stop the program from running as necessary.

## Editing files under Unix

Several text based editors are available under Unix

`nano`: simple editor, https://www.nano-editor.org/docs.php  
`vim`: Has code highlighting, but a bit harder to use https://vim.sourceforge.io/docs.php  
`emacs`: Has everything, the kitchen sink and more (including M-x snake and M-x doctor) https://www.gnu.org/software/emacs/tour/  
Editors for real programmers https://xkcd.com/378/

If you have mapped `udrive` to your local computer, you can also edit the files directly under your PC/MAC editor while still compiling them on unix via PuTTY/Terminal

## ssh connection error to CSS Linux Lab

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@       WARNING: POSSIBLE DNS SPOOFING DETECTED!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
The ECDSA host key for uw1-320-lab.uwb.edu has changed,
and the key for the corresponding IP address 172.21.198.94
is unknown. This could either mean that
DNS SPOOFING is happening or the IP address for the host
and its host key have changed at the same time.
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ECDSA key sent by the remote host is
SHA256:BWdXR3uAJrIagn9eIy9e71b2L2rXSl2ASbNoL1hiSx0.
Please contact your system administrator.
Add correct host key in /Users/isabelsantini/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /Users/isabelsantini/.ssh/known_hosts:3
ECDSA host key for uw1-320-lab.uwb.edu has changed and you have requested strict checking.
Host key verification failed.
```

Why is this happening? uw1-320-lab is in fact a cluster of 15 machines uw1-320-01 to uw1-320-15. Each machine has its own security key. When you connect to uw1-320-lab, you get assigned to a random machine, anyone from 01 to 15. Most of the time you do not care about what machine you are connecting, so it is all good.

Except, on Linux and Mac systems when you connect to a machine for the first time, it stores the secret key in ~/.ssh/known_hosts file. Next time you connect, it checks that the secret key is still the same. The first time you connected to uw1-320-lab, it might have been uw1-320-05, so the secret key for uw1-320-05 got stored as the key for uw1-320-lab. Next time you try to connect to uw1-320-lab, the DNS server connects you to uw1-320-09. Your computer says "WOW, SOMETHING IS WRONG. THIS IS NOT THE COMPUTER YOU ARE LOOKING FOR. WARNING: POSSIBLE DNS SPOOFING DETECTED!" because the security keys do not match.

**How to fix it?:** 

1. Add the following line to your ~/.ssh/config file. Create this file if necessary.
```
UserKnownHostsFile=/dev/null    
```

2. When connecting to the CSS Linux lab use this command instead
```
ssh -o UserKnownHostsFile=/dev/null myuwnetid@uw1-320-lab.uwb.edu
// or maybe if you do not want to confirm it each time
ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no  myuwnetid@uw1-320-lab.uwb.edu
// can also create an alias in your ~/.bashrc file on your local computer as such
alias uw1lab='ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no myuwnetid@uw1-320-10.uwb.edu'
```
2. Delete the line that has uw1-320-lab in your ~/.ssh/known_hosts (You can even delete the whole file, it will get regenerated by asking you if you really want to connect each time you connect to a new host). In the future, instead of connecting to uw1-320-lab, connect to uw1-320-XX where XX is your new favorite linux machine. You can change what XX is, but you should not connect to uw1-320-lab as the wrong key will get stored in ~/.ssh/known_hosts








