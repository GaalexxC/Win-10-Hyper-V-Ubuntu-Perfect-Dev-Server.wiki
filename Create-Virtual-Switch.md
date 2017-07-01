## Creating your Virtual Switch

Setup your network for use on the guest OS.

1. Open Hyper-V Manager from the start menu
2. Click on **Virtual Switch Manager** in right hand menu
3. Click on **New Virtual Network Switch**

![New Virtual Network Switch](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/blob/master/screens/vswitch1.PNG?raw=true)

4. Choose **External** as we want to have full access to internet and then press **Create Virtual Switch** button
5. Now simply name the switch with anything you want like TestServer and then choose your network card from the drop down

![Create Virtual Switch](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/blob/master/screens/vswitch2.PNG?raw=true)

Now we will use this to connect to internet and make sure Ubuntu can access the web to download software and update.

For more information on virtual switching in Hyper-V 
- [Create a virtual network](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/connect-to-network)

We can move on to [Create Virtual Container...](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/wiki/Create-Virtual-Container)