# Usage
* Download image (password is only available for group members): [[https://uni.fundm.one/pg/mario.ova]]
* Import to Virtualbox
* Boot and logon (username is user, password is only available for group members)
* Network is configured as bridge, note IP address
* You may access the system via ssh and the filesystem with scp
* If you don't like VI, please comment 'export EDITOR' line in .bashrc

# Install History 1.0:
* Install Ubuntu
* Download and install guest additions [[ https://download.virtualbox.org/virtualbox ]]
* Follow [[https://blogs.oracle.com/scoter/oracle-vm-virtualbox-6-3d-acceleration-for-ubuntu-1804-guest]]
* Reboot
* `apt-get install ssh extremetuxracer` - installs ssh and tuxracer / glxgears for testing
* `visudo` - change `%sudo	ALL=(ALL:ALL) ALL` to `%sudo	ALL=(ALL:ALL) NOPASSWD:ALL` to get sudo without password
* `ssh-keygen` - just press enter until finish to create ssh key
* `mkdir ~/stuff && cp -a .ssh/id_rsa.pub .ssh/authorized_keys && chmod 644 .ssh/authorized_keys && cp -a .ssh/id_rsa ~/stuff/ssh-key-mario` - allow ssh access with key and copies it into the stuff directory
* `apt-get update -y && apt-get upgrade -y && apt-get dist-upgrade -y && apt-get install vim git chromium-browser` - updates system and installs stuff
* Install scripts are used from our dev environment (with little changes), you'll find them in the stuff directory