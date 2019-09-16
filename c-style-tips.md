# C++ Style tips

The [Clang project](https://clang.llvm.org/) provides a language front-end and tooling infrastructure for languages in the C language family. (clang-tidy)[https://clang.llvm.org/extra/clang-tidy/] is a clang-based C++ “linter” tool. Its purpose is to provide an extensible framework for diagnosing and fixing typical programming errors.

Reading through and remembering all of the [clang tidy checks](https://clang.llvm.org/extra/clang-tidy/checks/list.html) is impossible, so here are some important ones.

1. Check there are no warnings when you compile your program

`g++ -std=c++14 -Wall -Wextra *.cpp`

2. Run clang-tidy with **all** the checks enabled using `-checks="*"`. This will produce lots of warnings <br>
`clang-tidy *.cpp -checks="*" -- -std=c++14`

Some of these warnings are due to style or even possibly false positives, so you need to adjust clang-tidy settings to ignore some checks by listing them with a `-` before their names

`clang-tidy *.cpp -checks="*,-cppcoreguidelines-pro-bounds-array-to-pointer-decay,-google-build-using-namespace,-google-readability-braces-around-statements,-readability-braces-around-statements" -- -std=c++14`
<br>
- [cppcoreguidelines-pro-bounds-array-to-pointer-decay](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines-pro-bounds-array-to-pointer-decay.html) - do not give warnings on assert
- [google-build-using-namespace](https://clang.llvm.org/extra/clang-tidy/checks/google-build-using-namespace.html) - for simplicity allow `using namespace std;` 
- [google-readability-braces-around-statements](https://clang.llvm.org/extra/clang-tidy/checks/readability-braces-around-statements.html) and readability-braces-around-statements - allow compact code without `{`


3. Since you do not want to type this long command line every time, you can either

- Put this in your `.clang-tidy` file <br>
`Checks:          '*,-cppcoreguidelines-pro-bounds-array-to-pointer-decay,-google-build-using-namespace,-google-readability-braces-around-statements,-readability-braces-around-statements' `

- Or integrate it into your compilation script, such as [simple-compile.sh](simple-compile)