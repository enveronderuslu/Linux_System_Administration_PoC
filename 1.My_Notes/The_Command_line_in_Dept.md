# Standard Streams

## Here Documents
```bash
cat > greeting.txt << EOF
> Hello from the terminal!
> EOF # EOF --> end of file
```

## Chaining commands
; The shell runs each command in turn, regardless of whether the previous one succeeded:
```bash 
ls; pwd; whoami
```
&& the second command runs only if the first one succeeded:

```bash 
cd /tmp && ls
snap-private-tmp  systemd-private-[...]
```
|| runs the second command only if the first one failed:
```bash 
cd /nonexistent || echo "Could not change directory"
```

```bash
ping -c1 localhost && echo "Host is up" || echo "Host is unreachable"
```

## Background execution; &
```bash
sleep 10 &
sleep 10 
```
## Command grouping; {}

{ echo "System Report"; date; uptime; } > report.txt


## Subshell execution; () 
Run commands in a subshell, where the commands are forgotten the moment they finish running. This is useful for isolating side effects like a cd – the directory change does not affect

(export NAME="Alice"; echo "Name is: $NAME")
echo "Name is: $NAME"

# Shell environment variables
## Built-in variables
```bash
env ;  echo $SHELL ;  echo $USER; echo $HOME 

echo §PATH # It tells the shell which directories to search when we type a command name:
```

## SETTING AND  UNSETTING VARIABLES
```BASH
GREETING="Hello, world!"
echo $GREETING
unset GREETING
```

## Exporting  Variables
```bash
$ MY_VAR="hello"
$ bash -c 'echo $MY_VAR'
$ export MY_VAR="hello"
$ bash -c 'echo $MY_VAR'
hello
```

`echo $?` – the exit status of the last command. 0 means success; any non-zero value means something went wrong.

`echo $$` – the Process ID (PID) of the current shell.

```bash
$ echo ~
/home/ubuntu
```

## Command substitution

Command substitution lets us use the output of a command as part of another command. $(...):
```bash
~$ echo "Today is $(date)"
Today is Fri Apr 24 10:00:00 BST 2026
$ echo $((2+5))
7
```
## Brace expansion
```bash
~$ echo sp{in,an,ar}
spin span spar

~$ echo {1..5}
1 2 3 4 5 

$ mkdir {01..12}-reports
~$ ls
01-reports  02-reports  03-reports  04-reports  
$ rm -r {01..12}-reports
~$ ls
```

apt list --upgradable


$ apt show ipcalc # inspects the description and summary details of package

$ sudo apt install apache2 --no-install-recommends

$ sudo apt remove apache2

$ dpkg --listfiles apache2

$ sudo apt remove --purge apache2

$
$


ls -li # geves the inode nembers of files

id (id user) gives the group info of current  user (given user name)

gid  shows the primary group

groups  # ait oldugu gruplari verir






