# Installations

In this section of the WiKi, we will cover different installation options.



## Termux
   To install Alfred on Termux, you will have to clone two separate Github Repos.
   The First One you have to clone is found [Here](http://github.com/virtual-designer/termux-sudo-without-root)
   Why we need it? Its because Termux doesn't have a root we have to sort of mod it to do so.
   The last repo we need is of course Alfred :D

     apt update && apt upgrade  
     apt install git 
     termux-setup-storage

     git clone http://github.com/virtual-designer/termux-sudo-without-root
     cd termux-sudo-without-root/  
     apt install ./sudo.deb

     cd /data/data/com.termux/files/usr/etc 
     nano sudoers
     chmod +w sudoers
     <username>|All|passwd
     <enter a password>
 
     ln -s storage/downloads Downloads
     git clone https://github.com/alfredredbird/alfred 
     cd alfred && sudo pip install -r requirements.txt
     python3 brib.py`