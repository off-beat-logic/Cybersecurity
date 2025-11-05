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


