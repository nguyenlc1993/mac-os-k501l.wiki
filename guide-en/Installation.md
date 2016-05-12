#Installation

**Step 1: Change DVMT Memory Size**

- Restart your computer, then enter BIOS settings.
- Browse into Advanced -> Graphics Configuration section.
- Change DVMT Pre-Allocated to be 64MB or 128MB (mine is 128MB).
- Save your BIOS settings and restart.**Step 2: Start Clover Bootloader**

- Press ESC multiple times to show the boot device list.
- Select the UEFI entry corresponding with your installation USB to start Clover Bootloader.**Step 3: Boot Mac OS X setup on your installation USB**

- It is recommended to boot in verbose mode so that you can get the boot log if any error happened.
- If no error happened, your computer would successfully go through the boot process, and OS X Utilities window would appear.**Step 4: Partition your hard drive**

- Open Disk Utility and partition your hard drive.
	+ The Mac OS X partition should be at least 40 GB.
	+ If you already installed Windows before and left a FAT32 partition for OS X installation, then just erase that partition to _OS X Extended (Journaled)_.
	+ If you used Windows Setup to partition your hard drive before installing Windows, the EFI partition size would be 100MB, and it would cause error when formatting your OS X partition. This problem could be fixed by using a live Linux USB with GParted to resize your EFI partition to more than 210MB.
	+ If the current partition scheme of your hard drive is MBR, you will have to convert it to GPT, and this could make your Windows partition unbootable. The simplest (and also the dumbest) way would be to backup your data to an external drive, then completely erase and repartition your hard drive.
- When you finish partitioning your hard drive, close Disk Utility to go back to OS X Utilities window.**Step 5: Perform Phase 1 of OS X Installation**

- Open Install OS X.
- Click Continue -> Agree.
- Select the destination partition, then click Install.
- Wait for the installer to complete Phase 1, then it will automatically restart your computer.
	+ Although the installer will display _About a second remaining_, but you will have to wait 5 – 10 minutes actually, so please be patient. **Step 6: Perform Phase 2 of OS X Installation**

- Perform **Step 2** and **Step 3** to boot into your installation USB.
- The OS X Installer window will appear and continue Phase 2 to install Mac OS X to your partition.
- Upon completion, your computer will automatically restart.**Step 7: Boot Mac OS X on your hard drive**

- Perform **Step 2** to start Clover Bootloader
- Select and boot into your OS X partition instead of the installation USB.
- After booting successfully, the wizard to set up a new Mac will appear.**Step 8: Complete setup wizard**

- Follow the instructions to set up Mac OS X on your Hackintosh and create your account
	+ It is recommended to set up a local account instead of using your Apple ID.
- After completing the process, the interface of OS X El Capitan will appear.
