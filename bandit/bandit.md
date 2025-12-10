# Bandit - OverTheWire WriteUp

### Level 0
* Password of Level 0: bandit0 (Given in the level description)
* Command: ``ssh bandit0@bandit.labs.overthewire.org -p 2220``
* This level is about using the ssh (Secure Shell - OpenSSH remote login client)- a program for logging into a remote machine and execute commands on them.
* This level provides us with a host into which we are expected to login as bandit0 in port 2220, using the password bandit0.
* Command format: ``ssh user@hostname -p port``

### Level 0 -> Level 1
* Password of Level 1: ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If
* Command: ``cat readme``
* This level consists of a file named readme, in which the password for the next level is saved.
* To view the password use the ``cat [FILE]`` command. The password gets printed on the terminal.

### Level 1 -> Level 2
* Password of Level 2: 263JGJPfgU6LtdEvgfWU1XP5yac29mFx
* Command: ``cat ./-`` or ``cat < -``
* This level consists of a file with - as its name. ``cat -`` will not give the content inside as - gets interpreted as a flag for option (like -p for port), hence the command ends up waiting for inputting an option. 
* The solution here is to specify the path by executing cat as ``cat ./[FILE]``.
* Alternatively, you could direct the content in - to the standard output by using ``cat < [FILE]``.

### Level 2-> Level 3
* Password of Level 3: MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx
* Command: ``cat ./"--spaces in this filename--"`` or ``cat < "--spaces in this filename--"``
* This level consists of a file with spaces as well as multiple hyphens. For the cat command to interpret it correctly, the filename should be wrapped inside "". Hence the command is of the format ``cat ./"[FILE]"`` or ``cat < "[FILE]"``.

### Level 3 -> Level 4
* Password of Level 4: 2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ
* Commands: 
	* ``ls`` : To list the contents
	* ``cd inhere``: To change directory to inhere
	* ``ls -a``: To show all files and folders including the hidden ones
	* ``cat ...Hiding-From-You``: To get the password
* This level is about how to view hidden files. The command is ``ls -a``, which shows all the contents inside the current directory.

### Level 4 -> Level 5
* Password of Level 5: 4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw
* Commands:
	* ``ls``: To list the contents
	* ``cd inhere``: To change directory to inhere
	* ``ls``: To see the contents again
	* ``find . -type f -exec file {} + | grep "text"``: To get the password
* The level asks us to find the password which is stored in the only **human-readable** file in the inhere directory.
* If a file is human readable, it is a text file. Therefore, ``find . -type f -exec file {} + | grep "text"`` implies:
	* ``find .``: In the current directory, find,
	* ``-type f``: Only consider regular files,
	* ``-exec file {} +``: Execute the ``file`` command on all files at once (substitutes one or more filenames inside ``{}``,  and ``+`` includes a batch of files at a time)
	* ``grep "text"``: Print the file name that has file type as text

### Level 5 -> Level 6
* Password of Level 6: HWasnPhtq9AVKe0dmk45nxy20cvUa6EG
* Commands:
	* ``find . -type f -size 1033c -exec file {} + ! -executable``: Find the file as per given conditions
	* ``cat ./inhere/maybehere07/.file2``: To get password
* This level gives us some conditions about the file that contains the password. Hence, we use the following:
	* ``find . -type f -exec file {} +``: To check human readable files
	* ``-size 1033c``: To check files of size 1033 bytes
	* ``! -executable``: To check files that are non executable 
* We write ``-size 1033c`` before ``-exec file {} +`` as the ``file`` command is a repeating action, and ``! -executable`` in the last as it contains a negation symbol in the front and we don't want that to affect the whole command.

### Level 6 -> Level 7
* Password of Level 7: morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj
* Commands:
	* ``find / -user bandit7 -group bandit6 -size 33c 2>/dev/null``: Fetches the password file
	* ``cat /var/lib/dpkg/info/bandit7.password``: Gives the password
* This level introduces us to file ownership, and printing desired output in a graceful manner. ``2>/dev/null`` 2 stands for stderr, /dev/null is a special virtual device file in Linux that acts like a black hole. This means that all the error messages are directed to this virtual device, instead of the console. 
* ``find /`` searches everywhere.

### Level 7 -> Level 8
* Password of Level 8: dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc
* Command: ``cat data.txt | grep "millionth"`` or ``grep "millionth" data.txt``
* ``grep [PATTERN] [FILE]`` is used to search for a pattern in the given file. 

### Level 8 -> Level 9
* Password of Level 9: 4CKMh1JI91bUIZZPXDqGanal4xvAg0JM
* Command: ``sort data.txt | uniq -u``
* We know that the password of level 9 occurs only once in data.txt file, which implies there are many repeated lines in it.
* So, we use ``uniq`` to omit repeated lines along with ``-u`` flag to print the unique line. However, ``uniq`` expects repeating lines to be next to each other, hence the data must be sorted first. Hence we pipe the command ``sort data.txt`` along with ``uniq -u`` to get the password.

### Level 9 -> Level 10
* Password of Level 10: FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey
* Command: ``strings data.txt | grep "====="``
* The password is said to be a human readable *string* preceded by '=' characters. ``grep`` alone does not work as data.txt contains binary data which is not printable.
* To print the printable characters of a file, we use ``strings [FILE]``. Since the password is preceded by  several '=' characters, we pipe in ``grep "====="``.

### Level 10 -> Level 11
* Password of Level 11: dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr
* Command: ``base64 -d data.txt``
* The password is said to be base64 encoded. So, we use ``base64 -d [FILE]`` to decode the file contents.

### Level 11 -> Level 12
* Password of Level 12: 7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4
* Command: ``cat data.txt | tr [A-Za-z] [N-ZA-Mn-za-m]``
* The password is rotated by 13 positions so to translate it to we use ``tr [STRING1] [STRING2]`` where ``[STRING1]`` is the string we want to translate from, to ``[STRING2]``.

### Level 12 -> Level 13
* Password of Level 13: FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn
* Commands:
	* ``xxd -r data.txt > output``: To revert hexdump and store to a file
	* ``file output``: To find the type of file
	* ``mv output output.<ext>``: Rename the file as per file type so as to use the correct tool to unzip
	* ``gunzip [FILE].gz/ bunzip [FILE].bz / tar --extract -f [FILE].tar``: Unzip as per the extension
	* Repeat the above processes until you see ASCII text
	
### Level 13 -> Level 14
* Password of Level 14: MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS (We don't get the password here)
* Commands:
	* ``ls``: To view contents of that directory
	* ``cat sshkey.private``: To print the content of sshkey.private onto the terminal
	* Copy the contents and ``exit``
	* Create a file ``nano sshkey.private`` and paste the contents
	* ``chmod 700 sshkey.private``: To give read, write and execute permissions only for the user bandit14
	* ``ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220``: To login to bandit14
	* ``cat /etc/bandit_pass/bandit14``: To print the password onto the terminal
	
### Level 14 -> Level 15
* Password of Level 15: 8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo
* Command: ``telnet -a localhost 30000``
* The telnet command is used to communicate with another host using the TELNET  protocol.
* General format is ``telnet [options ...] [host [port]]``.
* ``-a`` option is used to attempt automatic login.
* When the command is entered, telnet tries to connect to the localhost on port 30000. Once connected, we can submit the current level's password and obtain the password for the next level.

### Level 15 -> Level 16
* Password of Level 16: kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
* Command: ``openssl s_client -connect localhost:30001``
* This command implements a generic SSL/TLS client which connects to a remote host using SSL/TLS.
* General format: ``openssl s_client -connect host:port``

### Level 16 -> Level 17
* Password of Level 17: EReVavePLFHtFlFsjn3hyzMlvSuSAcRD (We don't get the password here)
* Commands:
	* ``nmap -sV -p 31000-32000 localhost``: Scans for open ports in the range 31000 to 32000, and give their service/version info
	* ``openssl s_client -connect localhost:31790 -ign_eof``: Gives the Private RSA key of the next level, save this key as done for Level 13.
* ``-sV`` detects service/version info
* ``-p port1-port2``: scans ports from port1 to port2
* ``-ign_eof``: Inhibit  shutting down the connection when end of file is reached in the input

### Level 17 -> Level 18
* Password of Level 18: x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
* Command: ``diff passwords.new passwords.old``
* ``diff`` compare files line by line.
* ``diff FILE1 FILE2`` outputs the lines that are different in FILE1 and FILE2.
* ``<`` lines from FILE1
* ``>`` lines from FILE2

### Level 18 -> Level 19
* Password of Level 19: cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8
* Commands:
	* ``ssh bandit18@bandit.labs.overthewire.org -p 2220 ls``
	* ``ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme``
* When we try to login normally, we get kicked out instantly. To avoid this we pass the required commands along with the SSH command.
* SSH allows remote execution of commands by adding commands after the SSH command.


