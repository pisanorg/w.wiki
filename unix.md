# Unix

There are many flavors of Unix, below are some useful terms and commands to get your started.

If working in CSS Lab, see [css-linux-lab](./css-linux-lab) instructions as well.

Easy Start:
- If you don't have easy access to a unix environment, try [https://repl.it/](https://repl.it/). Create a "new repl". In the editor window use CTRL-Shift-P under Windows or Command-Shift-P under Mac, to open to dialogue box. In the dialogue box, scroll down to "Open Shell" and select it. A quick and easy unix environment to play with!

[50-step-unix](50-step-unix) - Learn unix by answering 50 questions

Additional Tutorials: 
- [https://folk.uio.no/tiago/teaching/unix2018/unix-exercises/](https://folk.uio.no/tiago/teaching/unix2018/unix-exercises/),
- [https://heim.ifi.uio.no/gisle/staging2/drupalprimer/unix/unix_ix.html](https://heim.ifi.uio.no/gisle/staging2/drupalprimer/unix/unix_ix.html),
- [http://www.ee.surrey.ac.uk/Teaching/Unix/unixintro.html](http://www.ee.surrey.ac.uk/Teaching/Unix/unixintro.html),
- [https://www.tutorialspoint.com/unix/index.htm](https://www.tutorialspoint.com/unix/index.htm),
- [http://staff.washington.edu/waldrw/linux-101.htm](http://staff.washington.edu/waldrw/linux-101.htm)
- [https://kcls.org/blogs/post/learning-paths-on-lynda-com/](https://kcls.org/blogs/post/learning-paths-on-lynda-com/) -- If you have a King County library card, you can access Lynda for free 

**Operating Systems**: Windows, Mac OS, Unix (Sun Solaris, Gnu/Linux, MacOS X)

**Graphical User Interfaces**: Fixed for Windows and Mac OS, flexible for Unix

All major servers and systems run Unix and its variations - Amazon, Google, Facebook, …

**Kernel**: Manages programs- allocates time, memory, handles communications

**Shell**: Interface from user to kernel. The program that you are directly interacting with. Common ones are bash, tcsh, csh, ksh, sh, …

Everything is a process or a file.

**File**: data on hard disk. Created using editors, running compilers, or redirecting output.

**Process**: Has an owner, a process id (PID), some allocated memory, and some information on how much CPU time it has used, when it was started, etc.

We delete files using `rm`

We terminate processes using `kill` (if necessary)

**Root user**: The owner account for the machine. Can make any changes, kill any process, delete any file. Logging in as root is dangerous, so hardly ever used other than setup

**User Groups**: Any number of groups. Different groups might have different privileges. You can even set it up so that different groups can only login at different times.

**Directory Structure**: `/` is top level directory. Everything is under that. `/home` has the home directories. `/bin` and `/usr/bin` has the system commands (such as `ls`, `g++`). sometimes local programs are installed in `/usr/local/bin`

### Interaction

To interact with a unix machine we need a terminal. We can open a terminal from the graphical interface if we are physically in front of the machine, or we can use a program to create a terminal and connect to it. Common programs are putty and [MobaXterm](https://mobaxterm.mobatek.net/) from Windows, ssh via Terminal on MacOS.

The Terminal is just the interface to to the unix shell. What terminal program we use does not effect any of the operations.

When you login, the default shell program is run, most often `/bin/bash`. This program waits for your instructions

```
pisan@uw1-320-10:~$ 
```

See [css-linux-lab](./css-linux-lab) when working in CSS Linux lab.

```
touch, ls, mkdir, cd, cd .., ls -al, pwd, 
ls ucourses/css133/ass1, ls ~, ls ~/ucourses/css133, 
cp fromfile tofile, 
mv fromfile tofile, rm deletefile, rm -rf deletedirectoryANDallfilesInIt, 
clear, cat, less, more, head, tail, grep, grep -i, wc, who, whoami, wget, exit, logout
```

Redirection
```
ls -al > allfiles.txt
cat allfiles.txt
```
Input from user
```
cat > words.txt
apple
orange
pear
^D (Control D to stop)
```

```
cat words.txt allfiles.txt > combined.txt
sort words.txt

sort < words.txt

sort < words.txt > sorted.txt

cat words.txt | sort

cat words.txt | sort > sorted.txt
```

**Wildcards**: ls *.txt, ls a*

**Manual**: `man ls`, simpler one line version `whatis ls`

**Search Commands**: `apropos copy`, `apropos copy | more`

### Files

Files have access writes on what operations are allowed: Read Write Execute are the basic operations.
```
drwx------    onlyusercanRWX.txt
drwxr-x---    usercanRWXgroupcanRX.txt
drwxr-xr-x    usercanRWXallcanRX.txt
```

RWX uses the binary system, where X is 1, W is 2 and R is 4
```
chmod 700 onlyusercanRWX.txt
chmod 750 usercanRWXgroupcanRX.txt
chmod 755 usercanRWXallcanRX.txt
chmod 777 everybodyCanWrite.txt

```

### Controlling processes
`sleep 5`

`sleep 5 &` – sleep in the background

`sleep 5; echo "Hello" &` – sleep 5, say Hello. The process is in the background. We’ll see it when it prints

`ps` - list of processes

`kill 20777` – kill process

`kill -9 20777` – kill stubborn process, don’t wait for it to cleanup

### More commands

```
df, gzip, zip, diff, find, history

find . -name "*.txt" -print
find . -size +1M -ls
```

### Environment Variables
```
env, echo $HOME, echo $PATH
```

### Editors
```
nano, pico, emacs, vim
```

### Simple programs

Create a directory `~/bin` to put your programs

Add these lines to `~/.bash_profile` so that the path is set to find your programs. You will need to logout and log back in to have the PATH be set.

```
PATH="/home/NETID/XXXXX/bin:${PATH}"
export PATH
```
use chmod 755 filename so that the files are executable

To execute a file in the current directory, use ./listcpp.sh

listcpp.sh
```
#!/bin/bash


echo '-------------------------------------'
echo 'List all cpp files'
echo '-------------------------------------'

ls -al *.cpp
```

findcpp.sh
```
#!/bin/bash


echo '-------------------------------------'
echo 'Find all my cpp files'
echo '-------------------------------------'

find ~ -name "*.cpp" -print
```