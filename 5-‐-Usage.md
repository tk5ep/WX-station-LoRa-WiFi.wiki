How to use the software.<br />

The software has 3 interfaces : <br />
* The OLED screen<br />
* The serial COM port<br />
* The Web page<br />

**OLED**
***

The OLED screen is ,of course, only interesting when the station is close to the operator. ;-) <br />
When used on a remote site, the OLED can be shut OFF permanently, between each transmission or never.<br />
But for maintenance purpose, it is interesting to have the OLED display all informations during transmission. If ECOMODE is set to "2", the OLED will activate the display 5 seconds before transmission, showing the measured datas and also the transmitted APRS packet.<br />
It will go to sleep just after that.<br />
![https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/wx-station-screen2-en.png](https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/wx-station-screen2-en.png)

**SERIAL PORT**
***
When the module is attached to the USB port of the computer, it can show a LOT of informations. <br />
This can be very usefull during the installation and debugging.<br />
During normal operating, it displays all the initiliazings and phases.<br />
![https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/serial-dialog.JPG](https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/serial-dialog.JPG)

The settings.h file allows to make the serial port more verbose than during a normal usage.<br />

`//#define DEBUG_GLOBAL`<br />
`//#define DEBUG_WIFI`<br />
`//#define DEBUG_RAIN    // debug the rain function`<br />
`//#define DEBUG_WIND    // debug the win function`<br />
`//#define DEBUG_BME     // debug the BME sensors`<br />
`//#define DEBUG_SHT     // debug the SHT31 sensor`<br />
`//#define DEBUG_TIME    // debug the time routine`<br />
`//#define DEBUG_WG      // debug the Wunderground routine`<br />
`//#define DEBUG_RS485   // debug the RS485 protocol`<br />
`//#define DEBUG_NTP     // debug the NTP routine`<br />
`//#define DEBUG_BAT     // debug the battery routine`<br />

Each debugging setting can be activated in uncommenting the line by removing the starting "//"<br />
These debugging infos show up in blue.<br />

**WEB PAGE**
***
![https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/webpage.JPG](https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/webpage.JPG)

This page can be accessed with a browser at the IP address shown on the OLED at startup or on the serial port.<br/>
It displays most measures and informations as can be seen on the upper screenshot.<br />

The Web server also allows an update via OTA (On The Air).<br />
Go to the address shown at startup followed by /update, like **http://192.168.0.102/update**<br />
![https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/screen1-ota.JPG](https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/screen1-ota.JPG)

Once you've compiled your project, the folder in which you have copied your project should contain a subfolder **/pio/build**.<br />
In this subfolder, you will find at least one subfolder named by your environment corresponding to the board you have selected in platformio.h.<br />
Most certainly **/pio/build/ttgo-LILYGO_T3_V1_6**<br />

With the "Select file" in the OTA screen, select the file named **firmware.bin** found in this last subfolder. The OTA upload should start and the progress bar should show the upload state.<br />
Once completely uploaded, the updated software is loaded in the module that should restart.<br />

