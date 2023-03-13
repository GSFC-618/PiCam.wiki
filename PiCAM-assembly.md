## 1. Prepare power distribution board:
#### a. Attach TPS2080 to the breakout board.
![image](https://user-images.githubusercontent.com/41143480/224771450-a9ea1367-b153-4df0-9d10-6824d1967fb0.png)
#### b. Cut trace to pad 8.
![image](https://user-images.githubusercontent.com/41143480/224771515-e28ed46a-4ef7-459d-8ec3-6bf1f32cef85.png)
#### c. Attach MCP1700 (3.3V regulator). Leave Vout to attach I2C(GPS) power wire
![image](https://user-images.githubusercontent.com/41143480/224771561-52e8a383-eb11-4182-beea-004752d8855e.png)
#### d. Attach the battery connector. If possible, pull about 1/2 of the bare wire through the board, which will be used to attach to the USB pad on the Nordic dongle. The ground should go through from the chip side on pad 1 and the positive wire should be looped from the bottom through holes 2 and 3 and back down so that both wires extend out of the bottom of the board.   
![image](https://user-images.githubusercontent.com/41143480/224772161-1cf9875b-ad3d-4f15-a35b-692bd92e9c9d.png)
#### e. Connect the Pi and I2C power wires; The Pi positive connects to pad 6 and the I2C positive to pad 7, while both ground simply connects to the extended ground wire.   
![image](https://user-images.githubusercontent.com/41143480/224772029-5fb7948e-7b85-4dcd-abf2-f76315c0c9a0.png)
## 2. Attach J-link header to the Nordic nrf52840 dongle
![image](https://user-images.githubusercontent.com/41143480/224772221-f71c0514-ff89-4bb1-9c01-c4fd83b1638b.png)
## 3. Attach power board to the Nordic dongle
#### a. Connect V+ and ground to the USB pads. Note that the positive pad has the square test point next to it. 
![image](https://user-images.githubusercontent.com/41143480/224772300-fc60514a-66be-4876-b9cc-c39531f8a354.png)
#### b. Connect the control lines from the power board to the dongle: Pad 4 to pin 0.20 and Pad 5 to pin 0.17
![image](https://user-images.githubusercontent.com/41143480/224772351-50f72c73-2973-439e-b396-66517f88816d.png)
## 4. Connect serial lines for the Pi to the dongle on 0.13 (yellow) and 0.15 (blue) and I2C lines on 0.29 (blue) and 0.31 (yellow).
![image](https://user-images.githubusercontent.com/41143480/224772565-c2626480-ab5e-43ed-98cd-2124f6e78a71.png)
## 5. Connect the Pi to the dongle
![image](https://user-images.githubusercontent.com/41143480/224772603-adf7ef97-3fc9-4a9f-8747-c6b9ff3ca518.png)
## 6. Attach the connector to the battery holder. (Do NOT solder it with batteries in it)
![image](https://user-images.githubusercontent.com/41143480/224772651-69de2458-30a2-4d90-a5a3-9969797b702b.png)
## 7. Print the 'D-Cell' case and cam/GPS mount. (Pi-side of D-shell and partial cam/GPS mount shown)
![image](https://user-images.githubusercontent.com/41143480/224772775-b17fa26e-e3a3-4174-994f-e16006fd32e6.png)
## 8. Put the dongle and Pi into the D-cell case:
#### a. Feed the battery connector through the bottom hole and tuck the nrf52840 dongle into the half D-ell. The power/regulator board should be on the bottom, tucked underneath the overhang, with the battery wire running just above the regulator through the thinner section of the bottom opening. Tuck the I2C cable behind the dongle as it is moved into space.
#### b. Gently, push the dongle down until the J-link connector can slide into the opening in the side of the case. It should pop in without much force; be careful not to crush the power board/regulator. Once the connection is in place, push down on the end of the dongle at the top of the case (where it is 'Nordict") to snap it into place. 
#### c. Snap the Pi into the other half of the case. It needs to go in flat to avoid catching on the edges. If it is not sitting flush, try to realign it rather than using more force. 
![image](https://user-images.githubusercontent.com/41143480/224772873-e53a0663-9414-4cb1-a0f7-ab73a7d6fb09.png)
#### d. Finally, snap the two halves together, aligning the posts on the bottom.
![image](https://user-images.githubusercontent.com/41143480/224772932-72651e06-fba1-4571-9437-a7a702ef67ff.png)
## 9. Attach the camera and GPS modules to the cam/GPS mount using M2 screws and washers on at the camera module. (The GPS module has pads very close to the screw holes, which could make washers risky depending on their diameter).
![image](https://user-images.githubusercontent.com/41143480/224773003-b20e6937-e2f5-4f5d-817d-1a277412b410.png)
## 10. Prepare the flashlight housing.
#### a. Unscrew the bottom and remove the base. Pull out the battery spring (needle nose pliers help) and spare bulb.
![image](https://user-images.githubusercontent.com/41143480/216495367-3108d6fa-737a-4af8-b917-9a3dc416ee0e.png)
#### b. Unscrew the top and remove the build, both o-rings, and the plastic window. 
![image](https://user-images.githubusercontent.com/41143480/216495478-8447d52e-3900-4280-bb75-8864af428c47.png)
#### c. Place the new window into the front section of the top and put the round o-ring on top of it. Then, screw the back half on so that it seals against the o-ring. 
![image](https://user-images.githubusercontent.com/41143480/216495627-bef1386f-2ec4-48e2-8b37-565c70aedec3.png)
#### d. Put the squared o-ring around the screw base on the front of the camera body
![image](https://user-images.githubusercontent.com/41143480/216495740-07b0346c-a1ec-4edd-9c9f-92a4a92ed1b8.png)
#### e. Pull out the copper bulb contact
![image](https://user-images.githubusercontent.com/41143480/216496201-f74ad733-0ae6-4993-834e-49f27bf2720a.png)
## 11. Insert the ribbon and I2C cables
#### Option 1: If the camera housing has a large enough opening. it may be possible to slide the camera ribbon cable through while attached to the Pi. In this case, it's easy to feed the ribbon cable and I2C cable by tapping them together. Having the I2C cable attached also provides some tension to make positioning the ribbon cable easier. 
![image](https://user-images.githubusercontent.com/41143480/216496080-06be5b2a-ae04-42b4-bb1b-5a017ea9e967.png)
#### Option 2: If the opening is too narrow to easily slide the cable though, the ribbon cable can be pushed through from the top, then attached to the Pi.
![image](https://user-images.githubusercontent.com/41143480/216496537-beb82eb8-8055-4e71-b1fb-53643e749b95.png)
### Note: This is the last opportunity to access the J-lin connector and upload firmware without disconnecting the ribbon and I2C cables!
![image](https://user-images.githubusercontent.com/41143480/216496690-8926f71f-5753-45bf-8ca5-15da1907e7af.png)
## 12. Slide the D-cell case into the camera body, Gently 'pull' (more so allow it to move freely) the two cables from the front of the camera to ensure that they do not get tangled/crumpled above the D-cell case.
![image](https://user-images.githubusercontent.com/41143480/216496945-5911839e-3c21-4446-ade0-dc600aee41f9.png)
## 13. Attach the I2C cable to the GPS module and the ribbon cable to the camera module.
![image](https://user-images.githubusercontent.com/41143480/216497026-d9659442-a942-48f6-87d2-c1e77cbb0d88.png)
## 14. Insert the camera/GPS assembly. Place a desiccant packet under the GPS module and slide the assembly into place. (The bottom is keyed to lock into the bottom of the body opening and keep the assembly straight). Then screw on the front. 
![image](https://user-images.githubusercontent.com/41143480/216497252-b94fa06c-db1d-49d2-9660-06445294fbf1.png)
## 15. Finally, connect the battery pack and slide it into the camera body below the D-cell case. There should be space for the battery connector and any excess writing around the slide of the battery pack. Avoid bunching up wiring above or below the pack as damaged insulation there could allow a short to one of the battery terminals. 
![image](https://user-images.githubusercontent.com/41143480/216497567-90c49af9-1735-4e24-80eb-d434331b089f.png)









