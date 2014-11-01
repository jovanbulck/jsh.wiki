This page lists an online txt version of the latest `man jsh`:

```man
JSH(1)				 jsh man page				JSH(1)

NAME
       jsh (jo-shell) - A basic UNIX shell implementation in C

SYNOPSIS
       jsh [options]

DESCRIPTION
       jsh  is	a UNIX command interpreter (shell) that executes commands read
       from the standard input or from a file. jsh implements a subset of  the
       sh language grammar and is intended to be POSIX-conformant.

       jsh is written 'just for fun' and is not intented to be a full competi-
       tor to advanced UNIX shells such as bash and zsh. jsh is free  software
       and   you   are	 welcome   to	collaborate   on   the	 github   page
       (https://github.com/jovanbulck/jo-shell) or to redistribute  jsh  under
       the conditions of the GNU General Public License.

OPTIONS
       jsh supports any combination of the following options:

       -h, --help
	      display an informative help message and exit

       -d, --debug
	      turn printing of debug messages on

       -n, --nodebug
	      turn printing of debug messages off

       -c, --color
	      turn coloring of jsh output messages on

       -o, --nocolor
	      turn coloring of jsh output messages off

       -d, --norc
	      disable autoloading of the ~/.jshrc file

       -l, --license
	      display licence information and exit

       -v, --version
	      display version information and exit

FILES
       ~/.jshrc
	      file containing commands to be executed at login (note using the
	      source builtin, one can include any other file to  be  processed
	      at startup)

       ~/.jsh_login
	      file  containing	a text message verbatim printed at login of an
	      interactive session

       ~/.jsh_logout
	      file containing commands to be executed at logout of an interac-
	      tive session

       ~/.jsh_history
	      file  containing	the  command  history auto loaded and saved at
	      login/logout

THE JSH WIKI
       jsh has a wiki (https://github.com/jovanbulck/jo-shell/wiki) where  you
       can find up-to-date information and installation instructions for vari-
       ous platforms.

BUGS REPORTS
       If you find a bug or vulnerability in jsh, you should report it on  the
       github	page  (https://github.com/jovanbulck/jo-shell/issues).	Please
       include the output of jsh --version in all bug reports.

KNOWN BUGS
       jsh only supports a small subset of the sh  language  grammar  and  its
       interpretation  can  sometimes  be ambiguous. You're welcome to propose
       better interpretations on the github page, linked above.

       Single quotes (') and backticks (`) are not (yet)  interpreted  by  the
       jsh shell.

       Environment  variables  are  not yet implemented. This will be added in
       future releases.

       Job control is not yet implemented; pressing ^Z will  suspend  the  jsh
       shell. Background jobs will be implemented in future releases.

DISCLAIMER
       jsh is not a master thesis.

       jsh can be time-consuming and school-distracting.

       Any resemblance of jsh to actual persons is purely coincidental.

AUTHOR
       jsh  was  orginally written by Jo Van Bulck <jo.vanbulck@student.kuleu-
       ven.be>. For additional contributors, use git shortlog -sn on  the  jo-
       shell.git repository.

LICENSE
       jsh  is	free  software,  licensed under the GNU General Public License
       (https://gnu.org/licenses/gpl.html). Try jsh --license for more	infor-
       mation.

SEE ALSO
       sh(1), bash(1), readline(1).

jsh post 1.1.0			     01 nov 2014				JSH(1)
```