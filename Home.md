This is the wiki for the ota-exploration project.

## PURPOSE
The ota-exploration project is an umbrella to capture the efforts to produce modular software to implement application assisted OTA (over the air) bluetooth firmware updates.  This means that the running application will actually handle the receipt of the update via BT events and file transfer, using Gecko bootloader API functionality to decode the bgl file into the "application area" (as a binary), then after some setup, pass control to the bootloader which then boots into the downloaded image.

## ROADMAP

1. Create a single image internal storage bootloader project from the Simplicity examples.
2. Create a project based on the BT SOC empty example, adding the "Application OTA" as a "software component".  This is a little bit of a misnomer, as it turns out that it forces the application code into a fairly rigid structure as to where to put the application code.  However, in theory, such a project, unmodified, will support OTA upgrades via the Blue Gecko mobile app out of the box.
1. Verify that (1) and (2) actually work on the hardware and that the device is properly advertising its characteristics and they are accessible via the mobile app.
1. Verify that the OTA procedure works by making a small but perceptible change to the firmware code so that when the device resets it is evident that it's using the updated firmware.

## TASKS
- [x] Install Simplicity Studio 5.5 and Gecko SDK 4.2
- [x] Create bootloader project, verify it builds.
- [x] Create enhanced BT SOC empty project with OTA software component, verify it builds
- [x] Push both projects to GitHub repository
- [x] Update README and wiki
- [ ] Take delivery of hardware
- [ ] Flash bootloader and application to target using Simplicity Commander (ensure to use .hex file when flashing so as to not accidentally overwrite the bootloader).  Ensure the BT stack is working correctly by checking visibility on the mobile app.  Also ensure that VCOM access to the BG220 console is working correctly.
- [ ] In the application project, modify the device name on the Visual GATT editor, regenerate and rebuild.  Create the update image using the bgl scripts.
- [ ] Follow the appropriate procedure to transfer the .gbl file to a mobile device.
- [ ] Upload the new image to the BG220 using the EFR Connect app and confirm the device comes up with the new name.
- [ ] Profit

## STATUS

Projects created, reasonably certain they are built correctly, will test on hardware as outlined above as soon as possible.  

## QUESTIONS & CAVEATS
* The various SL application notes out on the ether refer to an "application area", which is presumably where the actual executable binary is in flash, and an effective partitioning between that and the "Slots", which is where the image is copied to.  I am somewhat unclear on how that is defined, but I'll study the linker script.

