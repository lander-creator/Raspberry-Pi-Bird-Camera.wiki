
## Instructions easy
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