## Step by step instructions
Open the Raspberry Pi Terminal or use Putty. [SSH using Windows](https://www.raspberrypi.org/documentation/remote-access/ssh/windows.md)
## Step 1: update & upgrade
```console
sudo apt-get update
sudo apt-get upgrade -y
```
## Step 2: Install all necessary packages
install python 3
```console
sudo apt install python3-pip
```
install apache2, sqlite and php
```console
sudo apt-get install apache2 sqlite -y
sudo apt-get install php7.3 php7.3-gd php7.3-sqlite3 php7.3-curl libapache2-mod-php -y
sudo apt-get install php php-gd php-sqlite3 php-curl libapache2-mod-php -y
sudo apt-get install smbclient -y
sudo apt install -y apache2 mariadb-server libapache2-mod-php7.3 php7.3-gd php7.3-json php7.3-mysql php7.3-curl php7.3-intl php7.3-mcrypt php-imagick php7.3-zip php7.3-xml php7.3-mbstring
sudo apt-get install php-mysql php-mbstring php-gettext php-intl php-redis php-imagick php-igbinary php-gmp php-curl php-gd php-zip php-imap php-ldap php-bz2 php-phpseclib php-xml -y
sudo a2enmod rewrite
```
Install mariadb server & client
```console
sudo apt install mariadb-server mariadb-client -y
```
install python camera & mp4BOX
```console
sudo apt install python3-picamera -y
sudo apt install gpac -y
```
Install for hotspot
```console
sudo apt install hostapd -y
sudo apt install dnsmasq -y
sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent
```
Install gpiozero
```console
sudo apt install python3-gpiozero
sudo apt install python-gpiozero
sudo pip3 install gpiozero
sudo pip install gpiozero
```
## Step 3: remove default html page
```console
cd /var/www/html
sudo rm index.html
sudo chown -R www-data:www-data /var/www/
```
## Step 4: Write the python program
```console
cd
nano camera_PIR_mp4.py
```
and copy/paste the program
```console
from gpiozero import MotionSensor
from picamera import PiCamera
from time import sleep
import datetime
import os

pir = MotionSensor(17)
camera = PiCamera()
recording = 0
vervolg = 0
teller = 0
h264_video = ".h264"
mp4_video = ".mp4"

# mount  USB
os.system("sudo mount /dev/sda1 /mnt/USBdrive")
os.system("sudo mount /dev/sda /mnt/USBdrive")
print("mounted")
sleep(3)

while True:
	while pir.motion_detected == True:
		if recording == 0:
			print( "Motion detected!")
			timestamp = datetime.datetime.now().strftime('%Y%m%d%H%M%S')
			camera.start_recording("/mnt/USBdrive/video" + "_" + timestamp + "_" + format(vervolg) + ".h264")
			recording = 1
			print( "  video" + "_" + timestamp + "_" + format(vervolg) + ".h264")
			sleep(1)

		if recording == 1:
			sleep(1)
			teller = teller + 1
			print(teller)
		if teller >= 5 and recording == 1:
			camera.stop_recording()
			print("stop recording")
			os.system("MP4Box -add " + "/mnt/USBdrive/video" +  "_" + timestamp + "_" + format(vervolg) + ".h264" + " " +  "/mnt/USBdrive/video" + "_" + timestamp + "_" + format(vervolg) + mp4_video)
			os.system("rm " + "/mnt/USBdrive/video" +  "_" + timestamp + "_" + format(vervolg) + h264_video)
			footage = "/mnt/USBdrive/video" + "_" + timestamp + "_" + format(vervolg) + mp4_video
			vervolg += 1
			camera.start_recording("/mnt/USBdrive/video" + "_" + timestamp + "_" + format(vervolg) + ".h264")
			print("start rec")
			teller = 0

	if pir.motion_detected == False and recording == 1:
		print("geen detectie")
		camera.stop_recording()
		os.system("MP4Box -add " + "/mnt/USBdrive/video" + "_" + timestamp + "_" + format(vervolg) + ".h264" + " " +  "/mnt/USBdrive/video" + "_" + timestamp + "_" + format(vervolg) + mp4_video)
		os.system("rm " + "/mnt/USBdrive/video" + "_" + timestamp + "_" + format(vervolg) + h264_video)
		footage = "/mnt/USBdrive/video" + "_" + timestamp + "_" + format(vervolg) + mp4_video
		recording = 0
		teller = 0
		vervolg = 0
```
save and exit the program

## Step 5: autostart the python program
```console
sudo nano /lib/systemd/system/startcamera.service
```
Add in the following text :
```console
[Unit]
 Description=My Sample Service
 After=multi-user.target

 [Service]
 Type=idle
 ExecStart=/usr/bin/python /home/pi/camera_PIR_mp4.py

 [Install]
 WantedBy=multi-user.target
```
You should save and exit the nano editor.
In order to store the script’s text output in a log file you can change the ExecStart line to:
```console
ExecStart=/usr/bin/python /home/pi/camera_PIR_mp4.py > /home/pi/camera_PIR_mp4.log 2>&1
```
The permission on the unit file needs to be set to 644 :
```console
sudo chmod 644 /lib/systemd/system/startcamera.service
```
Now the unit file has been defined we can tell systemd to start it during the boot sequence :
```console
sudo systemctl daemon-reload
sudo systemctl enable startcamera.service
```
Make the log file
```console
cd
nano camera_PIR_mp4.log
```
save the empty file and exit.

## Step 6: download & unzip owncloud
```console
sudo wget https://download.owncloud.org/community/owncloud-complete-20200731.zip
sudo mv owncloud-complete-20200731.zip /var/www/html
cd /var/www/html
sudo unzip -q owncloud-complete-20200731.zip
cd owncloud
sudo mkdir data
sudo chown www-data:www-data /var/www/html/owncloud/data
sudo chmod 750 /var/www/html/owncloud/data
cd
```
## Step 7
In this step we go add a extension: temperature logger. If you don't want extensions skip this step and go to Step 8.
Follow the instructions [here](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/extensions)

## Step 8: install the wifi hotspot (Pi-Ap)
To install the hotspot you need to copy this git repositry.
```console
git clone https://github.com/f1linux/pi-ap
```
Change working path to:
```console
cd pi-ap
```
because we need a hotspot without internet we need to edit the install.sh file a bit.
```console
sudo nano install.sh
```
edit eth0 to wlan0

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/install-sh.png">

save and exit

Edit default values in "variables.sh" file. Although pi-ap will probably "just-work" without changing anything (assuming you're not using same subnet as the Pi's 192.168.0.0/28 used to assign AP clients IPs). I really suggest you change at least the SSID & APWPASSWD variables:
```console
sudo nano variables.sh
```
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/SSID%26PASS.png">
save and exit

now install the hotspot
```console
cd /pi-ap
sudo chmod 755 install.sh

# To run your script, enter:
sudo ./install.sh
```

Press enter to make the hotspot.
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/enter.png">

When the script is done the Rpi will reboot

## Step 9: setup of Owncloud

Now search for available WiFi networks and connect to the Raspberry Pi.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/wifi1.png">


Go to http://192.168.0.1/html/owncloud, choose your username, passwordand database = SQLite and press finish setup

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/owncloud1.png">


Go back to terminal:
```console
# edit the config.php file
 cd /var/www/html/owncloud/config
 sudo nano config.php

# add this line above 'installed => true:
 'files_external_allow_create_new_local' => 'true',
# save and exit the file
```
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/owncloudconfig.png">

go back to the owncloud website

go to settings and select storagelimit
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/owncloudlocal.png">

now you can add a local storage device.
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/owncloudlocal2.png">

You're done!