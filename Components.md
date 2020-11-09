# Raspberry Pi 4b with Raspberry Pi OS (previously called Raspbian)
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/raspberry.png" width="300">
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/raspbian.png" width="400">

The raspberry pi is the heart of the project. The various applications and scripts run on this and all hardware is connected to it, 
Raspberry Pi OS (previously called Raspbian) is used for the operating system of the Raspberry Pi.

## Specifications
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/specraspberry.png" width="500">

* Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
* 2GB, 4GB or 8GB LPDDR4-3200 SDRAM (depending on model)
* 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE
* Gigabit Ethernet
* 2 USB 3.0 ports; 2 USB 2.0 ports.
* Raspberry Pi standard 40 pin GPIO header (fully backwards compatible with previous boards)
* 2 × micro-HDMI ports (up to 4kp60 supported)
* 2-lane MIPI DSI display port
* 2-lane MIPI CSI camera port
* 4-pole stereo audio and composite video port
* H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)
* OpenGL ES 3.0 graphics
* Micro-SD card slot for loading operating system and data storage
* 5V DC via USB-C connector
* 5V DC via GPIO header
* Power over Ethernet (PoE) enabled (requires separate PoE HAT)
* Operating temperature: 0 – 50 degrees C ambient

## Pi NoIR Camera V2
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/cameranoir.png" width="500">

The NoIR Camera has no infrared filter on the lens, making it perfect for infrared photography and taking photos and videos in low light. This makes it very suitable in the birdhouse.

### Features
* Fixed focus lens on-board
* 8 megapixel native resolution sensor-capable of 3280 x 2464 pixel static images
* Supports 1080p30, 720p60 and 640x480p90 video
* Size 25mm x 23mm x 9mm
* Weight just over 3g
* Connects to the Raspberry Pi board via a short ribbon cable (supplied)
* Camera v2 is supported in the latest version of Raspbian, Raspberry Pi's preferred operating system

## hc-sr501 pir motion sensor
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/PIR.jpg" width="300">
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/settingPIR.png" width="300">

The HC-SR501 is used to detect if there is a bird in the bird box.
### Features
* Automatic infrared detection (LHI778 probe design)
* Output goes high when objects enter the sensing range, and automatically returns to low when object leaves
* Optional photosensitive control
* Optional temperature compensation
* Trigger mode jumper
* L: Non-repeatable / delay mode: sensor goes low after the delay, regardless of the presence of the object.
* H: Repeatable: sensor stays high as long as any object is detected during the delay time.
* Wide operating voltage range
* Micro-amp power
* Output high signal: easy to achieve docking with the various types of circuit.
* Infrared technology (LHI778 probe design)
* high sensitivity | high reliability
* widely used especially for battery-powered products.
## ds18b20 temperature sensor
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/download.jpg" width="500">

### Features
* Usable temperature range: -55 to 125°C (-67°F to +257°F)
* 9 to 12 bit selectable resolution
* Uses 1-Wire interface- requires only one digital pin for communication
* Unique 64 bit ID burned into chip
* Multiple sensors can share one pin
* ±0.5°C Accuracy from -10°C to +85°C
* Usable with 3.0V to 5.5V power/data

## off grid solar system:
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/solarpower.png" width="500">

Operation: The 50W solar panel is designed to charge the battery (35Ah) in 4 hours.
Due to the weather changes, the battery has been taken large enough to last for at least 2 days can supply the Raspberry pi with power.
You can power the Raspberry pi with a USB cable directly from the Controller.
### Calculation operating time (how much does the Pi consume, how much does the solar panel charge, ...
Consumption Raspberry Pi 4b: 3.4W
Operates 24 hours a day

**Battery calculation**:
3.4W x 24 hours = 81.6 Wh
Because power (watts) = voltage (V) times current (A), you have a day with a 12 volt battery
81.6 / 12 = 6.8 Ah required.
On rainy days you should not imagine much of the energy delivered by the panels
. And then the Raspberry pi runs almost entirely on the stored energy from the battery. Is there sun again,
then the battery is recharged. You take a larger battery because a lead battery may never be completely discharged, but up to an average of a maximum of 50% you definitely need a battery of 15Ah (+- 6.8Ah x2).
Because we sometimes don't have sun in a whole day, I choose to take a battery that can power the raspberry pi for 2 days long. So this will be 35 Ah.

**Solar panel calculation**:
Suppose there is 4 hours of sun every 2 days.
capacity of the solar panel must be (2x 81.6 Wh) 163.2 / 4 = 40.8W.
We adopt a 50W solar panel.

### Features
  * Newpowa 50W Mono Solar Panel 50 Watts Monocrystalline
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/solarpannel.jpg" width="800">

  * Solar Charge Controller
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/solarcontroller.png" width="600">

  * Mighty Max Battery ML15-12 12V 15AH
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/battery.jpg" width="250">

  * USB Type-C to USB-A 2.0 Male Cable
<img src="https://github.com/lander-creator/Raspberry-Pi-Bird-Camera/blob/main/images/usbcable.jpg" width="300">