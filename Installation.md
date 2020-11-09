# Program
The python program is written in such a way that when the program is started, the usb stick will be mounted. Then the program runs and waits for an input from the PIR sensor. If there is an input, the camera will record in videos of 5 minutes each. If there is no movement, the camera will stop immediately. After the video is made in H264 format, it is automatically converted to mp4 format and is saved with a timestamp in the title so you can easily see when the video was taken.

The python code used in this project is shown below. I'm going to run the code from top to bottom and describe a bit each time.
First, the necessary libraries are added and then all variables are declared.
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
```
The piece of code below is done 1x when starting the code. Here the USB stick is connected to the Raspberry Pi.
```console
# mount  USB
os.system("sudo mount /dev/sda1 /mnt/USBdrive")
os.system("sudo mount /dev/sda /mnt/USBdrive")
print("mounted")
sleep(3)
```
Now the code starts that ensures that if motion is detected the camera will record for 5 minutes and the video will be converted to an mp4 file with timestamp. At "if counter> = 300 and recording == 1:" the 300 is the time in seconds. You can adjust it to make the video longer or shorter.
```console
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
		if teller >= 300 and recording == 1:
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

# File sharing
we use file sharing and owncloud because you can easily view and download your videos via your hotspot. You can also add other users and choose who can and may serve what with the videos

# Wifi network
By using a WiFi hotspot, you can easily connect multiple devices to the raspberry Pi

# Script
To install the software you can choose either the "Noob way" or a step by step instruction.
The "Noob" way uses a bash script that automatically installs all remaining software. For example, you only have to make a few minor adjustments yourself via the command line (putty or Terminal).
With the step by step instructions you will have to execute all commands yourself.
## Getting Started
## Step 1: Install Raspberry Pi OS on sd card
To flash the downloaded image onto your SD card we're going use Etcher, a simple, cross-platform SD card writer and validator. Once you have Etcher installed, start it up. To give Etcher access to your SD card, your system may prompt you to grant administrative privileges.

To create a bootable balenaOS SD card, follow these steps:

1. Click Select image and find your Raspberry Pi OS image file.
2. If you haven't already done so, insert your SD card into your computer. Etcher will automatically detect it. If you have more than one SD card inserted, you will need to select the appropriate one.
3. Click the Flash! button.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/etcher.gif">

Etcher will prepare a bootable SD card and validate that it was flashed correctly. This can take roughly 3 or more minutes, depending on the quality of your SD card. You'll receive a notification when it completes, and Etcher will safely eject the SD card for you.

**Note:** You can burn several SD cards with the same image file, and all the devices will boot and provision into your application's fleet. You can also disable the auto-ejecting or validation steps from the Etcher settings panel.

Insert the SD card into your Raspberry Pi 4. Now power up the Raspberry Pi 4 by inserting the USB-C cable.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/insert-sd.gif">

## Step 2: Start Raspberry Pi
Plug the power supply into a socket and connect it to your Raspberry Pi’s power port.
You should see a red LED light up on the Raspberry Pi, which indicates that Raspberry Pi is connected to power. As it starts up (this is also called booting), you will see raspberries appear in the top left-hand corner of your screen.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/raspberries.png">

After a few seconds the Raspberry Pi OS desktop will appear.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/pi-desktop.png">

When you start your Raspberry Pi for the first time, the Welcome to Raspberry Pi application will pop up and guide you through the initial setup.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/piwiz.png">

Click on Next to start the setup.

Set your Country, Language, and Timezone, then click on Next again.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/piwiz2.PNG">

Enter a new password for your Raspberry Pi and click on Next.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/piwiz3.PNG">

Connect to your wireless network by selecting its name, entering the password, and clicking on Next.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/piwiz4.PNG">

**Note:** If your model of Raspberry Pi doesn’t have wireless connectivity, you won’t see this screen.

**Note:** Wait until the wireless connection icon appears and the correct time is shown before trying to update the software.

Click on Next, and let the wizard check for updates to Raspberry Pi OS and install them (this might take a little while).

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/piwiz6.PNG">

Click on Restart to finish the setup.
**Note:** You will only need to reboot if that’s necessary to complete an update.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/piwiz7b.png">

When the pi is restarted, go to the main menu and open the Raspberry Pi Configuration tool.

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/pi-configuration-menu.png">

Select the Interfaces tab and ensure that everything is enabled except remote GPIO:

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/pi-configuration-interfaces-annotated1.png">


## What do you choose?
Now that your Raspberry pi has been set up, you can choose how you will install the software.
* [Instructions Noob way](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Installation#instructions-noob-way)
* [Step by step instructions](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Installation#step-by-step-instructions)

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
In this step we go add a extension: temperature logger
 
To see the value logger go to: http://192.168.0.1/mywebsite.be/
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



## Instructions Noob way
## Step 1
```console
# clone the repo
$ wget https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/raw/main/Raspberry-Pi-Birdbox-Camera.zip

# unzip
$ unzip Raspberry-Pi-Birdbox-Camera.zip
```
## Step 2
if you want to use the default hotspot SSID and Password go to [Step_3](#Step_3) (default SSID:RPI-WiFi, password: 12345678)

To change the SSID and password follow the next steps:
```console
# go to pi-ap
$ cd birdCam/pi-ap

# edit variables.sh
$ sudo nano variables.sh
```
edit line 31 & 33 
When changed do: ctrl + x, Y and enter
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/SSID&PASS.png">

```console
# go back to home 
$ cd
```

# Step_3
Run the installer.

```console
# change the working directory to birdCam
$ cd birdCam/

# Set execute permission on your script
$ sudo chmod 755 install.sh

# To run your script, enter:
$ sudo ./install.sh
```
The script will install all programs and libraries

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/Samba.png">

You need to select yes by the blue screen end press enter to make the hotspot.
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/enter.png">

When the script is done the Rpi will reboot

## Step 4

Now search for available WiFi networks and connect to the Raspberry Pi (default SSID: Rpi-WiFi, password: 123456789)

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/wifi1.png">

## Step 5
Go to http://192.168.0.1/html/owncloud, choose your username, passwordand database = SQLite and press finish setup

<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/owncloud1.png">

## Step 6
Go back to terminal:
```console
# edit the config.php file
$ cd /var/www/html/owncloud/config
$ sudo nano config.php

# add this line above 'installed => true:
$ 'files_external_allow_create_new_local' => 'true',
# save and exit the file
```
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/owncloudconfig.png">

go back to the owncloud website

go to settings and select storagelimit
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/owncloudlocal.png">

now you can add a local storage device.
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/owncloudlocal2.png">

## Step 7
To see the value logger go to: http://192.168.0.1/mywebsite.be/
## Step 8
You're done!
