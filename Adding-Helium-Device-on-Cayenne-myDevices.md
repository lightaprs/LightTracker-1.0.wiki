If previous tutorial "[Cayenne myDevices Integration with Helium Console](https://github.com/lightaprs/LightTracker-1.0/wiki/Cayenne-myDevices-Integration-with-Helium-Console)" you have completed Helium Console - Cayenne myDevices integration.

Maybe you wonder why we need Cayenne ? (our another integration) As you may noticed, your device data on Helium Console is not user friendly and unfortunately Helium Console does not provide an useful user interface for your data.

So we use several free IoT services providing nice user interfaces to visualise our device data. One of them is [Cayenne](https://developers.mydevices.com/cayenne/features/) from [myDevices](https://mydevices.com/), is a free, drag and drop IoT project builder, that empowers developers, designers and engineers to quickly prototype and share their connected device projects. Cayenne was designed to help users create Internet of Things prototypes and then bring them to production. It supports hundreds of devices, including everything from popular development boards to professional grade remote sensors. Cayenne offers both a web and mobile based application.

![](https://docs.helium.com/img/use-the-network/console/integrations/integrations-mydevices-cayenne-title.png)

So all you need to make an integration to send all your device data to Cayenne in real time. You have already made the integration, only adding device on Cayenne is left so let's do it step by step :)

# Register or Login

**1)** You don't have any myDevices account yet, first "Register" using [https://cayenne.mydevices.com](https://cayenne.mydevices.com)

![image](https://user-images.githubusercontent.com/48382675/129472951-46bd33f0-fcf2-4d5d-9fa6-3c7eeee6c802.png)

**2)** After registering and log in, click on the green "Add new..." button on the top of the left side bar as follows:

![image](https://user-images.githubusercontent.com/48382675/129473128-93b0efdb-8bb1-489e-8d70-c6a5b6dbecc3.png)

**3)** Then select "Device/Widget" from dropdown menu 

![image](https://user-images.githubusercontent.com/48382675/129473273-a64021d3-7bd0-42c9-b625-f4ae384666b3.png)

or if this is your first visit, select LoRa:

![image](https://user-images.githubusercontent.com/48382675/136932007-b306bc9a-eb65-4338-b92b-84d6612253fe.png)


**4)** You'll see new menu opened from the side, first select "LoRa" and then "Helium".

![image](https://user-images.githubusercontent.com/48382675/129473542-13bf7250-5a72-4a7f-8358-6b4fdd0a9818.png)

**5)** While "Helium" selected, type "Cayenne LPP" in the search box as follows:

![image](https://user-images.githubusercontent.com/48382675/129473698-1fb28fd3-3f92-4d47-8c7c-204a8a4f0f52.png)

then click on the "Cayenne LPP" from the search result as follows:

![image](https://user-images.githubusercontent.com/48382675/129474265-6b2f946b-4fc2-4492-8d7c-edc53f915bcc.png)

**6)** We are almost there :) all you need is to fill the "DevEUI" field and change device name (optional).

![image](https://user-images.githubusercontent.com/48382675/129474404-0c9bf501-cb12-4223-9c31-5a2c1c02d500.png)

But to enter "DevEUI", you need Helium Console. So in a new tab log in to [http://console.helium.com](http://console.helium.com) and click on your device, copy DevUI from Helium Console and paste it as is on Cayenne Dashboard as follows and finally click on the "Add device" button.

![image](https://user-images.githubusercontent.com/48382675/129475051-322e8b23-0356-4a58-a1b7-3633da5d3277.png)

Your device now registered on Cayenne Dashboard. Power up your device (wait for GPS fix) and check "**Event Log**" on "[Helium Console](https://console.helium.com/devices)" and make sure there integration with Cayenne is "success" as follows:

![image](https://user-images.githubusercontent.com/48382675/131216635-d8d5848e-61a4-419c-90db-77850d43f5b5.png)

_**NOTE:** You can change default device name "Cayenne LPP" or remove device using "Configure" button on top right corner as follows:_

![image](https://user-images.githubusercontent.com/48382675/129475273-c83419c6-6460-4a4a-9a84-2489a64957c8.png)