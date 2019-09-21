
**Origins:** Taken from http://courses.washington.edu/css342/zander/Notes/valgrind authored by Carol Zander, some modifications by Yusuf Pisan

# About valgrind (memory checker)

If you need to track down a bug where memory is being corrupted, there is
a useful tool called valgrind. If you write outside the bounds of an array,
it is possible that you overwrite the memory needed for the delete operation.

Typically the size of the array is stored in memory just before the array.
Suppose you have array A. Now suppose array B is stored in memory just after A.
If you write outside of A, you may overwrite where the size is stored for B.
Then, when you try to delete the array B, you crash.

The error shows itself to you as the destructor or delete, but it is
not the problem. It could be any routine and can be hard to track down.

On the linux machines, valgrind is a memory checker (there is a link to
its home page on our website). To use valgrind, after you compile, 
enter:  valgrind ./a.out

This will execute your program, give output, as well as run it through
valgrind. Here is a simple program that both reads and writes outside
the bounds of the array, and has a memory leak:
```C
void messAround(int p[]) {
   p[8] = 100;             // invalid write
   p[2] = p[8];            // invalid read
}

int main() {
   int* p = new int[5];    // memory leak, never deleted
   messAround(p);
   return 0;
}
```
Here is the output from valgrind with commentary:

```
Memcheck, a memory error detector
Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
Command: ./a.out

Invalid write of size 4
   at 0x400606: messAround(int*) (in /home/NETID/cssclass/a.out)
   by 0x400641: main (in /home/NETID/cssclass/a.out)
     Address 0x5ab6ca0 is 12 bytes after a block of size 20 alloc'd
   at 0x4C2E80F: operator new[](unsigned long) (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
   by 0x400631: main (in /home/NETID/cssclass/a.out)
```

Commentary -- what is useful here is knowing that the invalid write
is in `messAround()`. The call chain is shown, but you only care about
the end of the chain, i.e., the function listed first. Ignore the 
detailed information. This tells you that it is here that you are 
writing outside of your array. That's where the error is.

```
Invalid read of size 4
   at 0x400618: messAround(int*) (in /home/NETID/cssclass/a.out)
   by 0x400641: main (in /home/NETID/cssclass/a.out)
     Address 0x5ab6ca0 is 12 bytes after a block of size 20 alloc'd
   at 0x4C2E80F: operator new[](unsigned long) (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
   by 0x400631: main (in /home/NETID/cssclass/a.out)
```

Commentary -- same as before, what is useful here is knowing that
the invalid read is in `messAround()`. Ignore the detailed information.

```
HEAP SUMMARY:
    in use at exit: 72,724 bytes in 2 blocks
  total heap usage: 2 allocs, 0 frees, 72,724 bytes allocated

LEAK SUMMARY:
   definitely lost: 20 bytes in 1 blocks
   indirectly lost: 0 bytes in 0 blocks
     possibly lost: 0 bytes in 0 blocks
   still reachable: 72,704 bytes in 1 blocks
        suppressed: 0 bytes in 0 blocks
Rerun with --leak-check=full to see details of leaked memory

For counts of detected and suppressed errors, rerun with: -v
ERROR SUMMARY: 2 errors from 2 contexts (suppressed: 0 from 0)

For the details, enter:  valgrind --leak-check=full ./a.out

```

Commentary -- you can see there is a memory leak because 
20 bytes are definitely lost.

Another error that valgrind tells you about is if you try to
use garbage, e.g., `cout << p[3] << endl;` in the above program.
Valgrind will say: `Use of uninitialised value.`

Don't worry about the suppressed errors. They usually aren't real errors,
more like warnings for things that could be a problem, but are not. 

### Valgrind Errors

Your program links against some static libraries. Sometimes these libraries have memory leaks in them which you cannot do anything about.

**Origins:** Taken from http://courses.washington.edu/css342/zander/Notes/valgrindLeak authored by Carol Zander, some modifications by Yusuf Pisan

You always get 72,704 bytes of unreachable memory on `uw1-320-lab.uwb.edu`.  (Last checked on 2017-12-21 and the bug is present under `g++ (Ubuntu 5.4.0-6ubuntu1~16.04.4) 5.4.0 20160609`)

Here is the program and valgrind output showing the unreachable memory:
```C
#include <iostream>
using namespace std;

int main() {
   int* p = new int[5];
   delete [] p;
   return 0;
}
```

```
==14691== Memcheck, a memory error detector
==14691== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14691== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14691== Command: a.out
==14691==
==14691==
==14691== HEAP SUMMARY:
==14691==     in use at exit: 72,704 bytes in 1 blocks
==14691==   total heap usage: 2 allocs, 1 frees, 72,724 bytes allocated
==14691==
==14691== LEAK SUMMARY:
==14691==    definitely lost: 0 bytes in 0 blocks
==14691==    indirectly lost: 0 bytes in 0 blocks
==14691==      possibly lost: 0 bytes in 0 blocks
==14691==    still reachable: 72,704 bytes in 1 blocks
==14691==         suppressed: 0 bytes in 0 blocks
==14691== Rerun with --leak-check=full to see details of leaked memory
==14691==
==14691== For counts of detected and suppressed errors, rerun with: -v
==14691== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
