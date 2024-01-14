1) Chose the board you will be using :  
Open the platformio.ini file and uncomment the board you want to use.  

2) Modify the settings to fit your needs :  
Open the settings.h file and comment/uncomment the parameters to fit your needs.  
The lines have enough comments to explain what they do.  


**DEBUGGING** part.  
If you need some debugging, it makes the serial port more verbose.  


`//#define DEBUG_RAIN    // debug the rain function`  
`//#define DEBUG_WIND    // debug the win function`  
`//#define DEBUG_BME     // debug the BME sensors`  
`//#define DEBUG_SHT     // debug the SHT31 sensor`  
`//#define DEBUG_TIME    // debug the time routine`  
`//#define DEBUG_WG      // debug the Wunderground routine`  
`//#define DEBUG_RS485   // debug the RS485 protocol`  
`//#define DEBUG_NTP     // debug the NTP routine `  
`//#define DEBUG_BAT     // debug the battery routine`

**DISPLAY** settings<br />
`//#define HAS_SH110X        // remove "//"" if using a SH110X OLED display instead of SSD1306`<br />
`const byte ECOMODE               = 2;             	   // screensaver 0=OFF 1=PERMANENT 2=ONLY BETWEEN TX`<br />
`const bool DISPLAY_CARDINAL      = false;             // display directions on OLED. true = cardinal. false = degrees`<br />

If you want to use a OLED display that uses the SH1106 driver (mainly 1.3" wide), uncomment this line.<br />
The T3 module and other boards have onboard 0.96" displays, so this is not recommanded. Normally, the software takes care of this.<br />

**PROTOCOLS**<br />
`#define WITH_APRS_LORA                          // use APRS LoRa or not`<br />
`//#define WITH_APRS_IS				 // use APRS-IS instead of APRS via LoRa<`<br />
`#define WITH_WIFI                               // needed for MQTT, WUNDERGROUND, APRS-IS and WEBPAGE`<br />
`#define WITH_WUNDERGROUND                       // send WX repots to Wunderground`<br />
`#define WITH_MQTT   		  	         // use MQTT broker or not`<br />
`#define SEND_BAT_INFO <br />                    // send battery voltage in APRS packets`<br />

Only ON APRS protocol is wanted. Either LoRa on 433.775 MHz or APRS-IS via Internet.<br />
Normally the software takes care of this.<br />
If you don't have any WiFi access, comment the line "define WITH_WIFI", this deselect all protocols that need an Internet access.<br />

**SENSORS**<br />
`#define WITH_BME280`<br />
`//#define WITH_BME680`<br />
`//#define WITH_SHT31`<br />
`//#define WITH_RAIN                 // comment if NO rain sensor`<br />
`//#define WITH_WIND`<br />
`const float rainBucketCont = 0.28;  // rain sensor bucket containance in mm of water, depends on model`<br />

Comment out the lines to match your sensors.<br />
Only one of the 3 possible combined sensors.<br />




