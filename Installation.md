# Program
# File sharing
#Wifi network
# Script
To install the software you can choose either the "Noob way" or a step by step instruction.
The "Noob" way uses a bash script that automatically installs all remaining software. For example, you only have to make a few minor adjustments yourself via the command line (putty or Terminal).
With the step by step instructions you will have to execute all commands yourself.
## Getting Started
What do you choose?
* [Instructions Noob way](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/_new#instructions-noob-way)
* [Step by step instructions](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/_new#step-by-step-instructions)

## Step by step instructions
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
## Step 4: download & unzip owncloud
```console
sudo wget https://download.owncloud.org/community/owncloud-complete-20200731.zip
sudo mv owncloud-complete-20200731.zip /var/www/html
cd /var/www/html
sudo unzip -q owncloud-complete-20200731.zip
echo "*** unzip goed"
sudo mkdir owncloud
cd owncloud
sudo mkdir data
sudo chown www-data:www-data /var/www/html/owncloud/data
sudo chmod 750 /var/www/html/owncloud/data
```
## Step 4: autostart the python program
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
<img src="/images/SSID&PASS.png">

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

<img src="/images/Samba.png">

You need to select yes by the blue screen end press enter to make the hotspot.
<img src="/images/enter.png">

When the script is done the Rpi will reboot

## Step 4

Now search for available WiFi networks and connect to the Raspberry Pi (default SSID: Rpi-WiFi, password: 123456789)

<img src="/images/wifi.png">

## Step 5
Go to 192.168.0.1/owncloud, choose your username, passwordand database = SQLite and press finish setup

<img src="/images/owncloud.png">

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
<img src="/images/owncloudconfig.png">

go back to the owncloud website

go to settings and select storagelimit
<img src="/images/owncloudlocal.png">

now you can add a local storage device.
<img src="/images/owncloudlocal2.png">

## Step 7
You're done!
