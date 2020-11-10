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
Using WiFi has the great advantage that you can hang your birdhouse and connect it from the ground to the Raspberry pi. This way you can watch and / or download the videos via WiFi. You can also go to the webpage of the temperature logger or phpliteadmin to see the temperature history.

[installing the wifi hotspot](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Instructions:-step-by-step#step-8-install-the-wifi-hotspot-pi-ap)

# Script
To install the software you can choose either the "easy" or a step by step instruction.
The "easy" uses a bash script that automatically installs all remaining software. For example, you only have to make a few minor adjustments yourself via the command line (putty or Terminal).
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
* [Instructions script](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Instructions:-easy-(script))
* [Step by step instructions](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Instructions:-step-by-step)


