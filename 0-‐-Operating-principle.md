The operating principle of the WX station is described here.<br />

This project has been thinked to be easily build around commercial available boards without any additional hardware.<br />
It is NOT a low power project, as these boards are NOT designed to draw a minimal amount of current.<br />
It measures temperature, humidity, pressure, wind speed & direction, rainfall, battery voltage.<br />

The datas can be viewed on an OLED screen, on an onboard Web server, on APRS maps, on Wunderground and any other graphical tool through the MQTT push.<br />

***

The software main loop works at a 1 second rate.<br />
There are several counters that are counting : TX period, 10 s, 1 min, 2 mins, 10 mins, 1 hour and 1 day.<br />

What the software does at these counter times : <br />
**Permanently**<br />
Counts the rain tiping sensor. (Interrupt driven).<br />

**Each second :** <br />
The wind sensors are measured and the wind calculations are done. (wind speed and direction, gust speed and direction)<br />
The display is refreshed to show the time remaining before next transmission.<br />

**Each 10 second**<br />
The uptime is calculated.<br />
The Web page is updated.<br />

**Each min**<br />
The rain values are calculated.<br />
The display is refreshed with updates datas.

**Each 2 min**<br />
The sliding wind values over the last 2 min are calculated.<br />

**Each hour**<br />
The last hour rain value is resetted.<br />

**Each day**<br />
The daily rain value is resetted.<br />

**Each TX period**<br />
Measures battery/temperature/humidity/pressure.<br />
Transmits all datas over the set protocols (APRS LoRa, APRS-IS, Wunderground, MQTT).<br />
