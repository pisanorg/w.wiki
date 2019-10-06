# clang-tidy

## Instalation

You can install `clang-tidy` on your personal computer or use it in the CSS Linux Lab. 

- To install on your personal computer, follow the instructions from [C++ Style Tips](c-style-tips) page

- The old CSS Linux Lab (machines named `uw1-320-XX.uwb.edu`) already have `clang-tidy` (version 3.8.1) installed.

- For the new CSS Linux Lab (machines named `csslabX.uwb.edu`), you have to explicitly run it from the Software Collection environment. What this means is, after you log in to the `csslabX` server, you need to execute:

```bash
$  scl enable llvm-toolset-7.0 bash
```
Unfortunately, this command is difficult to remember and it has to be done **every time** you want to use `clang++` and `clang-tidy`. My simple solution is to add the following line to the bottom of my `.bash_profile` file on the new CSS Linux Lab machines to serve as a reminder each time I log in. Hint: `.bash_profile` gets executed for login shells, while `.bashrc` is executed for interactive non-login shells. If you put an `echo` command in `.bashrc`, it will interfere with `scp` and possibly other programs!


```bash
echo "============================================================"
echo "To use clang++ execute:  scl enable llvm-toolset-7.0 bash"
echo "============================================================"
```

The `clang-tidy` in the new CSS Linux Lab is version 7.0.1, so somewhat newer as well. 

## Running

Now that you have access to `.clang-tidy`, you can run it using

```bash
$ clang-tidy *.cpp -- -std=c++14
```

The above command will run `clang-tidy` with the default checks. To configure `clang-tidy` to enable or disable additional checks, we need to use `.clang-tidy` (that is dot clang tidy) file. More detailed explanation on on configuring `clang-tidy` is on the [C++ Style Tips](c-style-tips) page.

While we can write a `.clang-tidy` from scratch, it is probably easier to get an existing one and then modify it. We can make a copy of some starter code, such as 342 assignment-1, and use the `.clang-tidy` from there.

```bash
$ git clone https://github.com/pisan342/ass1-starter
```

The above command will create a directory named `ass1-starter` code with `.clang-tidy`, `simplecompile.sh` as well as other files which you can safely ignore unless you are doing the assignment.

Once you have copied the `.clang-tidy` to your own project directory, you can edit it (if needed). To run `clang-tidy` you can now use

```bash
$ clang-tidy *.cpp -- -std=c++14
```

and it should follow the configuration options from `.clang-tidy` file.

It is generally a good idea to document which checks you have disabled in the `README.md` file for your project. The [C++ Style Tips](c-style-tips) page has several examples. Reasons can go from "don't know any other way to do it" to "I like compact code, so I do not want readability-braces checks"

A copy of the `.clang-tidy` file from https://github.com/pisan342/ass1-starter is included below for convenience. Yes, it is a very very long line of disabling lots of checks!

The below configuration follows the [LLVM Coding Standards](http://llvm.org/docs/CodingStandards.html) where variables are `CamelCase` (e.g. `int NumberOfBooks;`). Other standards, such as [Google Style Guide](http://google.github.io/styleguide/) require variables to be in `snake_case` (e.g. `int number_of_books;`)

Life is too short to argue about style, so sticking to LLVM Style as it is one of the larger open source groups.

- For CSS 342, when students are first starting C++ programming, I recommend LLVM. It is a good starting point and we can be a bit more lenient in terms of style in 342.

- For CSS 343, when students are doing more advanced C++ programming, I recommend starting with LLVM and then modifying `.clang-tidy` as needed.

```
# Configuration options for clang-tidy
# CSS Linux machines, Sep 2019: LLVM version 3.8.1
#
# usage: clang-tidy *.cpp -- -std=c++14
#
#
---
# See https://clang.llvm.org/extra/clang-tidy/#using-clang-tidy for all possible checks
Checks: '*,-fuchsia-*,-cppcoreguidelines-pro-bounds-array-to-pointer-decay,-google-build-using-namespace,-readability-braces-around-statements,-hicpp-no-array-decay,-modernize-use-trailing-return-type,-hicpp-braces-around-statements,-cppcoreguidelines-pro-bounds-pointer-arithmetic,-llvm-header-guard,-google-global-names-in-headers,-cppcoreguidelines-special-member-functions,-hicpp-special-member-functions,-cppcoreguidelines-owning-memory'

HeaderFilterRegex: '.*'

# Based on LLVM style in https://llvm.org/docs/CodingStandards.html#the-low-level-issues
CheckOptions:
 - { key: readability-identifier-naming.ClassCase,           value: CamelCase  }
 - { key: readability-identifier-naming.StructCase,          value: CamelCase  }
 - { key: readability-identifier-naming.EnumCase,            value: CamelCase  }
 - { key: readability-identifier-naming.VariableCase,        value: CamelCase  }
 - { key: readability-identifier-naming.GlobalConstantCase,  value: UPPER_CASE }
 - { key: readability-identifier-naming.FunctionCase,        value: camelBack  }
 - { key: readability-identifier-naming.PublicMethodCase,    value: camelBack  }
 - { key: readability-identifier-naming.PrivateMethodCase,   value: camelBack  }
 - { key: readability-identifier-naming.PublicMemberCase,    value: CamelCase  } 
...
```