# Notes

Environment setup is a PITA in general.  It tends to be at least partially project specific.  Usually someone will figure it out and either document it, or show you how to do it. Installing big tools takes quite a while.

We will use linux and windows for our dev environments.  I'm assuming windows is your primary OS.

# Homework

## accounts
* create a github account and request to join this project
* create a microsoft(outook or xbox?) account if needed - visual studio will require this I think


## windows
* install virtualbox or vmware
* use ninite website to create an installer to install: realvnc, python x64 3, notepad++, putty, winscp
  - https://ninite.com/
* install git
  - https://gitforwindows.org/
* install visual studio community edition (this will take a LONG time, maybe start it overnight)
  - https://visualstudio.microsoft.com/downloads/
  - at some point it will ask you what components to install.  Choose C, .net, visual basic, windows forms if those are options


## linux
* using windows virtual box or vmware install kubuntu or ubuntu.  Choose the "expanding/grow on depamd disk option" so that disk space is not overly wasted.  Create a single partition.  10 gig should be more than needed.  Configure the virtual machine to have about 1/2 of your physical cores and ram. 
  - download the .iso
    - https://kubuntu.org/getkubuntu/
  - add the .iso to virtual machine as a cdrom
  - power the vm on, the ubuntu install should pop up
  - if there is a prompt about remote access say yes.  We want ssh and vnc both enabled

* Install the linux build tools and compilers.  Open a terminal window (ie konsole) and enter the command below.  Enter your password when prompted:
  - sudo apt install build-essential

* Install git - this a Code Versioning System; you will need a CVS in any project with more than one person, and is a good idea even if it is a solo project since it maintains a history.  The gui packages are not super but are platform independent.
  - sudo apt install git
  - sudo apt install git-gui


* check that the C compiler is installed by executing:
   - cc --version

* check that the nano text editor is installed:
  - nano
  - ctrl - X to exit

* check that git is installed:
  - git --version











