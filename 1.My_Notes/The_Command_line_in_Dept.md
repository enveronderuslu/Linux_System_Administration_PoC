
# Standard Streamsss
shell is a  program that  interprets the commands
$ .  # current directory
$ .. # parent directory
$ ls -l /gome/boss # "ls" is command, "-l" is option, "/home/boss" is argument
## Here Documents
```bash
$ cat > greeting.txt << EOF
> Hello from the terminal!
> EOF # EOF --> end of file
```

## Chaining commands
; The shell runs each command in turn, regardless of whether the previous one succeeded:
```bash 
ls;pwd;whoami
```
&& :

```bash 
$ cd /tmp && ls # the second command runs only if the first one succeeded
$ cd /nonexistent || echo "Could not change directory" # runs the second command only if the first one failed
```


```bash
$ ping -c1 localhost && echo "Host is up" || echo "Host is unreachable"
```

## Background execution; &
```bash
$ sleep 10 &
$ sleep 10 
```
## Command grouping; {}
```bash
$ { echo "System Report"; date; uptime; } > report.txt
```



## Subshell execution; () 
The commands are forgotten the moment they finish running. This is useful for isolating side effects like a cd – the directory change does not affect

$ (export NAME="Alice"; echo "Name is: $NAME")
> Name is: Alice
$ echo "Name is: $NAME"
> Name is:
# Shell environment variables
## Built-in variables
```bash
$ env ;  echo $SHELL ;  echo $USER; echo $HOME 
echo §PATH # tells shell which directories to search when type a command
```

## SETTING AND  UNSETTING VARIABLES
```BASH
GREETING="Hallo, AQ!"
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
> 7
```
## Brace expansion
```bash
~$ echo sp{in,an,ar}
spin span spar

~$ echo {1..5}
> 1 2 3 4 5 

$ mkdir report_{01..12}-reports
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

rwx 7=(111) 2 lik tabanda
r 4=(100)

sudo chown user:group path/to/file_or_directory

locate -b host ayni klasör ismi altindakileri tek sayar ismi 
$ locate -c host    $ locate -bc host
612                 386

```bash
$ find htdocs -name '*.html' -print0 | xargs -0 chmod a+r 
```
Finds all .html files under the htdocs and grants read (r) permissions to everyone (a).

-print0: Outputs the found file names separated by a null character (\0) instead of a newline to prevent issues with spaces or special characters.

xargs -0: Reads input separated by null (\0) characters and passes them as arguments to the next command.
chmod a+r: Adds read (+r) for all users (a = all) to each received file.
```bash
$ find /etc -iname "Host" # is not vase sensitive but "name"
$ find /etc -cmin -20 -ls # lists files modified  in the last 20 min with info
$ find /etc -user boss -ls
$ find  /etc -perm 777 ls
```

```bash
$ grep -i RooT /etc/passwd # i case insensitive
$ grep 'c.t' test.txt # arada E! karakter
>cat
$ grep 'c.*t' test.txt # '.*', herhangi bir karakterin sıfır veya daha fazla tekrarını ifade eder.
> ct
> cat
> cart
> can be a hungery cat

$ grep "root" test.txt 
> here  is the root group
$ grep "wheel" test.txt 
> here ist the wheel group
$ grep "wheel|root" test.txt # extended grep olmali
$ egrep "wheel|root" test.txt # grep -E "wheel|root" test.txt 
> here ist the wheel group
> here  is the root group
```

```bash
echo "this is $HOME"
> this is /home/sysadmin
$ echo 'this is $HOME'
> this is $HOME
$ echo this is \$HOME
> this is $HOME
```
A process is a running instance of a programm. Aprogtamm is a collection instructions
```bash
$ top # calistiktan sonra f tusuna bas ve space bar ile  sütun ekle/cikar
$ ps -u sysadmin # the  processes of  sysadmin
$ ps -ef # To see every process on the system using standard syntax. Z.b. ' ps -ef | grep "sleep" '
$ kill PID # terminatas the process
$ kill -l # "-l"	list the signal names. "-15" is dafault
$ kill -9 PID # kernel sevoyesinde kapatir. daha etkili
$ lscpu
$ lspci
$ lsusb
```

```bash
$ systemctl list-units --type=service --state=active # currently active services
$ journalctl -u ssh # logs related with ssh
$ journalctl -n 20 # last  20 logs
```


```bash
$ command 2> output.txt # error msgs to output file

$ tr 'a-z' 'A-Z' <  output.txt > UPPERoutput.txt

$ tr 'a-z' 'A-Z' < output.txt | sponge output.txt # !!! Bueada kendi üzerine yaziliyor

$ tr 'a-z' 'A-Z' < /home/boss/Desktop/output.txt > /tmp/output.tmp && mv /tmp/output.tmp /home/boss/Desktop/output.txt ## extra pakaet kurmadan overwrie istersen

PATH=$PATH:/path_that_will_be_appended
```
$ cat  $(cat deneme.txt)


$ ip route


$ curl -i --max-time 5 example.com  # gets  Headers

$ ip link show dev enp0s31f6

§ ip route get 1.1.1.1 # nu adrese  hitmek icin hangi kapidan geciliyor

$ getent hosts example.com 

$ sftp username@ip
sftp> get file_on_remote.txt
sftp> put file_om_local.txt

$ free -h
$ df -h
$ df -h ~ # "~" ayrintiya girmeden
$ python3 -m http.server 18080

suid = 4         set user id
sgid = 2         set group id
sticky bit = 1   

z.B.
4755 = SUID + 755
1777 = Sticky bit + 755

ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 93640 Dec  4 15:47 
sahibi root. fakat kullanici bu haliyle root gibi kendi pass - sadece kendi pass- degistirir. rwsr kisminda "s" var 

ls -ld /tmp
# drwxrwxrwt 15 root root ... /tmp

Çıktıdaki sondaki t harfi, sticky bitin aktif olduğunu gösterir. Kullanıcı A, /tmp içinde bir dosya oluşturursa Kullanıcı B bu dosyayı silemez; yalnızca Kullanıcı A, root veya dizin sahibi silebilir. 

getent passwd "$USER"
getent group sudo # Get entries from administrative database.

test line
