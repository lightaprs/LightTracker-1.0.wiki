If previous tutorial "[Adding Device on Helium Console](https://github.com/lightaprs/LightTracker-1.0/wiki/Adding-Device-on-Helium-Console)" you have successfully added a new device and seen your data flowing. But your data is not user friendly. Unfortunately Helium Console does not provide such an user interface.

But don't worry, there are several free IoT services providing nice user interfaces to visualise your device data. One of them is [Cayenne](https://developers.mydevices.com/cayenne/features/) from [myDevices](https://mydevices.com/), is a free, drag and drop IoT project builder, that empowers developers, designers and engineers to quickly prototype and share their connected device projects.

So all you need to make an integration to send all your device data to Cayenne in real time. Let's do it step by step :)

# Integrations

**1)** Click on the "Integration" and then "Add new Integration" button as follows:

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

**4)** Finally connect the dots between your device and "Cayenne" as follows:

![image](https://user-images.githubusercontent.com/48382675/130362136-1e500f71-1894-443c-9211-1d345f2ed374.png)

And don't forget to "Save Changes" as follows. 

![image](https://user-images.githubusercontent.com/48382675/131215141-148b7789-3682-4d13-b3e9-d848eef74668.png)

Your device data is ready to flow. Now proceed to next tutorial: "[Adding Helium Device on Cayenne myDevices](https://github.com/lightaprs/LightTracker-1.0/wiki/Adding-Helium-Device-on-Cayenne-myDevices)"