## Sample ~/.jsh_login file

Note this file is *verbatim* printed. Don't include shell commands to be executed here, but in `~/.jshrc` instead.

```

hello world! This is the proof of concept jo-shell
                       _                      __           __ __
                      (_)____          _____ / /_   ___   / // /
                     / // __ \ ______ / ___// __ \ / _ \ / // / 
                    / // /_/ //_____/(__  )/ / / //  __// // /  
                 __/ / \____/       /____//_/ /_/ \___//_//_/   
                /___/                                           

```
## Sample ~/.jshrc file
```
# This example file is part of jsh (jo-shell): A basic UNIX shell implementation in C
#
# ~/.jshrc : file containing jsh-shell commands executed by jsh on startup of an interactive
#   sesssion. This (example) file defines a custom prompt and loads some aliases.

################ 1. define a custom prompt ################

prompt "%u@%h[%s]::%d$ " 25     # user@hostname[exit_status]::pwd$ with max_pwd_length 25

################ 2. define some alias key value pairs ################
# SYNTAX:       alias key "a value with spaces"
# ALT SYNTAX:   alias key value\ escape\ if\ needed

alias ls        "ls --color=auto"       # (normal syntax example)
alias ll        ls\ -lh                 # (alt syntax example)
alias clr       clear                   # (non-space-value example)
alias grep      "grep --color=auto -i"
alias q         exit
alias h         "cat ~/.jsh_history"
alias test      "echo \"this is a \\\backslash\"; echo jo&&    pwd"

alias data      "cd /media/DATA/"
alias cs        "cd /media/DATA/Documenten/KUL/CW"
alias c         "cd /media/DATA/Documenten/Programming/C"
alias jshell    "cd /media/DATA/Documenten/Programming/C/shell/jo-shell"
alias thesis    "cd /media/DATA/Documenten/KUL/CW/2eFase/thesis/thesis"

################ 3. Some more examples/ideas ################

# color on
# debug off

# echo "Hi from the rc_file" # note you can use ~/.jsh_login for printing welcome messages

# source some/file/path      # e.g. an external alias_file
# source ~/.jsh_logout       # as an example of a file mixing print and other shell commands

# echo -n "welcome to jsh version "
# jsh --version
```

## Sample ~/.jsh_logout file
```
# This example file is part of jsh (jo-shell): A basic UNIX shell implementation in C
#
# ~/.jsh_logout: a file containing jsh-shell commands executed by jsh when exiting
#   an interactive sesssion. This (example) file clears the screen, prints a blue ascii art
#   GNU and right to it the pid of the exited jsh and the number of history entries appended.
#
#     ,= ,-_-. =.
#    ((_/)o o(\_))          <- this is the GNU ascii art, taken from
#     `-'(. .)`-'           https://www.gnu.org/graphics/gnu-ascii2.html
#         \_/

################ 1. clear the terminal screen ################
clear

################ 2. print GNU ascii art and jsh-info ################
# NOTE: backspaces has to be '\\' escaped

printf "\\033[1;34m"        # toggle ascii art color (blue)
printf "  ,= ,-_-. =.\\n"
printf " ((_/)o o(\\_))"

printf "\\033[0m"           # toggle message color (normal)
printf "\\t############### jsh with pid "; pidof -s jsh | tr -d '\\n'
printf " exited ###############\\n"

printf "\\033[1;34m"        # restore ascii art color (blue)
printf "  `-'(. .)`-'"

printf "\\033[0m"           # toggle message color (normal)
printf "\\t############### added "; history --nb-entries | tr -d '\\n'
printf " history entries  ###############\\n"

printf "\\033[1;34m"        # restore ascii art color (blue)
printf "      \\_/\\n"
printf "\\033[0m"           # restore normal color

################ 3. Some more examples/ideas ################

# cat       # the shell won't exit till the user types ^D
# read      # (future) shell built_in that reads a single line from the user
# sl        # steam locomotive before exiting
```
