#Post-installation**Step 1: Prepare the EFI partition on your hard drive**
 
- Open EFI Mounter, then mount the EFI partition on your installation USB
- Copy the EFI folder inside the partition to your Desktop.
- Eject the EFI partition of your USB.
- Open EFI Mounter, then mount the EFI partition on your hard drive.
- Copy the EFI folder on your Desktop to that partition.**Step 2: Install the kexts**

- Open the _Kexts_ folder in your installation pack.
- Install all the kexts provided with Kext Utility, except CustomPeripheral.kext.
	+ CustomPeripheral.kext should be installed later, as it requires Info.plist modification.**Note:** If Kext Utility could not rebuild kext cache, you may have to do it manually.

- Exit Kext Utility.
- Open Terminal and run the following command:
		sudo kextcache -u / -v 6	+ It may take up to 5 minutes to rebuild the cache, so please be patient.**Step 3: Add a Clover boot entry**

- Restart your computer, then enter BIOS settings.
- Browse into Boot tab, then select _Add New Boot Option_ to create a new UEFI boot entry.
- Select _Add boot option_, then set the name of the new entry to anything you want (i.e: Clover Bootloader).
- Select _Path for boot option_, then set the path of the new entry to _[EFI partition on your hard drive]:\EFI\CLOVER\CLOVERX64.EFI_.
- Select _Create_ to create your new Clover boot entry.
- Set the _Boot Option #1_ to be the newly created entry.
- Save your BIOS settings and restart your computer.**Step 4: Boot into your OS X partition**

- If you setup the Clover boot entry correctly, Clover Bootloader on your hard drive will automatically start.
- Select and boot into your OS X partition.

If no error occurred then congratulation, you have just finished installing OS X El Capitan on your laptop. You can open config.plist to configure your boot preference (i.e: changing boot timeout, creating custom entries, etc.).
