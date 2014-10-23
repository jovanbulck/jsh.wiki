This page lists all changes made to the `jsh` source code since [the latest release](https://github.com/jovanbulck/jo-shell/releases/latest). On commiting changes to the `master` branch, this page should be updated.

## Changes to be included in the next release

* `source` built_in
* `alias` bugfix allowing redefinition of an alias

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