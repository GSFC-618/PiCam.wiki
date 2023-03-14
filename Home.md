####  This page includes a complete guide on how to assemble, program, and operate a PiCAM. A pdf version of the guidance can also be found on the PiCAM GitHub main page (XXX). 

### 1. How to assemble a PiCAM
A complete guide on how to assemble a PiCAM can be found at:https://github.com/TESTgroup-BNL/PiCam/wiki/How-to-assemble-a-PiCAM

### 2. How to program a PiCAM
A complete guide on how to program a PiCAM can be found at: https://github.com/TESTgroup-BNL/PiCam/wiki/How-to-program-a-PiCAM

### 3. First Power Up and Operation Loop
When first powered on, the PiCAM will first turn on the nRF supervisory microcontroller. The nRF will then attempt to:
1. Power on the Pi Zero,
2. Read the configuration file stored on SD card,
3. Power on the Pi Camera module and take a picture,
4. Power on the GPS module and get a GPS lock for time and location (the GPS module has a green LED that is visible through the camera window). This step might take one to a couple of minutes to complete.

At this point, the camera will show up as a Bluetooth device and can be scanned by any device with Bluetooth Lower Energy (BLE) capacity, but will not yet show accurate information (ID, date, time) in the advertising string.  Once a GPS lock is acquired (or times out), the camera will enter “normal” operation mode, where the scheduled event loop takes over. Once in the main loop, the Bluetooth advertising information will be updated every 5 seconds, and it will respond normally to Bluetooth connections.


