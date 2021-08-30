If previous tutorial "[Adding Helium Device on Cayenne myDevices](https://github.com/lightaprs/LightTracker-1.0/wiki/Adding-Helium-Device-on-Cayenne-myDevices)" you have added your device on Cayenne Dashboard and if your device is up and integration is successful you should see a similar dashboard as follows:

![image](https://user-images.githubusercontent.com/48382675/131250960-ac8ed453-6cd3-4c75-a2aa-2bad5d364e62.png)

This is the default layout and some widget titles starts with "Analog Input" or "Digital Input" but some are not. It's because data types of Cayenne LPP payload format as described in "[Cayenne Low Power Payload](https://github.com/myDevicesIoT/cayenne-docs/blob/master/docs/LORA.md#cayenne-low-power-payload)"

Some data types such as Temperature, Pressure, GPS, Accelerometer, etc. are pre-defined so they are automatically titled on dashboard.

![image](https://user-images.githubusercontent.com/48382675/131251190-59be1ab4-e275-42b6-affe-6c3066e72d40.png)

But some sensor data such as voltage, speed, gps sats, altitude, etc. are not pre-defined so we send them as "Digital Input" or "Analog Input" types as follows:

![image](https://user-images.githubusercontent.com/48382675/131252925-2359c411-3c66-4e5d-84bb-3c28afcc2989.png)

So you have to manually update widget names (or icons) using "Settings" menu for every widget just for once as follows:

![image](https://user-images.githubusercontent.com/48382675/131253445-767b22cf-06f6-4322-889b-4d87d05af049.png)

For example change "Analog Input (3)" as "Voltage" (or Battery) as follows:

![image](https://user-images.githubusercontent.com/48382675/131296790-3ace78d7-ef31-41ee-b82a-fcd50a590b72.png)

Also you should update all "Digital Input" to see values. For example change "Digital Input (4)" as "Satellites" and change the display from "Icon" to "Value" as follows.

![image](https://user-images.githubusercontent.com/48382675/131297755-2a9e6e89-8d39-47b1-9d16-b423ac5c1541.png)

And repeat these updates for all following types:

Analog Input (3) -> Voltage (Battery)

Digital Input (4) -> Sats

Analog Input (5) -> Speed

Digital Input (6) -> Heading

Analog Input (9) -> Altitude

Also you can move and change the size of the widgets. This is our favourite layout:

![image](https://user-images.githubusercontent.com/48382675/131253707-82452646-ec52-48d7-ba76-0f7f131134ab.png)
