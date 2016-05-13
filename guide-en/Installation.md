**Step 1:**

- Restart your computer, then enter BIOS settings.
- Browse into Advanced -> Graphics Configuration section.
- Change DVMT Pre-Allocated to be 64MB or 128MB (mine is 128MB).
- Save your BIOS settings and restart.**Step 2:**

- Press ESC multiple times to show the boot device list.
- Select the UEFI entry corresponding with your installation USB to start Clover Bootloader.**Step 3:**

- Select and boot Mac OS X setup on your installation USB. It is recommended to boot in verbose mode so that you can get the boot log if any error happened.
- If no error happened, your computer would successfully go through the boot process, and _OS X Utilities_ window would appear.**Step 4:**

- Open Disk Utility and partition your hard drive.
	+ The Mac OS X partition should be at least 40 GB.
	+ If you already installed Windows before and left a FAT32 partition for OS X installation, then just erase that partition to _OS X Extended (Journaled)_.
	+ If you used Windows Setup to partition your hard drive, then the EFI partition size would be 100MB, and would cause error when erasing your OS X partition with Disk Utility. This problem could be fixed by using a live Linux USB with GParted to resize your EFI partition to more than 210MB.
	+ If the current partition scheme of your hard drive is MBR, then you will have to convert it to GPT. However, this could make your Windows partition unbootable. The simplest (and also the dumbest) way would be to backup your data to an external drive, then completely erase and repartition your hard drive.
- When you finish partitioning your hard drive, close Disk Utility to go back to _OS X Utilities_ window.**Step 5:**

- Open Install OS X.
- Click Continue -> Agree.
- Select the destination partition, then click Install.
- Wait for the installer to complete Phase 1, then it will automatically restart your computer.
	+ Although the installer will display _About a second remaining_, but you may have to wait 5 – 10 minutes actually, so please be patient. **Step 6:**

- Perform **Step 2** and **Step 3** to boot into your installation USB.
- The OS X Installer window will appear and continue Phase 2 to install Mac OS X to your partition. Upon completion, your computer will automatically restart.**Step 7:**

- Perform **Step 2** to start Clover Bootloader. However, select and boot into your OS X partition instead of the installation USB.
- After booting successfully, the wizard to set up a new Mac will appear.**Step 8:**

- Follow the instructions to set up Mac OS X on your Hackintosh and create your account. It is recommended to set up a local account instead of using your Apple ID.
- After completing the process, the interface of OS X El Capitan will appear.

Mac OS X is so beautiful, right? But it’s not done yet. :wink: