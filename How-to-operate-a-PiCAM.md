First Power Up and Operation Loop

When first powered on, the PiCAM will first turn on the nRF supervisory microcontroller. The nRF will then attempt to:
1.     Power on the Pi Zero,
2.     Read the configuration file stored on SD card,
3.     Power on the Pi Camera module and take a picture,
4.     Power on the GPS module and get a GPS lock for time and location (the GPS module has a green LED that is visible though the camera window). This step might take one to a couple of minutes to complete.