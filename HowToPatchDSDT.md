#How to patch DSDT for ASUS K501LX

Although the DSDT.aml included is already patched, you may want to manually patch DSDT by yourself if:- Your laptop model is K501LB, which seems to use a very similar motherboard like the one used in K501LX.- You want to learn about the DSDT/SSDT patching procedure for K501LX model.- You want to apply some patches that are not included in the installation pack to your DSDT.- When ASUS releases a new BIOS version, and you want to update your DSDT to that version by yourself instead of waiting for my updates.- The FixRegion option in Clover seemed not work well, which made your Hackintosh suffer some stability problem.To patch DSDT, we will use MaciASL. In the Preferences of MaciASL, remember to set the Compiler Option to ACPI 5.0 (without that, decompiled DSDT would be buggy).##1. Extract DSDT, SSDT and decompile into .dsl files
**Step 1:**

- When Clover Bootloader starts, press F4 (no feedback message will be shown).
- All the ACPI tables will be dumped into _/EFI/CLOVER/ACPI/origin_ folder.**Step 2:**

- Boot into Mac OS X.
- Open EFI Mounter, then mount the EFI partition.
- Browse and copy the _origin_ folder above to your Desktop.**Step 3:**

- Open the copied origin folder.
- Except the DSDT and SSDT files, delete all the other .aml files.**Step 4:**

- Right-click the MaciASL.app, select _Show Package Contents_.
- Browse into _/Contents/MacOS_ folder.
- Copy the _iasl5_ executable to the _origin_ folder.**Step 5:**

- Open Terminal and run the following commands:		cd ~/Desktop/origin/		./iasl5 -da -dl *.aml		cp ./DSDT.dsl ~/Desktop	The _DSDT.aml_ and _SSDT-x.aml_ files will be decompiled together into .dsl files with the same names, and the original _DSDT.dsl_ will be copied to your Desktop.

From now on, you will work with that _DSDT.dsl_ file, while the origin folder will serve as a backup.##2. Patch DSDTBrowse into /ACPI/Patches folder in the installation pack, you will see a lot of DSDT patches in this folder:

- Some of the patches are basically kept unchanged from the original version
- Some are modified to work on K501LX’s DSDT (all the modifications are listed in the changelog at the beginning of the patches).
- A few patches for specific hardwares (like Ethernet_RTL8111, WiFi_DW1702, etc.) are written by me.

All the patches are selected, modified and tested by me, so there’s no need to apply any other patches, just using them is enough to successfully patch your K501LX’s DSDT.It is worth mentioning that many of the patches became deprecated, as I migrated the rename patches and IOReg injection patches to config.plist. The benefits of this movement are:
- As Clover applies the rename patches to not only DSDT but also SSDT tables, the SSDT files are not needed to be manually patched anymore.- The problem that the Clover’s FixRegion patch is not applicable to the patched SSDT files is now eliminated.- The number of required patches decreased considerably. - It is now easier to modify the IOReg properties to be injected, as they are now in config.plist.The deprecated patches are kept in a subfolder for learning purpose, and should not be applied to your DSDT.The patching steps are as follow:- Open DSDT.dsl file with MaciASL.
- Click Patch, click Open, load the patch file and click Apply to apply the patch.
- After each patch, you should compile to check for any error. If the log displayed no error, you should save the file so that you could revert back if any error happened later.The effects of the patches and the recommended apply order are listed in the table below:Patch name | Effect
---------- | ------Generic Fixes | Fix all the errors and some warnings. After applying this patch, your DSDT should be error-free.HPET Fix | Fix the \_STA and \_CRS methods in HPET device.IRQ Fix | Reallocate the IRQs in DSDT.\_PTS Fix | Fix \_PTS method.\_WAK Fix | Fix \_WAK method.Add IMEI and MCHC | Add IMEI and MCHC devices.OSYS Fix | Cause DSDT to simulate that your PC is running Windows 8 instead of Mac OS X, so that any method that involves checking OSYS will work normally.IAOE Reference Fix | Fix RPTS and RWAK methods so that the code lines that refers to IAOE device will not be executed, as IAOE device doesn’t exist in any SSDT.SMBUS Fix | Add BUS0 device into SMBUS device to recognize SMBUS.Battery Patch | Change the fields related to battery status in DSDT to 8-bit standard so that AppleSmartBatteryManager.kext could work with your battery.Backlight + nVidia Disable | Add PNLF device to enable brightness control with IntelBacklight.kext. Also disable your nVidia card to save power.\_PRW 0x6D Fix | Fix instant wake issue caused by \_PRW objects in USB devices.Fn Key Patches | Patch \_Qxx methods to recognize the function keys (Fn + F1 to F12) with AsusNBFnKeys.kext.WiFi BT Toggle + Status Patch | Enable Wifi - Bluetooth on/off switch (Fn + F2) and restore its previous state after waking from sleep.Keyboard Backlit 16 Level Patch | Enable 16-level keyboard backlit (use together with ApplePS2SmartTouchpad.kext).After completing the patch process, compile and save the file as _DSDT.aml_ to your Desktop. Finally copy the patched _DSDT.aml_ file to _/EFI/CLOVER/ACPI/patched_ so that Clover will use it.**Note:** If you applied _Generic\_Fixes_ patch but still got compilation errors, then it could be because you didn’t decompile the .aml files together, but only open the _DSDT.aml_ file with MaciASL.
