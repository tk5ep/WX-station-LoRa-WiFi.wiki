Welcome on the (Patrick EGLOFF) WX LoRa station!

<img src="https://github.com/tk5ep/WX-station-LoRa-WiFi/blob/main/images/TK5KP-13-zoom.jpg" alt="WX station on air" width="200" height="auto">

This project started as a test to make a small independent weather reporting station after the cheap commercial station I had flew away during a storm.
Being a radioamateur (aka ham), I thought it would be a good idea to use our radio bands and modes.
As, at the same time, I started to deploy a local APRS network, it was natural to use the APRS protocol to transmit datas over the air.

As the project grew up, I added more and more functions, until I was satisfied (for the moment).

Now this project can : 
* Measure temperature, humidity, pressure, wind speed and direction, rainfall.
* Transmit datas via APRS in LoRa and APRS-IS mode.
* Push the datas to Wunderground.
* Push to datas to a MQTT broker
* Display a Web page with all datas.
* Support OTA updates.
* Wind sensors are using RS485 ModBus interface.
* Combined temperature, humidity, pressure sensors possible BME280, BME680, SHT31.
* Rain sensor is a tipping bucket sensor. (for the moment)
* Fully configurable thru a unique configuration file.

