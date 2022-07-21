Requires
* UART USB adapter (CP2102 based adapter works)
* ESP32 Download Tool ([Here](https://www.espressif.com/en/support/download/other-tools))
* bin files (or single combined bin) ([Here](https://github.com/Keith-N/CAN_Gauge/tree/main/Software/bin))
    * bootloader.bin 
    * partitions.bin 
    * app0.bin 
    * software build bin file 
Steps
1. Connect to J1 using a TC2030, added 1.27mm 2x3 header, or soldered wires.
    * Pinout from J1 side of board is as shown
    * Connect 3v3, ground, RX, and TX
      *
    * Make sure Boot is either pulled to ground during startup, or reset the ESP after Boot is pulled to ground
    * EN can be pulled to ground to reset the ESP

1. Start up ESP32 Download tool and setup as shown. 
    * Check COM port to ensure your adapter is selected. 
    * The locations are required if using individual files, for the combined file use 0x00000 

![image](https://user-images.githubusercontent.com/1296009/180110246-0a7d5903-3db1-4cfc-a3f4-ef132499fa35.png)

1. Press 'START' to initiate flashing. 
    * Once complete the tool will show 'FINISH' 

The board can be reset with 'Boot' disconnected from ground to start using the flashed build. Future updates can be performed using the WiFi OTA feature, which only requires the software build bin file. If there are any issues with using OTA for some reason, this ESP32 Download Tool method can be used to update using UART rather than WiFi.