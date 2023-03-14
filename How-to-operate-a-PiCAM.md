### First Power Up and Operation Loop

When first powered on, the PiCAM will first turn on the nRF supervisory microcontroller. The nRF will then attempt to:
1. Power on the Pi Zero,
2. Read the configuration file stored on the microSD card,
3. Power on the Pi Camera module and take a picture,
4. Power on the GPS module and get a GPS lock for time and location (the GPS module has a green LED that is visible through the camera window). This step might take one to a couple of minutes to complete.

![image](https://user-images.githubusercontent.com/41143480/224864514-692e3359-774c-4238-8f8b-9f42157d9c9c.png)

At this point, the camera will show up as a Bluetooth device and can be scanned by any device with Bluetooth Lower Energy (BLE) capacity, but will not yet show accurate information (ID, date, time) in the advertising string.  Once a GPS lock is acquired (or times out), the camera will enter “normal” operation mode, where the scheduled event loop takes over. Once in the main loop, the Bluetooth advertising information will be updated every 5 seconds, and it will respond normally to Bluetooth connections.