In this tutorial we try to explain step by step how to add a device on Helium Console, get the keys, update the Arduino sketch file and connect the Helium Console to Cayenne MyDevices to display device data properly.

# Signup and Add Device on Helium Console

**1)** If you don't have any Helium Console account yet, first **Sign Up** using [http://console.helium.com](http://console.helium.com) url.

![image](https://user-images.githubusercontent.com/48382675/128733547-23e895b3-b867-4d3d-aa23-75635a46404b.png)

**2)** After signing up and log in,  click on the "Devices" on the left side bar as follows:

![image](https://user-images.githubusercontent.com/48382675/128763553-de4f7f8b-2dcc-4c20-a621-ca27cbf52f03.png)

**3)** Then click on the "Add Device" button and give a name to your device:

![image](https://user-images.githubusercontent.com/48382675/128826108-efc75e8f-dbed-4f1c-b66f-43727a0441a7.png)

leave other fields as is and click on the "**Save Device**" button.

# EUIs and App Key

After saving your device, click on the device name on device list and you should see your device details screen as follows:

![image](https://user-images.githubusercontent.com/48382675/128828654-1829cf5e-a3de-4392-b36d-bae6ee3d8a50.png)

Your device has two identifiers (Device EUI and App EUI) and one key (App Key). You have use these keys in your code (sketch file), so you need to copy these keys and paste them in your code. But before copy operations, some preparations needed. Let's do it :)

**1)** On the left hand side of EUIs, there are two style formatter buttons (hex/C-style) as follows:

![image](https://user-images.githubusercontent.com/48382675/128831919-4c9cdad1-571f-4ac3-a6cf-3f3c63457eb4.png)

Click both of them.

**2)** Now EUIs are in C-style (array) and two hidden "reverse order" buttons are visible as follows: 

![image](https://user-images.githubusercontent.com/48382675/128843443-3d647052-fb41-498b-a419-ddb25d165f94.png)

Default order is "msb", but it should be "lsb" so click both of them.

**3)** Last final step :) We need also App Key but is not visible and copyable. To change this, click on the "eye" button.

![image](https://user-images.githubusercontent.com/48382675/128846917-06cb9ba5-2f8c-4606-8de5-96b5240e0c7c.png)

Then style click on the style formatter button for App Key too as follows:

![image](https://user-images.githubusercontent.com/48382675/128927606-b5209ee6-5aaa-48d5-a78c-8be29aec7d5d.png)

**4)** Finally all EUIs/key are in correct style and order and ready to copy as follows:

![image](https://user-images.githubusercontent.com/48382675/128929059-71522265-c52f-415e-8a73-83d1c63f9f72.png)

In next section, we are going to copy these keys one by one paste them in the code.

# Copy & Paste the EUIs and App Key

**1)** Open your sketch file and find the lines containing DEVEUI, APPEUI and APPKEY variables as follows and then paste the values copied from Helium Console as we described above.

![image](https://user-images.githubusercontent.com/48382675/128934134-4fdc394f-9c92-4252-bd45-16c79bbd6aab.png)

2) Your sketch file is now ready to compile and upload to your device.

# Testing Device

_**IMPORTANT NOTE:** To acquire a GPS fix, please run your tests outdoor. Since our module has a builtin passive GPS antenna, it's unlikely acquire a GPS fix indoor. Outdoor testing is also good for LoRaWAN communication if you don't have any hotspots or gateway at your location._

Since you have uploaded sketch file to your device, you should see "**Join Request**" or "**Uplink**" data in "Event Log" section of your device screen (scroll down to end of the page) as follows:

![image](https://user-images.githubusercontent.com/48382675/129443442-61cd4f90-576f-4967-879e-d8e0680a552d.png)

Your data is flowing but not user friendly, to visualise your device data, you need an integration. Please proceed to next tutorial: 
"[Cayenne myDevices Integration with Helium Console](https://github.com/lightaprs/LightTracker-1.0/wiki/Cayenne-myDevices-Integration-with-Helium-Console)"

_**NOTE:** If you think you have done everything right, yet no data in your event log, please do not hesitate to contact us via support@lightaprs.com_