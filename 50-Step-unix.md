# 50-Step Unix

For each question, find the correct unix command that will get the exact result

Sample Question: List all files that end with cpp  
```ls *.cpp```

Sample Question: Count the number of files that end with .h  
```ls -1 *.h | wc -l```

1. Get the manual for `ls`
1. Search the manual page names and descriptions for anything containing `git`
1. What happens when you type `l` followed by `TAB` `TAB`
1. Print the name of the current working directory
1. After you execute `ls -al .bash_profile`, what is the shortcut to repeat the same command
1. After you execute `ls -al .bash_profile`, how do you execute a modified version editing the line
1. Machine name (something like `csslab1.uwb.edu`)
1. Command to get the IP address
1. Find the IP address (or addresses) for `google.com`
1. The Operating System 
1. Number of processes that are currently running on the machine
1. The process that is using the largest percentage of memory
1. The process that is using the least amount of CPU
1. The list of processes without the header line (start from 2nd line)
1. Keyboard input to stop running the command `python -c 'while True: 1*1'`
1. Run `python -c 'while True: 1*1'` in the background. Find all running processes that have the word python in them
1. Find all running processes that have the word python AND while in them
1. Find and terminate the process that has the word python AND while in it
1. Your username
1. What groups do you belong to
1. What shell are you using
1. Create an empty file named `funny`
1. Print a long listing of the file `funny`, so you can see its permissions
1. Make `funny` to be read-write-executable by you, read-executable by group and readable by everybody
1. Add the command `ls -al /` as the first line of `funny` (without using an editor)
1. Execute `funny`
1. Add the command `sleep 10` as the second line of `funny` (without using an editor)
1. Copy `funny` to `not-so-funny` AND preserve its permissions
1. Make `not-so-funny` to be executable by everybody, but not readable or writeable by everybody (user and group permissions should stay the same)
1. Make `not-so-funny` to be executable by user, group and everybody, but no read or write permissions to user group or everybody, and then delete `not-so-funny` without getting a confirmation prompt
1. Use scp to copy funny to `/tmp` in `csslab9.uwb.edu machine` with the new name `funny-XXX` where XXX is your username
1. List all files in `/tmp` in csslab9.uwb.edu, using ssh but without logging in to csslab9. The default shell, usually bash, should not be executed, but of course you have to make a connection to the machine and execute ls on that machine.
1. Execute  `/tmp/funny-XXX` on `csslab9.uwb.edu`, use ssh but do not login to csslab9, XXX is your username
1. Count how many files there are in `/usr/bin` that has the word `zip` in them
1. List all files in `/usr/bin` that has the word `yum` in it using find
1. Make a directory called `yummies`
1. Copy all files in /usr/bin that has the word `yum` in it into the directory `yummies`
1. Create a zip file, `my-yummies.zip`, that includes the directory yummies
1. Create a compressed tar file, `my-yummies.tar.gz`, that includes the directory yummies
1. Append `my-yummies.zip` to `big-file` 3 times
1. Check the file size of `big-file` in a human readable format
1. You want to download the `.nanorc` file at https://gist.github.com/jclosure/63820f48cb6551a43a0b272c3542389f The raw file URL is https://gist.githubusercontent.com/jclosure/63820f48cb6551a43a0b272c3542389f/raw/093eff95fcfc6c3c547d9854ebb9a027bb285558/.nanorc Use wget do download it
1. Use `git` to clone `https://github.com/pisan343/hello`
1. Change into the directory hello and execute `simplecompile.sh` in that directory
1. Fix main.cpp and if necessary `simplecompile.sh` so you do not get any memory leak warnings or style warnings. Use `nano` as your text editor
1. Print `main.cpp` on the standard output
1. Display `main.cpp` in the standard output waiting for a key at the end of each page and with the ability to go back pages
1. Display the time it takes to execute `sleep 1` in terms of total time elapsed and the time consumed by system overhead
1. The full path for the executable for `ls` located
1. (Not a unix command) Why is https://xkcd.com/149/ funny?

If you need some extra help, try some of the commands below
```
CTRL-a CTRL-b CTRL-c CTRL-e CTRL-f
apropos awk cat cd chmod cp dig du
echo find git grep groups hostname
kill less ls man mkdir more nslookup
ps rm scp sleep ssh tar time touch
uname wc wget which whoami zip 
```