# Overview
Sometimes the Skyhub may stop booting due to development version use, hardware failure, or broken update. After debugging your software pieces, you may also wish to bring it back to the default state.
It's always possible to reset the whole memory of the Skyhub device to the latest firmware version if you have a **modern** revision of the device.

While it's recommended to use a CPM installer to update the firmware version and keep your data, it may be handy to have a full restore procedure.

To make a full restoration you need to boot the Skyhub from an external USB mass storage device (USB flash drive) with a specific image, connect it with an SSH client over a WiFi network, and run the special script.

# Requirements
To restore Skyhub you will need:
* USB flash drive 4+Gb with a USB-A connector
* Laptop or workstation able to connect to WiFi network
* SSH client software (depends on the OS of your workstation)
* Raspberry Pi imager software (or any over software able to write images to the USB flash drive)
* High-speed Internet to download a recovery image

# Recovery procedure steps
## Get recovery image
You'll need to download up-to-date [recovery image](https://s3.eu-west-1.amazonaws.com/integrated.ugcs.com/skyhub_images/v3/skyhub-rescue.img.gz) from the SPH web site. It's public and free.

## Place the image on the USB flash drive
* Install Raspberry PI imager on your workstation. You may find it [here](https://www.raspberrypi.com/software/).
* Plug in USB flash drive into the USB port of the workstation. **Remember, all data on the flash drive will be erased.**
* Run Raspberry imager.
* Press the "Choose Storage" button and select your flash drive.
* Press the "Choose OS" button. Then select "Custom image". Select the image you downloaded before (_skyhub-rescue.img.gz_ file).
* Press the "Write" button to put the image on the flash.

This step will take some time.

## Connect the Skyhub in rescue mode
* Make sure the Skyhub device is powered off.
* Insert the bootable USB flash drive you made in the previous step into the USB port of Skyhub.
* Install SSH client on your workstation.
* Power on Skyhub. In 1-2 minutes it will boot and create a WiFi access point: "_Skyhub Rescue_".
**Remember: you'll be disconnected from the Internet and other networks after this step**
* Connect WiFi network "_Skyhub Rescue_" with your workstation. WiFi key is "_12341234_".
* Connect the Skyhub device with your SSH client. The IP is _192.168.4.1_. Username:_skyhub_. Password:_rescue_.

## Run recovery script
* Execute recovery script with the such command: _sudo ./restore-default.sh_
* This script will do most of its work on its own but will ask for Serial Number. This SN is a 6-digit code that may be found on the case of your device.
* After script execution is complete, you should do:
  * Power off the Skyhub device.
  * Remove the bootable USB flash from the Skyhub port.
  * Power on Skyhub.

In 1-2 minutes you should see Skyhub's access point "_UgCS Skyhub-serial number_". Now your Skyhub is ready for use.


