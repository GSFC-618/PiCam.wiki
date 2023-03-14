####  This page includes a complete guide on how to assemble, program, and operate a PiCAM. A pdf version of the guidance can also be found on the PiCAM GitHub main page (XXX). 

## A. How to assemble a PiCAM
A complete guide on how to assemble a PiCAM can be found at: https://github.com/TESTgroup-BNL/PiCam/wiki/How-to-assemble-a-PiCAM

## B. How to program a PiCAM
A complete guide on how to program a PiCAM can be found at: https://github.com/TESTgroup-BNL/PiCam/wiki/How-to-program-a-PiCAM

## C. First Power Up and Operation Loop
When first powered on, the PiCAM will first turn on the nRF supervisory microcontroller. The nRF will then attempt to:
1. Power on the Pi Zero,
2. Read the configuration file stored on SD card,
3. Power on the Pi Camera module and take a picture,
4. Power on the GPS module and get a GPS lock for time and location (the GPS module has a green LED that is visible through the camera window). This step might take one to a couple of minutes to complete.

At this point, the camera will show up as a Bluetooth device and can be scanned by any device with Bluetooth Lower Energy (BLE) capacity, but will not yet show accurate information (ID, date, time) in the advertising string.  Once a GPS lock is acquired (or times out), the camera will enter “normal” operation mode, where the scheduled event loop takes over. Once in the main loop, the Bluetooth advertising information will be updated every 5 seconds, and it will respond normally to Bluetooth connections.

#### Normal Operation Loop
Once operating, the PiCAM will capture images at the interval specified in the configuration file (https://github.com/TESTgroup-BNL/PiCam/blob/main/Pi_Firmware/cam_cfg.txt).  The image interval is synchronized to hours/minutes so that offsets are evenly spaced throughout the day starting from 12 AM, rather than a timed interval between images.  For example, if a camera is set to a 15-minute interval and powered on at 11:52 AM, its first image will be at 12:00 PM and the next at 12:15 PM, rather than a direct offset of 15 minutes from power on, which would give uneven times of 12:07 PM, 12:22 PM.

Turning on/off: The camera starts when the batteries are connected and stops when they are disconnected; there is no other start/stop mechanism.  Disconnecting power while an image is being saved should be avoided as much as possible as this could cause SD card corruption.  (Users can look at the UART terminal or dashboard to check if an image is currently being captured). There is no other “safe power down” requirements.




