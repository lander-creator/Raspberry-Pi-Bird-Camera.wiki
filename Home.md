# Welcome to the Raspberry Pi Bird Camera wiki!

The purpose of the bird box camera is to film the behavior of the birds. This is done with a Raspberry pi, noir camera module and a PIR sensor. When the PIR sensor detects a bird, the camera starts recording 5 minutes of videos. As long as the bird is there, videos of 5 minutes are recorded. The videos are stored on an external storage (USB stick). You can also connect to the bird box WiFi hotspot and play and / or download the videos.
## Components

* Raspberry Pi 4b with Raspberry Pi OS (previously called Raspbian)
* A 16GB or larger microSD card.
* Pi NoIR Camera V2
* hc-sr501 pir motion sensor
* off grid solar system:
  * Newpowa 50W Mono Solar Panel 50 Watts Monocrystalline
  * Solar Charge Controller
  * Mighty Max Battery ML15-12 12V 15AH
  * USB Type-C to USB-A 2.0 Male Cable

[More information about the components](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Components)
## Structure
The hardware installation consists of:
- installing the camera module
- connect the PIR sensor
- placing the external storage

[Click here to go to Structure](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Structure)
# Installation
## Program
The program start the camera and records when the bird is in the nest box. The recording is always 5 minutes of video. If The bird is still in the nest box after those 5 minutes, he films again for 5 minutes. When the bird leaves the nest box, recording stops immediately. The images are stored on an external storage.

[Click here to go to program](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Installation#program)
## File sharing
we use file sharing and owncloud because you can easily view and download your videos via your hotspot. You can also add other users and choose who can and may serve what with the videos

[Click here to go to File sharing](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Installation#file-sharing)
## Wifi network
By using a WiFi hotspot, you can easily connect multiple devices to the raspberry Pi

[Click here to go to Wifi network](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Installation#wifi-network)
## Script
To install the software you can choose either the "Noob way" or a step by step instruction. The "Noob" way uses a bash script that automatically installs all remaining software. For example, you only have to make a few minor adjustments yourself via the command line (putty or Terminal). With the step by step instructions you will have to execute all commands yourself.

[Click here to go to Script](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/Installation#script)

## Used sources
[Click here to go to used sources](https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/wiki/used-sources)