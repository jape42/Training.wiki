# Overview

# Environment variables

# Unix Commands
One on the ideas behind unix is to create small executables that do a single thing, so there are a LOT of text based commands.  Here are some common ones:
- ls: list the files in the current directory
- pwd: print current directory
- cd: change directory
- cp: copy file to another file or into a directory
   - cp -r: used to copy a directory (-r = recursive)
- chmod: change permissions on a file or dir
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

# Files
- Hierarchy

- Permissions

# scripts

# File redirection 
  - send the output of a command to a file: ls > file.txt
    - add more lines to a file: date >> file.txt
  - send the content of a file into a command: grep "txt" < file.txt
    - can also use cat command to dump a file to the terminal or a command
    - merge file1 and file2: cat file1 file2 > file3 
  

# Piping

***
  
# Homework




