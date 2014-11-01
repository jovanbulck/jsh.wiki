*work in progress* This page lists some coding guidelines to keep the `jsh` code readable, uniform and clean. Note not all of `jsh`'s current code base confirms to these guidelines. In future, this should be the case however. Therefore all code in pull requests should confirm to these guidelines.

## General layout guidelines
* Don't use tabs, use 4 spaces instead (set your texteditor to insert spaces instead of tabs)
* Line length shouldn't exceed column 90 - 95 (e.g. `gedit` can be configured to show a right margin)
* all code files should start with the GPL copyright notice, see e.g. `jsh.c`

## C coding guidelines
* All code should be ANSI C compatible and compile without warnings with `gcc`
* The use of `libc` functions should be as much as possible POSIX compatible.
* Pay great attention to software security: buffer overflows, overreads, format string vulnerabilies, malloc leaks, ...
* Function defintions are formated as follows: `return_type function_name(arg_type1, arg_type2, ...);`
* 'Public' function defintions go into C header files.
* 'Private' helper function defintions are listed at the start of the C file.
* Put generic helper function definitions that can be re-used accross the code base, in `jsh-common.h`
* All functions should have doc. Write something as:
```c
 /*
  * function_name: short description, potentially mentioning @param(arg_name)
  * @arg arg_name         : info on the first argument
  * @arg longer_arg_name  : info on the second argument
  * @return: info on the returned value, if any
  * @note: additional info, if any
  */
  return_type function_name(arg_type1 arg_name, arg_type2 longer_arg_name)
```
* `if then else` and related syntax is formatted as follows:
```c
    if (condition)
        single_line_cmd;

    if (condition) {
        if_branch_cmds;
        on_multiple_lines;
    } else {
        else_cmds;
        multi_line;
    }
```
* Function calls are formatted as follows: `int a = call_a_function(some_param);`
* Choose wisely between `for` and `while` loops: keep readability, elegance and compactness in mind.
* Whenever possible, choose the `bool` datatype defined in `stdbool.h` over integers
* Don't use magic numbers; use `#define KEY value` instead.
* Multiline macro's should always go into a `do { .. } while(false)` loop: see e.g. [this rationale](http://stackoverflow.com/questions/154136/do-while-and-if-else-statements-in-c-c-macros)