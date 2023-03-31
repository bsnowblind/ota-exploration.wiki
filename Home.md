This is the wiki for the ota-exploration project.

## PURPOSE
The ota-exploration project is an umbrella to capture the efforts to produce modular software to implement application assisted OTA (over the air) bluetooth firmware updates.  This means that the running application will actually handle the receipt of the update via BT events and file transfer, using Gecko bootloader API functionality to decode the bgl file into the "application area" (as a binary), then after some setup, pass control to the bootloader which then boots into the downloaded image.

## ROADMAP

1. Create a single image internal storage bootloader project from the Simplicity examples.
2. Create a project based on the BT SOC empty example, ~~adding the "Application OTA" as a "software component".  This is a little bit of a misnomer, as it turns out that it forces the application code into a fairly rigid structure as to where to put the application code.  However, in theory, such a project, unmodified, will support OTA upgrades via the Blue Gecko mobile app out of the box.~~
1. Realize that the Gecko v3.2 SDK does not have OTA as a software component so the upload functionality needs to be added manually.
1. Verify that (1) and (2) actually work on the hardware and that the device is properly advertising its characteristics and they are accessible via the mobile app.
1. Verify that the OTA procedure works by making a small but perceptible change to the firmware code so that when the device resets it is evident that it's using the updated firmware.

## TASKS
- [x] Install Simplicity Studio 5.5 and Gecko SDK 4.2
- [x] Create bootloader project, verify it builds.
- [x] Create enhanced BT SOC empty project with OTA software component, verify it builds
- [x] Push both projects to GitHub repository
- [x] Update README and wiki
- [x] Install Gecko SDK 3.2 and create new projects
- [x] Take delivery of hardware
- [x] Flash bootloader and application to target using Simplicity Commander (ensure to use .hex file when flashing so as to not accidentally overwrite the bootloader).  Ensure the BT stack is working correctly by checking visibility on the mobile app.  Also ensure that VCOM access to the BG220 console is working correctly.
- [x] In the application project, modify the device name on the Visual GATT editor, regenerate and rebuild.  Create the update image using the bgl scripts.
- [x] Follow the appropriate procedure to transfer the .gbl file to a mobile device.
- [x] Upload the new image to the BG220 using the EFR Connect app and confirm the device comes up with the new name.
- [ ] Profit

## STATUS

Bootloader and a modified<sup>1</sup> SOC Empty project are working as expected.<br>
Application assisted OTA using mobile app functioning correctl.y<br>
![IMG-3215 copy](https://user-images.githubusercontent.com/15188470/229030759-ddeb731f-96d9-4e46-bae1-bbe7d0018fc3.PNG)

Bootloader is functioning correctly, as per the debugger and console.<br>
Application OTA code needs to be cleaned up to remove compiler warnings.<br>
Application OTA code needs to be modularized and abstracted better.<br>
Repository has been updated accordingly.<br>

## QUESTIONS
* The various SL application notes out on the ether refer to an "application area", which is presumably where the actual executable binary is in flash, and an effective partitioning between that and the "Slots", which is where the image is copied to.  I am somewhat unclear on how that is defined, but I'll study the linker script.

## ISSUES
* Online application notes suffer from some link rot.  The [lab manual](https://docs.silabs.com/bluetooth/3.2/lab-manuals/how-to-use-bootloaders-and-ota-in-your-project) for adding OTA BT SOC Empty points to a gatt_configuration.btconf file that does not exist.  Fortunately a suitable replacement was found at [this repo](https://github.com/SiliconLabs/bluetooth_applications/blob/master/ota_firmware_update_in_user_application/config/gatt_configuration.btconf)
* There are issues with the create_bl_files.sh script.  It wants to use sh to run, but the script itself has bash syntax that breaks it. I've fixed it to use bash, since that's the default shell for the two UNIX variants Simplicity Commander runs on.
* Presently the functionality is working as per the lab referenced above, but the sample code is throwing warnings about deprecated calls.
* The code as per the sample is not very well abstracted. Unclear if I should start fixing the compiler warnings or redesign this aspect of the code.
* There appear to be issues with the VCOM functionality.  I am able to use the device console from the IDE Tools, but doing a straight screen or minicom connection to the appropriate /dev/tty does not appear to work.
* Unfortunately changing everything to use the v3.2 SDK took a bit of time.

[1] : As per [this lab note](https://docs.silabs.com/bluetooth/3.2/lab-manuals/how-to-use-bootloaders-and-ota-in-your-project)