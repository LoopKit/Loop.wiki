If you do not have a Mac computer, you can attempt to run macOS on a virtual machine, such as VMWare or VirtualBox. You can find a VMWare guide [here](https://techsviewer.com/how-to-install-mac-os-x-el-capitan-on-vmware-on-pc/) and a VirtualBox Windows guide [here](https://techsviewer.com/install-macos-sierra-virtualbox-windows/). After macOS successfully loads, install XCode and proceed as normal with the Loop documentation, until you need to connect your iPhone.
 
If you have a Windows machine, it is recommended to try the VirtualBox guide first, as community members have had recent success (as of 12/1/16) with this route on Windows 10. 

**Using the Virtual Box Guide:**

Follow the steps in the guide with the following notes: 

1. Step 1: If you download the image in five parts, just highlight all of them and extract via 7Zip or Winrar. There is no need to join the five parts together. 

1. Step 2: Make sure you download Virtual Box 5.0. You can find this on VirtualBox’s ["Old Builds"](https://www.virtualbox.org/wiki/Download_Old_Builds_5_0) page. While there, also download and install the “Extension Pack” because it will be needed later. 

1. Step 3: follow the guide

1. Step 4: follow the guide

1. In between Steps 4 and 5, you will need to close out of VirtualBox entirely. 

1. Step 5: With VirtualBox closed, enter the command prompts per the guide. 

1. Run your virtual machine! It will take a bit of time to load. If you end up in a boot loop, repeat Step 5 and read the comments on the guide to troubleshoot. 

**Connecting Your iPhone:**

1. Once you have XCode loaded and you are ready to “target” the devices, the next tricky part is getting the virtual machine, not your Windows (host) machine, to recognize your iPhone. 

1. Again, make sure you have the “Extension Pack” downloaded and installed.
 
1. Shut down your virtual machine. Load VirtualBox and change your USB settings to USB 2.0 (EHCI) Controller. ![](http://i.imgur.com/L7JQXUe.png)
  
1. Create a “USB Device Filter”. Enter “05ac” as the Vendor ID. While your virtual machine is running, this will enable it to grab ALL Apple devices. 

1. Load your virtual machine. If your Windows (host) grabs the device first, you should be able to “eject” it and have the Virtual Machine pick it up. You will know you are successful if you see your device name pop up in XCode. 
