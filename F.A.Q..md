## FAQ

**Q. Is LightTracker upgraded version of [LightAPRS Tracker](https://github.com/lightaprs/LightAPRS-1.0)?**

**A.** Not exactly. LightTracker is also designed and developed for the same goal which is to track airborne or lightweight/small assets.
LightAPRS uses amateur radio bands which requires an amateur radio license but LightTracker uses ISM bands which does not require any license to operate. 

Basic differences between LightAPRS and LightTracker:
- LightTracker is lighter and smaller. (~3 grams lighter than LightAPRS)
- LightTracker has a LoRa/LoRaWAN radio module supporting 850~930MHz frequency bands (but no APRS nor WSPR support)
- LightTracker's LoRa/LoRaWan radio module is a transceiver (TX and RX) but LightAPRS only transmits (TX)
- LightTracker has a faster CPU and Flash/Ram doubled
- LightTracker has a an additional sensor (Tilt compensated compass and 3 axis accelerometer)
- LightTracker does not need CH3G0G driver for USB serial port.
- LightTracker does not need to configure Board Manager (such as MightyCore) for Arduino.
- LightTracker has a better regulator (wider input voltage range) 

![](https://github.com/lightaprs/LightTracker-1.0/raw/main/images/lighttracker-b-radio-module-small.jpg)


**Q. For tracking a pico ballon, using amateur radio frequencies is not the only option ?**

**A.** Not anymore. Thanks to public LoRaWAN networks such as [TTN](https://www.thethingsnetwork.org/) (The Things Network) and [Helium.com](https://www.helium.com/)   

(Also if you have an HAM license, check out our APRS Tracker : https://github.com/lightaprs/LightAPRS-1.0)

**Q. Do I have to use LoRaWAN networks ?**

**A.** If you have only one module or if you want to launch a pico balloon, you have use LoRaWAN networks (actually their gateways/hotspots) 
But if you have two module and if they are close to each other, you don't need LoRaWAN networks. You can use one of the modules as tracker/transmitter (TX) and the other one as reciever (RX)
If you attach an OLED display to reciever (RX) you can display trackers data on your reciever device.

![](https://github.com/lightaprs/LightTracker-1.0/raw/main/images/lighttracker-b-rx-oled-display-small.jpg)

**Q. I can afford only one module so I want to use LoRaWAN networks, do I have to purchase and setup a LoRaWAN Gateway/Hotspot ?**

**A.** It depends on your location. But if you prefer [Helium](https://www.helium.com/) network, most likely someone already setup a hotspot in your neighbourhood. Check out https://explorer.helium.com for hotspots in your area. If there are some hotspots around, you don't need to setup a gateway/hotspot.
