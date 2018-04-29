
 # References
 http://www.musicinformatics.gatech.edu/wp-content_nondefault/uploads/2016/05/7100_Latinal_ML_Final.pdf  
 https://github.com/chrislatina/MachineListening  
 https://github.com/mxmxmx/terminal_tedium/wiki/hardware-basics  
 https://github.com/mxmxmx/terminal_tedium/wiki/wm8731  

This guide assumes the use of the Terminal Tedium hardware with the wm8731 DAC  
Tested with raspberry pi zero (W)  

# Installation
###  download RASPBIAN JESSIE LITE
https://www.raspberrypi.org/downloads/raspbian/

### get Etcher to flash your SD card
https://www.raspberrypi.org/documentation/installation/installing-images/README.md  
https://etcher.io

or use command line instructions here
	 https://www.raspberrypi.org/documentation/installation/installing-images/mac.md

### Access via SSH / WiFi
Remove '.txt' from ssh.txt file in the github code.
Copy ssh and wpa_supplicant.conf to boot volume of the microSD card for WiFi and SSH access
Eject microSD card

Put the microSD card in the RasPi and get it setup - "Using Raspian" section here
https://github.com/mxmxmx/terminal_tedium/wiki/setting-up-linux

These steps can be done with the RasPi running on it's own - just powered from USB (i.e. not plugged into the Terminal Tedium)

### SSH to raspi
	 local:~ $ ssh pi@[your-pi-IP]
	 local:~ $ [enter your password]

### Run updates
https://www.raspberrypi.org/documentation/raspbian/updating.md  
       `pi@raspberrypi:~ $ sudo apt-get update`  
       `pi@raspberrypi:~ $ sudo apt-get dist-upgrade`  

Do we also need to do this rpi-update?  

**Install rpi-update**  
     `pi@raspberrypi:~ $ sudo apt-get install rpi-update`
  
**Run updates**  
	 `pi@raspberrypi:~ $ sudo rpi-update`  
	 `pi@raspberrypi:~ $ sudo reboot`  
  
**get libsound-dev**  
	 `pi@raspberrypi:~ $ sudo apt-get install libasound-dev`  


### Install Terminal Tedium software
      pi@raspberrypi:~ $ wget https://raw.githubusercontent.com/mxmxmx/terminal_tedium/master/software/install.sh
      
      pi@raspberrypi:~ $ sudo chmod +x install.sh
      pi@raspberrypi:~ $ sudo bash install.sh

this will automatically reboot

NOTE WiringPi is already installed by the Terminal Tedium Script

This installs pd, but does not setup system paths you need to run pd like this  
	 `sudo /home/pi/pd-0.47-1/bin/pd`

### Do you want samba? 
See  https://oshlab.com/setting-samba-raspberry-pi/  
Think about changing directory permissions if needed

### At this point you will want to have the RasPi attached to the Terminal Tedium

### CHECK amixer and alsamixer
Do they work? If not... do we need to grab alsa-utils?  
	 `pi@raspberrypi:~ $ sudo apt-get install alsa-utils`

### CHECK asound.conf  
	 pi@raspberrypi:~ $ sudo nano /etc/asound.conf


### CHECK BOOT CONFIG (This is setup by terminal tedium install script so it should be good)  
	 pi@raspberrypi:~ $ sudo nano /boot/config.txt

This one should be there for wm8731  
	`dtoverlay=rpi-proto`

### Blacklist the onboard audio: 
create a file called raspi-blacklist.conf in /etc/modprobe.d/ (if it's not already there) 
and add this line: blacklist snd_bcm2835  
	 pi@raspberrypi:~ $ sudo nano /etc/modprobe.d/raspi-blacklist.conf
	 	blacklist snd_bcm2835

	 pi@raspberrypi:~ $ sudo reboot

### Run Terminal Tedium DAC tests
https://github.com/mxmxmx/terminal_tedium/wiki/DAC


### Install portaudio

PortAudio uses "autoconf" tools to generate Makefiles, so install that
	 pi@raspberrypi:~ $ sudo apt-get install autoconf

get portaudio
	 pi@raspberrypi:~ $ wget http://www.portaudio.com/archives/pa_stable_v190600_20161030.tgz  

Unpack the tgz

    pi@raspberrypi:~ $ tar zxvf pa_stable_v190600_20161030.tgz  
    pi@raspberrypi:~ $ cd portaudio/  
    pi@raspberrypi:~/portaudio $ ./configure --without-jack --without-oss --with-alsa  
    pi@raspberrypi:~/portaudio $ make clean  
    pi@raspberrypi:~/portaudio $ make  
    pi@raspberrypi:~/portaudio $ sudo make install  

**IMPORTANT**
On some systems (e.g. Linux) you should run 'ldconfig' now
to make the shared object available.  You may also need to
modify your LD_LIBRARY_PATH environment variable to include
the directory /usr/local/lib  

	 pi@raspberrypi:~/portaudio $ sudo ldconfig


### Clone machine learning
	 pi@raspberrypi:~ $ git clone https://github.com/chrislatina/MachineListening
	 pi@raspberrypi:~ $ git clone https://github.com/okyeron/MachineListening

pullup.py script has been added to the MachineListening directory on github
see https://github.com/mxmxmx/terminal_tedium/wiki/digital

	 pi@raspberrypi:~ $ cd MachineListening/ML_Module/  
	 pi@raspberrypi:~ $ make  
	 sudo cp ~/portaudio/lib/.libs/libportaudio.a ~/MachineListening/ML_Module/include/portaudio  

### Edit alsa.conf 
	 pi@raspberrypi:~ $ sudo nano /usr/share/alsa/alsa.conf 

In alsa.conf comment out the following:  
>pcm.front cards.pcm.front  
pcm.rear cards.pcm.rear  
pcm.center_lfe cards.pcm.center_lfe  
pcm.side cards.pcm.side  
pcm.surround21 cards.pcm.surround21  
pcm.surround40 cards.pcm.surround40  
pcm.surround41 cards.pcm.surround41  
pcm.surround50 cards.pcm.surround50  
pcm.surround51 cards.pcm.surround51  
pcm.surround71 cards.pcm.surround71  
pcm.iec958 cards.pcm.iec958  
pcm.hdmi cards.pcm.hdmi  
pcm.modem cards.pcm.modem  
pcm.phoneline cards.pcm.phoneline  
	
	pi@raspberrypi:~ $ sudo /etc/init.d/alsa-utils restart

# READY TO RUN!
	 sudo python ~/MachineListening/pullup.py
	 sudo ~/MachineListening/ML_Module/mycc

### Make it run at startup?
Autologin - https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=127042
turn on with `sudo systemctl enable getty@tty1.service`
turn that off by doing `sudo systemctl mask getty@tty1.service`

https://askubuntu.com/questions/679419/how-to-make-auto-login-work-in-ubuntu-no-display-manager

https://unix.stackexchange.com/questions/42359/how-can-i-autologin-to-desktop-with-systemd

Use bash_profile to make it run on login
	 sudo nano ~/.bash_profile

	 if [[ -z $DISPLAY ]] && [[ $(tty) = /dev/tty1 ]]; then
	 	 GPIO Pullups for buttons to work
	 	sudo python /home/pi/MachineListening/pullup.py
	 	 run machineListening
	 	sudo /home/pi/MachineListening/ML_Module/mycc
	 fi