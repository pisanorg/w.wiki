# C++ Style tips

Stroustrup and Sutter put together [cpp core guidelines](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines.html) which has good examples, but is a bit long (~500 pages).

[LLVM Coding Standards](http://llvm.org/docs/CodingStandards.html) are another good source of style. But, we need something that can be configured and can check different syles. That is where [clang-tidy](https://clang.llvm.org/extra/clang-tidy/) comes in. It incorporates all types of [checks](https://clang.llvm.org/extra/clang-tidy/checks/list.html) and can be fully customized.

You should ideally get your own copy of clang-tidy, but you can also use it on CSS Linux Labs. 

- On MacOs, install it by using
```
brew install llvm
ln -s "/usr/local/opt/llvm/bin/clang-format" "/usr/local/bin/clang-format"
ln -s "/usr/local/opt/llvm/bin/clang-tidy" "/usr/local/bin/clang-tidy"
```
- On AWS/Ubuntu, install it by using `sudo apt-get install clang-tidy`
- On Windows, install it by using installer from [follow the instructions in comments](https://intellij-support.jetbrains.com/hc/en-us/community/posts/206606735/comments/115000631284)

1. Check there are no warnings when you compile your program

`g++ -std=c++14 -Wall -Wextra *.cpp`

If you do not know what the different flags are, visit [gcc options](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) or if you are using clang as your compiler, visit [clang options](https://clang.llvm.org/docs/ClangCommandLineReference.html)

2. Run clang-tidy with **all** the checks enabled using `-checks="*"`. This will produce lots of warnings <br>
`clang-tidy *.cpp -checks="*" -- -std=c++14`

Some of these warnings are due to style or even possibly false positives, so you need to adjust clang-tidy settings to ignore some checks by listing them with a `-` before their names

`clang-tidy -header-filter=.* *.cpp -checks="*,-cppcoreguidelines-pro-bounds-array-to-pointer-decay,-google-build-using-namespace,-google-readability-braces-around-statements,-readability-braces-around-statements,-google-global-names-in-headers,-llvm-header-guard" -- -std=c++14`
<br>
- [-header-filter=.*](*https://clang.llvm.org/extra/clang-tidy/) Include warnings from headers matching the given regular expression
- [cppcoreguidelines-pro-bounds-array-to-pointer-decay](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines-pro-bounds-array-to-pointer-decay.html) - do not give warnings on assert
- [google-build-using-namespace](https://clang.llvm.org/extra/clang-tidy/checks/google-build-using-namespace.html) - for simplicity allow `using namespace std;` 
- [google-readability-braces-around-statements](https://clang.llvm.org/extra/clang-tidy/checks/readability-braces-around-statements.html) and readability-braces-around-statements - allow compact code without `{`
- [google-global-names-in-headers](https://clang.llvm.org/extra/clang-tidy/checks/google-global-names-in-headers.html) - for class code OK to have `using namespace std`
- [llvm-header-guard](https://clang.llvm.org/extra/clang-tidy/checks/llvm-header-guard.html) - llvm wants a very long header guard specifying the full directory, not needed


3. Since you do not want to type this long command line every time, you can either

- Put this in your `.clang-tidy` file <br>
```
# Configuration options for clang-tidy
# CSS Linux machines, Sep 2019: LLVM version 3.8.1
#
# usage: clang-tidy *.cpp -- -std=c++14
#
#
---
# See https://clang.llvm.org/extra/clang-tidy/#using-clang-tidy for all possible checks
Checks: '*,-fuchsia-*,-cppcoreguidelines-pro-bounds-array-to-pointer-decay,-google-build-using-namespace,-google-readability-braces-around-statements,-readability-braces-around-statements,-readability-braces-around-statements,-google-global-names-in-headers,-llvm-header-guard'

WarningsAsErrors:  '*'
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

- Or integrate it into your compilation script, such as [simple-compile.sh](simple-compile)

Different versions of clang-tidy have, as expected, different options. The above version works for CSS Linux Lab with LLVM version 3.8.1. The below version works on my own Mac with LLVM version 9.0.0
```
# Configuration options for clang-tidy
# Mac LLVM version 9.0.0
#
# usage: clang-tidy *.cpp -- -std=c++14
#
#
---
# See https://clang.llvm.org/extra/clang-tidy/#using-clang-tidy for all possible checks
Checks: '
        *,
        -fuchsia-*,
        -cppcoreguidelines-pro-bounds-array-to-pointer-decay,
        -google-build-using-namespace,-google-readability-braces-around-statements,
        -readability-braces-around-statements,
        -hicpp-braces-around-statements,
        -hicpp-no-array-decay,
        -modernize-use-trailing-return-type,
        -cppcoreguidelines-pro-bounds-constant-array-index,
        -google-global-names-in-headers,
'

WarningsAsErrors:  '*'
HeaderFilterRegex: '.*'

# Based on LLVM style in https://llvm.org/docs/CodingStandards.html#the-low-level-issues
# https://llvm.org/docs/Proposals/VariableNames.html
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
# Added 2019-09-25
 - { key: readability-identifier-naming.ParameterCase,       value: CamelCase  }
...

# -hicpp-braces-around-statements - make code compact
# -hicpp-no-array-decay - no warnings on assert
# -modernize-use-trailing-return-type - not ready yet for 'auto func() -> int' format
# -cppcoreguidelines-pro-bounds-constant-array-index - ok to use index, do nto want gsl::at yet
# -google-global-names-in-headers - ok to have `using namespace std`

```

4. `clang-tidy` can also **fix** your code if you include the `-fix` in the command line. You should make a copy before you let `clang-tidy` modify your files. See [this page](https://sarcasm.github.io/notes/dev/clang-tidy.html) for extra configuration details.

