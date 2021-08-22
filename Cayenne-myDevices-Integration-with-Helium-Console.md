If previous tutorial "[Adding Device on Helium Console](https://github.com/lightaprs/LightTracker-1.0/wiki/Adding-Device-on-Helium-Console)" you have successfully added a new device and seen your data flowing. But your data is not user friendly. Unfortunately Helium Console does not provide such an user interface.

But don't worry, there are several free IoT services providing nice user interfaces to visualise your device data. One of them is [Cayenne](https://developers.mydevices.com/cayenne/features/) from [myDevices](https://mydevices.com/), is a free, drag and drop IoT project builder, that empowers developers, designers and engineers to quickly prototype and share their connected device projects. Cayenne was designed to help users create Internet of Things prototypes and then bring them to production. It supports hundreds of devices, including everything from popular development boards to professional grade remote sensors. Cayenne offers both a web and mobile based application.

![](https://docs.helium.com/img/use-the-network/console/integrations/integrations-mydevices-cayenne-title.png)

So all you need to make an integration to send all your device data to Cayenne in real time. Let's do it step by step :)

# Register or Login

**1)** You don't have any myDevices account yet, first "Register" using [https://cayenne.mydevices.com](https://cayenne.mydevices.com)

![image](https://user-images.githubusercontent.com/48382675/129472951-46bd33f0-fcf2-4d5d-9fa6-3c7eeee6c802.png)

**2)** After registering and log in, click on the green "Add new..." button on the top of the left side bar as follows:

![image](https://user-images.githubusercontent.com/48382675/129473128-93b0efdb-8bb1-489e-8d70-c6a5b6dbecc3.png)

**3)** Then select "Device/Widget" from dropdown menu.

![image](https://user-images.githubusercontent.com/48382675/129473273-a64021d3-7bd0-42c9-b625-f4ae384666b3.png)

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

# Integrations

**1)** Your device added, but too see data on your Cayenne Dashboard, we have to complete another step on Helium Console, so switch back to Helium Console one more time and click on the "Integration" and then "Add new Integration" button as follows:

![image](https://user-images.githubusercontent.com/48382675/130356818-91591e5a-c289-421a-a527-5d81509007b6.png)

**2)** Then click on the "myDevices Cayenne" as follows:

![image](https://user-images.githubusercontent.com/48382675/130356715-8207e22b-eb06-4fb4-97cf-cf935c1c07d1.png)

**3)** A final step for this menu; Enter a name for integration (for example: Cayenne) and click on the "Add Integration" button as follows:

![image](https://user-images.githubusercontent.com/48382675/130356935-f07de5ca-0bda-4b57-a96d-f5e15ad89c8d.png)

Integration is ready and leave the "Integration Details" page as is. Yo don't need to enter or update anything on this page.

# Flows

**1)** myDevices Cayenne integration is completed but you have not chosen which devices data should flow thru Cayenne yet. So there is one more final step to complete. First click on the "Flows" and then "Nodes +" as follows:

![image](https://user-images.githubusercontent.com/48382675/130361453-0f1a4b73-c2d0-4b57-b752-e899ffe24fdb.png)

**2)** Select "Devices" and drag your device to empty part of the screen a follows: 

![image](https://user-images.githubusercontent.com/48382675/130361707-cdae2210-934e-41d5-8f3a-c1a5053c2f13.png)

**3)** Then select "Integrations" and drag&drop "Cayenne" next to your device as follows:

![image](https://user-images.githubusercontent.com/48382675/130361947-78609c9d-045a-4c00-be47-f1f29b84774e.png)

**4)** Finally connect the dots betwen your device and "Cayenne" as follows:

![image](https://user-images.githubusercontent.com/48382675/130362136-1e500f71-1894-443c-9211-1d345f2ed374.png)

Now your device data is ready to flow. Power up your device, and first check Helium Console data is incoming integration with myDevices Cayenne is successful, then check you Cayenne Dashboard.

**NOTE:** You can change default device name "Cayenne LPP" or remove device using "Configure" button on top right corner as follows:

![image](https://user-images.githubusercontent.com/48382675/129475273-c83419c6-6460-4a4a-9a84-2489a64957c8.png)


