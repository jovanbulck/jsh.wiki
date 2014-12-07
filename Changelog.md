This page lists all changes made to the `jsh` source code since [the latest release](https://github.com/jovanbulck/jo-shell/releases/latest). On commiting changes to the `master` branch, this page should be updated.

## Changes to be included in the next release (now in `master`)

- Support for user defined coloring of the prompt: use `%f{color_name}` to turn on non-bold text foreground coloring, `%F{color_name}` for **bold**/bright foreground text coloring and `%b{color_name}` for background coloring
- support to show the current git branch (if any) in the prompt with `%g`

## Changes for release 1.2.0

`jsh` 1.2.0 introduces some awesome new features on the user interface side: ;-)

*  Major new feature: context-sensitive custom GNU **readline completion**:
  - built_ins, aliases and a number of predefined UNIX commands
  - some custom completion for some specific UNIX commands: `git, apt-get, make, jsh, ...`
* wrote a `dialog` based sh **installer shell script**, as discussed in issue #55 
* added a **jsh_logout file**, containing shell commands to be executed at logout of an interactive session
* a new `source` built_in to interpret a given file line per line
* fixed the ugly EOF (^D) exiting by outputting an extra newline iff EOF

This release also includes some work on the more technical side:

* **Makefile** enhancements:
   - now automatically builds a version string, containing info of the machine
   - auto-generate a man page with the filled in version number and data (using `sed`)
   - added a `make release` target for making releases with a release version string
   - various compile flags used by the installer
* `alias` bugfix allowing redefinition of an alias
* partially started the source code re-organizing into cohesive modules, as discussed in issue #46 

## Changes for release 1.1.1

* Format string vulnerability patch for the v1.1.0 release.

Details: applied a format string vulnerability patch to the parsestream functions; passing `printf` may introduce format string vulnerabilities; one should pass the helper function `printf_verbatim` instead

## Changes for release 1.1.0

* A minor improvement to the first stable jsh release: added a `--version` option to query the current version number.

## Changes for release 1.0.0

The first stable `jsh` release! An overview of the major features:

* `bash`-like shell grammar with support for:
  * logical expressions: `&& || ; ( ) # ""`
  * stream redirection: `< > >> 2> |`
  * commands with space delimited options: lookup using the `PATH` environment variable
  * alias substitution
  * a number of special shell `built_in` commands: `T F alias cd color debug exit history prompt shcat unalias`
* inputline editing and history using `GNU readline`
* persistent configuration using `~/.jshrc` configuration file
* `jsh` command line options
* compilation and installation of a `man` page using a Makefile
* tested on Linux (Arch, Ubuntu, Tinycore) and Mac OS X