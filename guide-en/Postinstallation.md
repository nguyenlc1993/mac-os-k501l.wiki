**Step 1:**
 
- Open EFI Mounter, then mount the EFI partition on your installation USB
- Copy the _EFI_ folder inside the partition to your Desktop.
- Eject the EFI partition of your USB, then mount the EFI partition on your hard drive.
- Copy the _EFI_ folder on your Desktop to that partition.**Step 2:**

- Open the _Kexts_ folder in your installation pack.
- Install all the kexts provided to _/Library/Extensions_ (not _/System/Library/Extensions_) with KCPM Utility Pro, except CustomPeripheral.kext.
	+ CustomPeripheral.kext should be installed later, as it requires Info.plist modification.
- The kext cache will be rebuilt at the time when you restart your computer, but as this process may take a long time, you may want to rebuild the cache by yourself. If so, open Terminal and run the following command:

		sudo kextcache -u / -v 6

	It may take about 5 - 10 minutes for the kext cache to be rebuilt.**Step 3:**

- Restart your computer, then enter BIOS settings.
- Browse into _Boot_ tab, then select _Add New Boot Option_ to create a new UEFI boot entry.
	+ Select _Add boot option_, then set the name of the new entry to anything you want (e.g: Clover Bootloader).
	+ Select _Path for boot option_, then set the path of the new entry to _[EFI partition on your hard drive]:\EFI\CLOVER\CLOVERX64.EFI_.
	+ Select _Create_ to create your new Clover boot entry.
- Set the _Boot Option #1_ to be the newly created entry.
- Save your BIOS settings and restart your computer.**Step 4:** If you setup the Clover boot entry correctly, Clover Bootloader on your hard drive will automatically start. Select and boot into your OS X partition.

If no error occurred then congratulation, you have just finished installing OS X El Capitan on your laptop. You can open config.plist to configure your boot preference (e.g: changing boot timeout, creating custom entries, etc.). :grin:
