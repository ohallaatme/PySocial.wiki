# Welcome to the PySocial wiki!

## Setting up rPi for Ubuntu
### Image Disk
- create OS image
- before ejecting, add empty file to boot titles 'ssh'

### rPi set up
- set up usr and passwords
open terminal
- sudo apt-get update
- sudo apt-get install tightvncserver
- vncserver
- ip a  < gives you the IP address

for good measure enable SSH
- sudo apt install openssh-server
- sudo systemctl status ssh  < Active: active(running) if there are any errors then do the next steps
- sudo dpkg-reconfigure openssh-server
- sudo systemctl status ssh

### This should be good to go then install reddit according the wget