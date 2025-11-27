⚠️ Always use the latest settings.h file that comes with a newer version. There might be new parameters with a newer version.<br />

1) Chose the board you will be using :  
Open the platformio.ini file and uncomment the board you want to use.<br />
The example below is for a LilyGo T3 v1.6 board.<br />
![chose board](https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/datas/chose-board.JPG)

2) Modify the settings to fit your needs :  
Open the settings.h file and comment/uncomment the parameters to fit your needs.  
The lines have enough comments to explain what they do. Some explanations below...  

3) Modify the sensors address. They are normaly supplied with the same default address 0x01.
Connect one Sensor on the MODBUS, connect the pin IO25 on Vcc (the green LED should light up) and push reset.<br />
The procedure tries to find a sensor up to address 10, then changes this address to the one set in settings.h with the NewsSensorAddress parameter.
You need to do this for each sensor if needed, and recompile and reload the software after having changed the NewSensorAddress parameter.<br />

**DEBUGGING**<br />
If you need some debugging, it makes the serial port more verbose.<br />
In case of trouble with the i2C devices for example, you can select the DEBUG_I2C option. At startup, all i2C devices are scanned and displayed.<br />

`//#define DEBUG_RAIN    // debug the rain function`<br />
`//#define DEBUG_WIND    // debug the win function`<br />
`//#define DEBUG_BME     // debug the BME sensors`<br />
`//#define DEBUG_SHT     // debug the SHT31 sensor`<br />
`//#define DEBUG_TIME    // debug the time routine`<br />
`//#define DEBUG_WG      // debug the Wunderground routine`<br />
`//#define DEBUG_RS485   // debug the RS485 protocol`<br />
`//#define DEBUG_NTP     // debug the NTP routine `<br />
`//#define DEBUG_BAT     // debug the battery routine`<br />
`//#define DEBUG_I2C     // launch i2C scanner at startup`<br />

**DISPLAY**<br />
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
`#define SEND_BAT_INFO                          // send battery voltage in APRS packets`<br />

Only ONE APRS protocol is wanted. Either LoRa on 433.775 MHz or APRS-IS via Internet.<br />
Normally the software takes care of this.<br />
If you don't have any WiFi access, comment the line "define WITH_WIFI", this deselect all protocols that need an Internet access.<br />

**SENSORS**<br />
`#define WITH_BME280`<br />
`//#define WITH_BMP280`<br />
`//#define WITH_BME680`<br />
`//#define WITH_SHT31`<br />
`//#define WITH_RAIN                 // comment if NO rain sensor`<br />
`//#define WITH_WIND`<br />
`const float rainBucketCont = 0.28;  // rain sensor bucket containance in mm of water, depends on model`<br />

Comment out the lines to match your sensors.<br />
Only one of the 3 possible combined sensors.<br />

**STATION**<br />
`const String CALLSIGN   = "NOCALL-13";          // callsign with SSID ex TK5EP-13`<br />
`cont float latitude     = 41.9491;              // latitude in DD.MMMM`<br />
`const float longitude   = 8.75438;              // longitude in DD.MMM`<br />
`const uint16_t ALTITUDE = 60;                   // home altitude in meters`<br />
`#define WITH_SEALEVELPRESSURE                   // if pressure corrected to sealevel is wanted`<br />

You can use my online map to get correct APRS coordinates : [http://egloff.eu/qralocator](http://egloff.eu/qralocator)<br />

**APRS LoRa**<br />
`const float TXFREQUENCY                = 433.775;  // TX frequency in MHz`<br />
`const int   TXPERIOD                   = 120;      // TX period in seconds`<br />
`const int   TXPOWER                    = 20;       // power in dBm`<br />
`#define     COMMENT                    ""          // short info in beacon. Leave blank if not wanted`<br />
`#define     WITH_DIGIPEATING                       // if we want the APRS frames to be repeated (adds WIDE1-1)`<br />

Adjust TXPERIOD to your needs. 600 (10 minutes) is probably enough, as this is the update rate for WX stations on the APRS network.<br />

**APRS-IS**<br />
`#define APRS_IS_PASSWD   "11111"		    // APRS IS password, get it at https://apps.magicbug.co.uk/passcode/`<br />
`#define APRS_IS_SERVER   "rotate.aprs.net"         // APRS server address, ie rotate.aprs.net`<br />
`const int APRS_IS_SERVER_PORT = 14580;		    // APRS server port, default 14580`<br />

**WIFI**
`#define wifi_ssid              "WIFI_SSID"         // Change this to your WiFi SSID`<br />
`#define wifi_password          "WIFI_PWD"          // Change this to your WiFi password`<br />
`//#define WITH_STATIC_IP           		    // true=static address or false=DHCP`<br />
`const IPAddress local_IP(44, 168, 80, 141);	    // Set your Static IP address like xxx,xxx,xxx,xxx`<br />
`const IPAddress gateway(44, 168, 80, 129);	    // Set your Gateway IP address`<br />
`const IPAddress subnet(255, 255, 255, 240);	    // Set your subnet mask`<br />
`const IPAddress primaryDNS(44, 168, 80, 129);	    // optional, put 8.8.8.8 if you don't know`<br />

**WUNDERGOUND**<br />
`#define WG_server "weatherstation.wunderground.com"   // Wunderground server address`<br />
`#define WG_ID     "WG_ID"                             // Your WunderGround ID. You need to register to get this ID and Key`<br />
`#define WG_PWD    "WG_KEY"                            // Your WunderGround key<br />

**MQTT**<br />
`#define mqtt_broker          "broker_address"           // the MQTT server`<br />
`const int mqtt_port           = 1883;			 // MQTT server port 1883 by default`<br />
`const byte mqtt_retained      = 0;                      // should the datas be retained ?`<br />
`#define mqtt_username         ""			 // MQTT server username if needed, leave blank if not`<br />
`#define mqtt_password         ""			 // MQTT server password if needed, leave blank if not`<br />
`#define TOPIC_TEMP            "wx/home/temp"	         // topic for the temperature`<br />
`#define TOPIC_HUMI            "wx/home/humi"	         // topic for the humidity`<br />
`#define TOPIC_PRESS           "wx/home/press"	         // topic for the pressure`<br />
`#define TOPIC_WINDSPEED       "wx/home/windspeed"	 // topic for the wind speed`<br />
`#define TOPIC_WINDDIR         "wx/home/winddir"	 // topic for the wind direction`<br />
`#define TOPIC_GUSTSPEED       "wx/home/gustspeed"	 // topic for the wind speed`<br />
`#define TOPIC_GUSTDIR         "wx/home/gustdir"	 // topic for the wind direction`<br />
`#define TOPIC_RAIN1H          "wx/home/rain1h"	         // topic for the rain fall`<br />
`#define TOPIC_RAIN24H         "wx/home/rain24h"	 // topic for the 24 h rain fall`<br />
`#define TOPIC_WINDSPEEDSENSOR "wx/home/windspeedsensor" // topic to check if the RS485 dialog is OK`<br />
`#define TOPIC_WINDDIRSENSOR   "wx/home/winddirsensor"   // topic to check if the RS485 dialog is OK`<br />
`#define TOPIC_BATTERYVOLTAGE  "wx/home/batteryvoltage"` // topic to monitor the battery voltage`<br />

**OTA**<br />
`#define OTA_username       "root"                      // OTA access login`<br />
`#define OTA_password       "password"                  // OTA access password`<br />

**NTP**<br />

`// last sunday in march 2:00, timetone +120min (+1 GMT + 1h summertime offset)`<br />

`#define      DSTzone       "CEST"`<br />
`const int8_t DSTweek       = 0; //Last, First, Second, Third, Fourth (0 - 4)`<br />
`const int8_t DSTwday       = 0; // Sun, Mon, Tue, Wed, Thu, Fri, Sat (0 - 7)`<br />
`const int8_t DSTmonth      = 3;`<br />
`const int8_t DSTday        = 2;`<br />
`const int8_t DSToffset     = 120;`<br />

`// last sunday in october 3:00, timezone +60min (+1 GMT)`<br />

`#define      STDzone       "CET"`<br />
`const int8_t STDweek       = 0; //Last, First, Second, Third, Fourth (0 - 4)`<br />
`const int8_t STDwday       = 0; // Sun, Mon, Tue, Wed, Thu, Fri, Sat (0 - 7)`<br />
`const int8_t STDmonth      = 10;`<br />
`const int8_t STDday        = 3;`<br />
`const int8_t STDoffset     = 60;`<br />

Adjust your own daylight saving time parameters here<br />
http://www.timezoneconverter.com/cgi-bin/zoneinfo?s=standard&tz=Europe/Paris<br />

