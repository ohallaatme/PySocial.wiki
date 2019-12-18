# Welcome to the PySocial wiki!

## Setting up the Beast (aka rabbit)
### Image Disk
- create OS image of Ubuntu 14.04 (Lauren has this on a usb)

### The Beast set up
- set up usr and passwords
- enable remote desk top
(if all else fails > sudo apt-get install dconf-tools > gsettings set org.gnome.Vino require-encryption false)
- sudo apt install xdrp (for mac access)

for good measure enable SSH (openssh 6.7p1) (do we really need this?)
- ~~sudo apt install openssh-server~~
- ~~sudo systemctl status ssh  < Active: active(running) if there are any errors then do the next steps~~
- ~~sudo dpkg-reconfigure openssh-server~~
- ~~sudo systemctl status ssh~~

### This should be good to go then install reddit according the wget

#### edit hosts files
- sudo nano /etc/hosts
add 0.0.0.0 reddit.local

## Setting up modem/router
- set static IP address for rabbit
- allow IP PassThrough - pass all external traffic to rabbit
- turn on NAT/Gaming (or Port Forwarding) 
  - for remote desktop :5900
  - for reddit :8001

## Set up Domain
noip.com is current Domain name provider
- change target address to public address of router