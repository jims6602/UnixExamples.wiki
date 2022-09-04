## FILE SYSTEM
* ls — list items in current directory
```
$ ls
README.md
```

* ls -l — list items in current directory and show in long format to see perimissions, size, and modification date

```
$ ls -l
total 1
-rw-r--r-- 1 Cusey 197609 116 Sep  1 18:49 README.md
```

* ls -a — list all items in current directory, including hidden files

```
$ ls -a
.  ..  .git  README.md
```

* ls -F — list all items in current directory and show directories with a slash and executables with a star

* ls dir — list all items in directory dir

* cd dir — change directory to dir

```
$ cd /c/Users/john_/Desktop/Git/UnixExamples

$ pwd
/c/Users/john_/Desktop/Git/UnixExamples
```

* cd .. — go up one directory

```
$ pwd
/c/Users/john_/Desktop/Git/UnixExamples

$ cd ..

$ pwd
/c/Users/john_/Desktop/Git
```

* cd / — go to the root directory

* cd ~ — go to to your home directory

*  cd - — go to the last directory you were just in

* pwd — show present working directory
```
$ pwd
/c/Users/john_/Desktop/Git/UnixExamples
```

* mkdir dir — make directory dir

* rm file — remove file

* rm -r dir — remove directory dir recursively

```
$ ls
README.md  WorkSpace

$ rm -r WorkSpace

$ ls
README.md
```

* cp file1 file2 — copy file1 to file2

* cp -r dir1 dir2 — copy directory dir1 to dir2 recursively

* mv file1 file2 — move (rename) file1 to file2

* ln -s file link — create symbolic link to file

* touch file — create or update file

```
$ touch README.md

$ ls
README.md
```

* cat file — output the contents of file

* less file — view file with page navigation

* head file — output the first 10 lines of file

* tail file — output the last 10 lines of file

* vim file — edit file

* alias name 'command' — create an alias for a command

## SYSTEM
* shutdown — shut down machine

* reboot — restart machine

* date — show the current date and time
```
$ date
Mon, Sep  2, 2019  2:03:59 PM
```

* whoami — who you are logged in as
```
$ whoami
Cusey
```

* finger user — display information about user

* man command — show the manual for command

* df — show disk usage
```
$ df
Filesystem           1K-blocks      Used Available Use% Mounted on
C:/Program Files/Git 959686756 494768808 464917948  52% /
D:                    15703036     61444  15641592   1% /d
```

* du — show directory space usage

* free — show memory and swap usage

* whereis app — show possible locations of app

* which app — show which app will be run by default

## PROCESS MANAGEMENT
* ps — display your currently active processes

* top — display all running processes

* kill pid — kill process id pid

* kill -9 pid — force kill process id pid

## PERMISSIONS
* ls -l — list items in current directory and show permissions

* chmod ugo file — change permissions of file to ugo - u is the user's permissions, g is the group's permissions, and o is everyone else's permissions. The values of u, g, and o can be any number between 0 and 7.

<ul style="list-style-type:none;">
<li>7 — full permissions</li>

<li>6 — read and write only</li>

<li>5 — read and execute only</li>

<li>4 — read only</li>

<li>3 — write and execute only</li>

<li>2 — write only</li>

<li>1 — execute only</li>

<li>0 — no permissions</li>
</ul>

* chmod 600 file — you can read and write - good for files

* chmod 700 file — you can read, write, and execute - good for scripts

* chmod 644 file — you can read and write, and everyone else can only read - good for web pages

* chmod 755 file — you can read, write, and execute, and everyone else can read and execute - good for programs that you want to share

## NETWORKING
* wget file — download a file

* curl file — download a file

* scp user@host:file dir — secure copy a file from remote server to the dir directory on your machine

* scp file user@host:dir — secure copy a file from your machine to the dir directory on a remote server

* scp -r user@host:dir dir — secure copy the directory dir from remote server to the directory dir on your machine

* ssh user@host — connect to host as user

* ssh -p port user@host — connect to host on port as user

* ssh-copy-id user@host — add your key to host for user to enable a keyed or passwordless login

* ping host — ping host and output results

* whois domain — get information for domain

* dig domain — get DNS information for domain

* dig -x host — reverse lookup host

* lsof -i tcp:1337 — list all processes running on port 1337

## SEARCHING
* grep pattern files — search for pattern in files

* grep -r pattern dir — search recursively for pattern in dir

* grep -rn pattern dir — search recursively for pattern in dir and show the line number found

* grep -r pattern dir --include='*.ext — search recursively for pattern in dir and only search in files with .ext extension

* command | grep pattern — search for pattern in the output of command

* find file — find all instances of file in real system

* locate file — find all instances of file using indexed database built from the updatedb command. Much faster than find

* sed -i 's/day/night/g' file — find all occurrences of day in a file and replace them with night - s means substitude and g means global - sed also supports regular expressions

## COMPRESSION
* tar cf file.tar files — create a tar named file.tar containing files

* tar xf file.tar — extract the files from file.tar

* tar czf file.tar.gz files — create a tar with Gzip compression

* tar xzf file.tar.gz — extract a tar using Gzip

* gzip file — compresses file and renames it to file.gz

* gzip -d file.gz — decompresses file.gz back to file

## SHORTCUTS
* ctrl+a — move cursor to beginning of line

* ctrl+f — move cursor to end of line

* alt+f — move cursor forward 1 word

* alt+b — move cursor backward 1 word