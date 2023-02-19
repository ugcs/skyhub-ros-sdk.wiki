# Overview
Sometimes the Skyhub may stop to boot due to development version use, hardware failure or broken update. You may also wish to bring it back to default state after debugging of your own software pieces.
It's always possible to reset the whole memory of Skyhub device to the latest firmware version if you have a **modern** version of the device.

While it's recommended to use CPM installer to update firmware version and keep your data, it may be handy to have a full restore procedure.

To make a full restoration you need to boot the Skyhub from an external USB mass storage device (USB flash drive) with a specific image, connect it with SSH client over WiFi network and run special script.

# Requirements
To restore Skyhub you will need:
* USB flash drive 4+Gb with a USB-A connector
* Laptop or workstation able to connect WiFi network
* SSH client software (depends on OS of your workstation)
* Raspberry Pi imager software (or any over software able to write images to the USB flash drive)
* High speed Internet to download recovery image

# Recovery procedure steps
## Get recovery image
You'll need to download up-to-date [recovery image](https://s3.eu-west-1.amazonaws.com/integrated.ugcs.com/skyhub_images/v3/skyhub-rescue.img.gz) from SPH web site. It's public and free.

## Place image on the USB flash drive
* Install Raspberry PI imager on your workstation. You may find it [here](https://www.raspberrypi.com/software/).
* Plug-in USB flash drive into USB port of the workstation. **Remember, all data on the flash drive will be erased.**
* Run Raspberry imager.
* Press "Choose Storage" button and select your flash drive.
* Press "Choose OS" button. Then select "Custom image". Select the image you downloaded before (_skyhub-rescue.img.gz_ file).
* Press "Write" button to put the image on the flash.

This step will take some time.

## Connect the Skyhub in rescue mode
* Make sure Skyhub device if powered off.
* Insert bootable USB flash drive you made on previous step into USB port of Skyhub.
* Install SSH client on your workstation.
* Power on Skyhub. In a 1-2 minutes it will boot and create Wifi access point: "_Skyhub Rescue_".
**Rememeber: you'll be disconnected from the Internet and other networks after this step**
* Connect Wifi network "_Skyhub Rescue_" with your workstation. Wifi key is "_12341234_".
* Connect Skyhub device with your SSH client. The IP is _192.168.4.1_. Username:_skyhub_. Password:_rescue_.

## Run recovery script
* Execute recovery script with such command: _sudo ./restore-default.sh_
* This script will do most of its work at its own, but will ask for Serial Number. This SN is a 6-digits code which may be found on the case of your device.
* After script execution complete, you should do:
  * Power off Skyhub device.
  * Remove bootable USB flash from Skyhub port.
  * Power on Skyhub.

In a 1-2 minutes you should see Skyhub's access point "_UgCS Skyhub-serial number_". Now your Skyhub is ready for use.


