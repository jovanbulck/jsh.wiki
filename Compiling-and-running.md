This page documents the `jsh` build process. Note you can [download](https://github.com/jovanbulck/jo-shell/releases/latest) pre-built binaries for all official `jsh` releases. Building `jsh` yourself should work fine too. `jsh` has been written with portability in mind. It should run on any POSIX compliant OS. We successfully compiled the shell for various platforms, including Linux (Arch, Ubuntu, TinyCore, Fedora), Mac OS X and BSD UNIX (FreeBSD).

This page provides a step-by-step guide for compiling `jsh` If you run into problems compiling `jsh` for your platform, [let us know](https://github.com/jovanbulck/jo-shell/issues). If you tested `jsh` for another platform, feel free to edit/enhance the the platform dependent instructions below.

# General building steps
This section lists the general platform-independent steps to build `jsh` yourself.

1. Clone this repository and change the directory:

    ```sh
    $ git clone git@github.com:jovanbulck/jo-shell.git
    $ cd jo-shell
    ```
2. Resolve the dependencies: see the [next sections](#dependencies) for platform-dependent instructions and dependencies.
3. Build a `jsh` binary in the current directory. Either:
 * Execute the Makefile with `make`. If desired, install a `jsh` binary in `/usr/local/bin/` and `man` page in `/usr/local/share/man/man1/` using the `install` target:

    ```sh
    $ make
    $ sudo make install
    ```

 * Alternatively, use the graphical `dialog` based installer that walks you through the installation procedure, offering you various ways of tweaking your `jsh` installation:

    ```sh
    $ ./installer.sh
    ```
3. Done! You should now have a working binary of `jsh`. Execute with `./jsh`.

Note that debugging output is turned on by default in non-release non-install developer builds. To disable it, do one of the following:

 * type `debug off`
 * run `./jsh` with the `--nodebug` option
 * compile with debugging off: `$ make EXTRA_CFLAGS=-DNODEBUG`
 * include the line "`debug off`" in `~/.jshrc`

# <a name="dependencies"></a> Dependencies overview

The following table lists the dependencies needed to succesfully build `jsh`:

| Dependency | Rationale | Where to get it|
|------------|-----------|--------------|
| [GNU Readline](http://cnswww.cns.cwru.edu/php/chet/readline/rltop.html) | `jsh` uses the `readline` library for user input line editing, autocompletion and command history. | The following section lists platform specific info to resolve the `libreadline` dependency. |
| [GNU Make](https://www.gnu.org/software/make/) | The `Makefile` uses some GNU Make specific features. | Most operating systems provide `make` in the standard package manager. Note BSD provides its own (incompatible) version of `make`. See below. |
| [dialog](http://linux.die.net/man/1/dialog) | The `dialog` utility displays in-terminal dialog boxes. It is only needed if you want to use the [installer shell script](https://github.com/jovanbulck/jo-shell/blob/master/installer.sh). | Normally it is pre-installed on a Linux / BSD system, if not check your standard package manager. Note that Mac OS X doesn't provide the tool as far as we know. |
| basic UNIX utilities: `install`, `uname`, `date`, `sed` | Theses utilites are used by the `Makefile` during the build process | Getting these utilites should be no problem, as they are widely available and installed on any basic UNIX system. |

# Platform dependent instructions
This section lists all platform-dependent instruction for the `jsh` build process. Feel free to edit if you want to add/enhance instructions.

## Linux
### ArchLinux
Install the necessary packages:
```sh
$ sudo pacman -S --needed base-devel readline
```
### Ubuntu
Install the necessary packages:
```sh
$ sudo apt-get install build-essential libreadline6-dev
```
### Tiny Core Linux
Currently, the provided binaries fail to run for Tiny Core Linux. You have to compile it yourself. Install the necessary packages:
```sh
$ tce-load -wi git ncurses compiletc readline-dev
```
###Fedora
Install the necessary packages:
```sh
sudo yum update
sudo yum install git gcc readline-devel.i686
```

For the dialog dependency install:

```sh
sudo yum install dialog-devel.i686
```

## BSD UNIX

### FreeBSD 10.0
1. Install `gmake` (GNU make) and `gcc` packages with `pkg install`
2. Readline should work now; if not try installing `readline` and/or `bash`
3. always use `gmake` instead of `make`
4. Change the line "CC = gcc" to "CC = gcc48" in the Makefile

## Mac OS X
1. Install command line developing tools (`gcc`, `make`, ...):
  * option 1: install Xcode via the Mac App store
  * option 2: only install the command line tools, using [this github project](https://github.com/kennethreitz/osx-gcc-installer)

2. Point to right readline library:
  * Install newest readline library via Homebrew or Macports:

    `$ brew install readline`

  * Make sure there's a symbolic link in `/usr/local/lib` to the `homebrew` installation lib directory. If not add one manually:

    ```bash
    $ ln -s /usr/local/lib/readline /usr/local/Cellar/readline/VERSION_NUMBER/lib/readline
    ```

   * Alternatively, change the relevant line in the `Makefile` using -L to specify the homebrew installation lib directory instead of `/usr/local/lib`:

    ```make
    ifeq ($(UNAME_S), Darwin)
        # link explicitely with readline library folder
        # for Mac OS X (installed with homebrew)
        LINK = $(LN) -L/usr/local/Cellar/readline/VERSION_NUMBER/lib/readline
    ```

3. Compile with the `make` command
