# Overview
- Bash (Bourne again shell) is the most common unix shell these days
- before there were open source unix kernels, commercial unixes (System 5, HPUX, Solaris) came with different shells installed ( C shell, Bourne shell, sh)
- since these shells were not open source they could not be ported to linux/BSD initially so coders created free versions which have taken over

# Environment variables
- both windows and UNIX have environment variables
  - for example PATH is defines the directories the shell will search for executables
    - it usually includes /bin; /sbin/; /usr/bin
- printenv and setenv can be used to set environment variables but these are not permanent
- to update an env var permanently you need to edit a file (ie .bashrc)
- variables are delimited using a $ ie $PATH or ${PATH}
  - echo $PATH

# Unix Commands
One on the ideas behind unix is to create small executables that do a single thing, so there are a LOT of text based commands.  Here are some common ones:
- echo: print to the screen# # 
- ls: list the files in the current directory
- pwd: print current directory
- cd: change directory
- cp: copy file to another file or into a directory
   - cp -r: used to copy a directory (-r = recursive)
- chmod: change permissions on a file or dir
- groups: show the groups for the current user
- whoami: who am i logged in as?
- rm: delete a file (no trash bin! its gone!) 
- man: Display the help docs for the given command ie "man ls"
  - also: ls --help
- printenv: printout the current environment vars
- grep: search for text in a file 
- dmesg: print out kernel messages (might be linux specific)
- ssh : remote login to another unix system
- sftp/scp : secure file transfer / secure copy : copy files to remote unix system
- ps : show running processes (ps -ef)
- top : show running processes
- kill : kill a running process using the process number
- control c : cancel the process running in the terminal
- control z: freeze/suspend the process running in the terminal
- fg/bg : change a running process to run the foreground or background
- df: show free disk space
- du: show used disk space
- tail : print the last few lines of a file
- mount : show mounted devices; mount new device
- which: show the full path on the disk for a given executable
- cat: dump a file to the screen
- more : same as cat, but press space to page the file

# Files
- Hierarchy
  - unlike windows, UNIX has a "root" node.  The very top of the filesystem is /
    - this is why 'rm -rf /' is a very bad command
  - hard disks, usb drives and other devices are mounted in a directory
    - for example you might create a /windows directory in which you can mount a windows partition
- "Hidden" files and dirs
  - files and dirs that begin with a "." are considered hidden, so to see them with ls you need the -a option
- Permissions
  - unix is a multi user system
  - multiple people can be logged on at the same time
  - to control who has access to files permissions and group membership is used
    - chmod: change the permissions on a file
    - groups: show which groups i belong to

# scripts
- Have you heard the term "script kiddie"?  It is a derogatory term that refers to hackers who download malware and "just run the scripts" without really understanding the underlying code
- a script is a text file with commands in it
  - it is interpreted (ie not compiled)
  - the interpreter is the program that reads the script and performs the operations contained in the script
  - most scripts these days are bash scripts but any interpreter can be used
- often for neatness scripts will made executable so they can run like a regular program
  - in order for this to work, the first line of the script must specify the interpreter:
    - #!/bin/bash
  - in many scripting languages the # is a comment and will not cause anything to be executed
  - chmod +x sciptfilename

# File redirection 
  - send the output of a command to a file: ls > file.txt
    - add more lines to a file: date >> file.txt
  - send the content of a file into a command: grep "txt" < file.txt
    - can also use cat command to dump a file to the terminal or a command
    - merge file1 and file2: cat file1 file2 > file3 
  

# Piping
  - you can chain commands together to complete a complex task using the |
  - cat /var/log/messages | grep -i NetworkManager | more

***
  
# Homework
- create a directory for this lesson
  - mkdir lesson3
  - cd lesson3
- create a first script.  Use the nano text editor to create a script called Hello
  - nano Hello
  - inside the text editor add: echo "Hello World"
  - save
  - use ls and cat commands to verify the file exists now
- run the script manually specifying the interpreter to use:
  - bash Hello
- make the script executable
  - edit the file again.  At the very top of the file add the magic interpreter specification 
    - #!/bin/bash
  - save
  - check file contents using cat command
  - use the chmod command to make the Hello file executable:
    -chmod +x Hello
  - run the script.  You may need to specify ./ depending on how your $PATH variable is set
    - ./Hello
- read some user input
  - create a copy of the script
    - cp Hello Hello2
    - use the more command to check the contents of Hello2
    - edit Hello2 and add more lines to the end of the file:
      - echo "What is your name?"
      - read NAME
      - echo "Hello $NAME"
  - save; run the new script
  - update the script to prompt for a firstname and lastname then print out both on a single line

- redirect the output of a command to a file using the > and >> operators
  - ls -al /usr/bin > files.txt
  - edit the files.txt to examine its contents
  - examine files.txt using the more and cat commands
  - append more data to the file 
    - ls -al /sbin >> files.txt

- use the top command to see the top processes running on the PC
  - press the 1 to see how each core/thread is doing
  - press q to quit

- start and kill processes
  - start the xeyes program (or you can use xterm or another process that stays running)
  - use control C to kill the xeyes program from the terminal
  - run xeyes again
  - use control Z to interrupt the xeyes program
  - type "bg" to continue xeyes to run in the background
  - use the ps command to find the process number of the xeyes program that is running
    - use "man kill" or "kill --help" to lean about the kill command
    - ps -ef | grep -i xeyes
    - use the kill command to kill the xeyes process using the first number in the above output

 


  



