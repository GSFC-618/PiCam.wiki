# PiCAM programming Instruction

#### 1. Download the nRF firmware hex file (SoftDevice_S140_6_1_1-App_2_1_1.hex) from [PiCAM GitHub](https://github.com/TESTgroup-BNL/PiCam/tree/main/ARM_Firmware). 

#### 2. Download [nRF Connect for Desktop](https://www.nordicsemi.com/Products/Development-tools/nrf-connect-for-desktop/download) and install it on a PC or Mac. Here, we suggest using nRF connect version 3.7.0.

#### 3. Open nRF Connect and install Programmer. Once installed, open Programmer. 
![image](https://user-images.githubusercontent.com/41143480/224861834-4f6e722d-e521-4f5c-987b-1bb98a8e95ca.png)

#### 4. Connect the PiCAM to your PC or Mac through USB port using [J-Link GTAG/SWD](https://www.segger.com/products/debug-probes/j-link/models/j-link-edu-mini/) debugger. 

#### 5. In nRF Connect, click 'SELECT DEVICE' and choose your PiCAM from the dropdown list. Once your PiCAM is connected, its memory layout will be shown in the left-hand panel. 
![image](https://user-images.githubusercontent.com/41143480/224862333-a62d59ac-b938-4dfc-8069-ce83a181708a.png)

#### 6. In nRF, click on 'Add File' and locate your nRF firmware .hex file downloaded from PiCAM GitHub. Or you can directly drag and drop your .hex file to the right-hand panel "File memory layout'.

#### 7. Once both the 'File memory layout' and the 'Device memory layout' are loaded, click 'Erase & write' to overwrite the Device memory layout using the nRF firmware (from .hex file). Once this step is completed, you will see a printout in the Log, like below:
![image](https://user-images.githubusercontent.com/41143480/224862944-82fae0e3-d2be-4dfb-98c5-03b447aa7429.png)

#### 8. Disconnect your PiCAM from nRF Connect.

#### 9. Download the Pi Zero firmware folder from GitHub: https://github.com/TESTgroup-BNL/PiCam/tree/main/Pi_Firmware

#### 10. Prepare an empty microSD card and format it

#### 11. Copy and paste the Pi Zero firmware into a new folder on your microSD card and name it ''.

#### 12. Open the 'cam_cfg.txt' file and modify image capture frequency, time zone (UTM), and other necessary parameters based on user need. 

#### 13. Plug the SD card into Pi Zero.  


