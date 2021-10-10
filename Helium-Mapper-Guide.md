This module provides data that can be fed into the [Helium Coverage Mapper](https://mappers.helium.com/). 

Before uploading "helium-mapper.ino" sketch file to your device, check out following steps:

**1)** If you live in US, you might want to change:
* Measurement System (default is Metric)
* LoRaWAN Region (default is for Europe - EU868)

![image](https://user-images.githubusercontent.com/48382675/136653224-b8281998-7df6-424d-a92b-2d12939e4283.png)

**2)** Then you should update device keys copying from Helium Console using following guide:

* **[Adding Device on Helium Console](https://github.com/lightaprs/LightTracker-1.0/wiki/Adding-Device-on-Helium-Console)**

**3)** After you got your news keys for Helium Mapper and uploaded updated "helium-mapper.ino" to your device, add a Helium Mapper Decoder Function as follows using "[decoder.js](https://github.com/lightaprs/LightTracker-1.0/blob/main/helium-mapper/decoder.js)" file on Helium Console.

![image](https://user-images.githubusercontent.com/48382675/136712296-8d4729b0-d86f-4082-a534-2382d73c2cdc.png)

**4)** Then Add a new Custom Integration and select "HTTP" as follows:

![image](https://user-images.githubusercontent.com/48382675/136712427-94e5b4eb-0261-42e1-8605-2eeced2d3d06.png)

Type "**https://mappers.helium.com/api/v1/ingest/uplink**" into "Endpoint URL" textbox, give a name to your integration and finally click on the "Add Integration" button as follows:

![image](https://user-images.githubusercontent.com/48382675/136712529-eb195413-3368-471b-8e2e-3a5dccf9a94d.png)

**5)** Finally connect your device, function and integration as follows on Flows menu.

![image](https://user-images.githubusercontent.com/48382675/136712637-6ab4ef86-4ac8-4d3d-b296-9546d46e6b6c.png)

Now your integration with Helium Mapper is complete. Please check out https://docs.helium.com/use-the-network/coverage-mapping for more info.

**6)** Also if you attach an OLED display to your module, you can display data as follows: 

![image](https://user-images.githubusercontent.com/48382675/135902503-6077d1e4-2c8f-4144-ab18-1e46850085b2.png)

This sketch file is optimized for Adafruit_SSD1306 compatible 0.96 (128x64) Inch OLED Display Modules. So if you attach another Arduino compatible displays, you should install their libraries and modify the code accordingly.

Also check out the I2C pin order of the 0.96" Oled Display Modules before purchasing. Pin should be in VCC, GND, SCL and SDA order as follows. Should no start with GND.

![image](https://user-images.githubusercontent.com/48382675/135905307-4e3dacfc-2f86-4bcd-92db-b83c027ece9c.png) 
