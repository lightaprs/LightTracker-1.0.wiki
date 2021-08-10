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

Finally all EUIs/key are in correct style and order and ready to copy as follows:

![image](https://user-images.githubusercontent.com/48382675/128848355-0d84235c-a5cc-42b3-b160-0097262b0eb9.png)

In next section, we are going to copy these keys one by one paste them in the code.
