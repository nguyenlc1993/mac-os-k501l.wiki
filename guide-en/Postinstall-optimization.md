##1. Generate SSDT.aml for your CPUAll the SSDT.aml files in the installation pack are generated on my laptop with Pike R. Alpha’s ssdtPRGen.sh script (the latest version at the time of writing was 18.2). Although I ran the script with -p parameter to specify the target processor, running the script again on your computer is recommended. The steps are as follow:**Step 1:**

- Connect to the Internet.
- Open Terminal and execute the following commands:		curl -o ~/ssdtPRGen.sh https://raw.githubusercontent.com/Piker-Alpha/ssdtPRGen.sh/Beta/ssdtPRGen.sh
		chmod +x ~/ssdtPRGen.sh
		~/ssdtPRGen.sh**Step 2:**

- The script will automatically detect your CPU and generate the SSDT.aml.
- If it showed any warning, you may choose Yes.
- When it ask _Do you want to copy /Users/nguyen/Library/ssdtPRGen/ssdt.aml to /Extra/ssdt.aml (y/n)?_, answer No.
- For the later questions you may choose No.<div align="center">
	<a href="wiki/images/ssdtPRGen.png">
		<img src="wiki/images/ssdtPRGen.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
</div>
**Step 3:**

- Open Finder, click menu Go -> Go to Folder…, enter _~/Library/ssdtPRGen_, then click Go.
- You will see your generated _SSDT.aml_ in the opened _ssdtPRGen_ folder.**Step 4:**

- Open EFI Mounter, then mount the EFI partition.
- Copy the _SSDT.aml_ file to _/EFI/CLOVER/ACPI/patched_ folder for use.To check whether P-States are fully recognized:

- You can use AppleIntelInfo.kext (you may have to install XCode to build the kext).
- Or you can open IORegistryExplorer, browse into _CPU0@0/AppleACPICPU/X86PlatformPlugin_ and check the _CPUPStates_ entry in the right list.##2. Configure the resolution and display colorOn Windows 10, I usually scale the display to 150% at native resolution (1920x1080) so that I can better see the texts and objects. However, Mac OS X doesn’t support the same scaling method on Windows but only allow you to lower the resolution, which will cause everything blurred out.

Luckily, Mac OS X does support a mode called HiDPI (that combine several pixels into one, which is the display method on MacBook Pro Retina). To turn on this mode, you should do the following steps:**Step 1:**

- Open Terminal, then run the following command to enable HiDPI mode:		sudo defaults write /Library/Preferences/com.apple.windowserver.plist DisplayResolutionEnabled -bool true

- Restart your computer for the change to take effect.
**Step 2:**

- Install SwitchResX.
- Click on the app’s icon on the menu bar and select the 1280x720 HiDPI entry. That will scale up everything to 150%, but details are still sharp like at native resolution.<div align="center">
	<a href="wiki/images/ChangeResolution.png">
		<img src="wiki/images/ChangeResolution.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
</div>
In addition, ASUS has a utility called Splendid that makes the display color more dynamic or eye-friendly. The utility’s mechanism is to activate the proper color profile for your display, and it can be brought to Mac OS X. The steps are as follow:**Step 1:**

- Open SwitchResX Preferences.
- Go to the Unknown Monitor section at the bottom of the left sidebar.
- Get your monitor’s Vendor ID and Product ID.
	+ For example, the monitor on my laptop is produced by AU Optronics with Vendor ID 0x06AF and Product ID 0x38ED.
- Byte-flip the Vendor ID and combine with the Product ID. (e.g: mine is 0xAF0638ED).<div align="center">
	<a href="wiki/images/ReadMonitorInformation.png">
		<img src="wiki/images/ReadMonitorInformation.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
</div>
**Step 2:**

- Install Splendid Utility on Windows.
- Browse into _C:\Program Files (x86)\ASUS\Splendid\icm_ folder, you will see a lot of .icm files in there.
- Select the .icm file that corresponds with your laptop model and monitor, then save it to a backup place.
	+ For example, the appropriate color profile for my monitor should be _K501LX\_8086\_AF0638ED.icm_.**Step 3:**

- Start Mac OS X.
- Copy the saved .icm file to _/Library/ColorSync/Profiles/Displays_ folder to install the color profile.

Finally click the SwitchResX icon in menu bar, select Color Profile menu, apply the installed color profile and enjoy.<div align="center">
	<a href="wiki/images/ChangeColorProfile.png">
		<img src="wiki/images/ChangeColorProfile.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
</div>
##3. Fake Card Reader and Webcam to Apple’s built-in devicesTo fake your SD Card Reader into Apple’s Built-In Card Reader, and Webcam into FaceTime HD Camera, we will use _CustomPeripheral.kext_. The steps are as follow:**Note:** This kext doesn’t help you to make card reader and webcam working, its purpose is faking information only. You should rather check if there was any issue with your USB controller.**Step 1:** Get the Product ID and Vendor ID of your Card Reader and Webcam.

- Open System Information.
- Go to Hardware -> USB section, you will see all the devices connected to USB interface.
- Select the _USB2.0-CRW_ entry (which is your Card Reader), get the Product ID and Vendor ID of each device, then convert them to decimal number.
	+ For example, my card reader has Product ID of 297 (0x0129) and Vendor ID of 3034 (0x0BDA).
- Do the same things for _USB2.0 VGA UVC Webcam entry_ (which is your Webcam).	+ For example, mine has Product ID of 46211 (0xB483) and Vendor ID of 1266 (0x04F2)<div align="center">
	<a href="wiki/images/CardReaderIDBeforeFake.png">
		<img src="wiki/images/CardReaderIDBeforeFake.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
	<a href="wiki/images/WebcamIDBeforeFake.png">
		<img src="wiki/images/WebcamIDBeforeFake.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
</div>
**Step 2:**

- Right-click the _CustomPeripheral.kext_, select _Show Package Contents_.
- Open _Info.plist_ file in the _Contents_ folder.**Step 3:**

- Expand the _IOKitPersonalities_ property and you will see a bunch of sub-properties inside it.- Change the value of _idProduct_ and _idVendor_ keys inside the following sub-properties to the converted Product ID and Vendor ID of your Card Reader:
	+ Any\_Internal\_SD\_Card\_Reader\_1\_00
	+ Fake Apple Card Reader Device
	+ Fake Apple Card Reader Interface
	+ Fake Apple Card Reader SBC Inject
	+ Fake Apple Card Reader UMC Inject- Change the value of _idProduct_ and _idVendor_ keys inside the following sub-properties to the converted Product ID and Vendor ID of your Webcam:
	+ Fake Built-in FaceTime HD Camera Device
	+ Fake Built-in FaceTime HD Camera Interface A
	+ Fake Built-in FaceTime HD Camera Interface B
	After editing, save the _Info.plist_ file and install _CustomPeripheral.kext_ to _/Library/Extensions_.<div align="center">
	<a href="wiki/images/CardReaderIDAfterFake.png">
		<img src="wiki/images/CardReaderIDAfterFake.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
	<a href="wiki/images/WebcamIDAfterFake.png">
		<img src="wiki/images/WebcamIDAfterFake.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
	<a href="wiki/images/WebcamRecognizedFaceTimeHD.png">
		<img src="wiki/images/WebcamRecognizedFaceTimeHD.png" alt="Click to display full-size image" height="50%" width="50%"/>
	</a>
</div>
##4. Configure Touchpad and KeyboardTo do this, you have to open the _Info.plist_ file inside _ApplePS2SmartTouchpad.kext_ or _AsusNBFnKeys.kext_, browse into _IOKitPersonalities -> Smart-Pad / AsusNBFnKeys -> Preferences_ property, then change the configuration. For details about the meaning and possible values of each property, please read the following guides:- [Details about the Smart Touchpad driver Features](http://forum.osxlatitude.com/index.php?/topic/5966-details-about-the-smart-touchpad-driver-features/)- [Details about the Enhanced Keyboard for Smart Touchpad driver](http://forum.osxlatitude.com/index.php?/topic/5969-details-about-the-enhanced-keyboard-for-smart-touchpad-driver/)The original preferences of these kexts are kept originally, except for the following keys:

* **_ApplePS2SmartTouchpad - Preferences/Keyboard:_**
| Property | Value | Effect |
| -------- | ----- | ------ |
| AsusKBacklightHas16Levels	| YES | Enable 16-level backlit brightness (requires patching DSDT) |
| EnableAsusKBacklightAutoOff	| YES | Allow the backlit to be turned off when keyboard is not used || EnableAsusKBacklightSupport	| YES | Enable backlit control (requires patching DSDT) |* **_AsusNBFnKeys - Preferences:_**

| Property | Value | Effect |
| -------- | ----- | ------ || IdleKBacklightAutoOff	| YES | Same as EnableAsusKBacklightAutoOff| KBackLightlvlAtBoot	| 15  | Set backlit level at boot (0 - Off, 15 - Max) |##5. Modify the wifi card’s ROM to fix ATHR: Unknown Locale 60 warningThis fix is optional and is only applied to Dell DW1702 card or other Atheros wifi cards that have the issue. Details can be found in the guide [AR9280 ATHR: Unknown locale: xx - EEPROM Mod](http://www.tonymacx86.com/threads/ar9280-athr-unknown-locale-xx-eeprom-mod.97428/).##6. Improve performance by modifying FakeSMC.kextBy default, FakeSMC will emulate SMC at version _1.3f3_ and compatibility setting of _smc-napa_. This is not correct for the newer PCs and Mac models, and I recommend you to modify these settings to improve the system’s performance (usually GPU will be benefited more than CPU). Details can be found in the guide [Performance tuning with FakeSMC & SMBIOS plist](http://www.osxlatitude.com/tuning-performance-with-fakesmc-smbios-plist/).

The FakeSMC.kext included in the installation pack was tweaked to SMC version of _2.28f7_ and _smc-huronriver_ compatible.##7. Modify X86PlatformPlugin.kext and AppleGraphicsPowerManagement.kext to to reduce idle frequencies of CPU and iGPUACPI\_SMC\_PlatformPlugin.kext (for Sandy Bridge and older CPUs), X86PlatformPlugin.kext (for Ivy Bridge and newer CPUs) and AppleGraphicsPowerManagement.kext contain power profiles for every Mac model, which affects power settings and policies, CPU and iGPU frequencies, App Nap settings, etc. By modifying the profile corresponding with your Board-id in SMBIOS, you can reduce the idle frequencies of your CPU and iGPU, thus will save more power, and will make your Hackintosh cooler and quieter.For the case of Broadwell laptops, we have to look at the power profiles of _MacBookPro12,1 (Mac-E43C1C25D4880AD6)_ and _MacBookAir7,2 (Mac-937CB26E2E02BB01)_. Although the three supported CPUs in this guide can reduce their clock to 800MHz at idle, the power profile will force them to run at 1300MHz instead, as it is designed for the CPUs used in real MacBook Pro Early 2015 and MacBook Air Early 2015. The HD5500 iGPU also suffers a similar situation that it will be forced to run at above 300MHz at idle. Therefore we should modify the entries that affect these floor frequencies to the right value. The steps that need to be performed are:**Note:** Always backup the kexts before making any changes to them.####For X86PlatformPlugin.kext:
**Step 1:** Browse into the kext’s resource folder at:

	/System/Library/Extensions/IOPlatformPluginFamily.kext/Contents/PlugIns/X86PlatformPlugin.kext/Contents/Resources

You will see a bunch of plist files here, which are power profiles for new Mac models.
**Step 2:**

* Open the plist file corresponding with the Board-id you are using.
	- For example, if you are using MacBookPro12,1 SMBIOS configuration, you should open Mac-E43C1C25D4880AD6.plist.
* Navigate into _IOPlatformPowerProfile -> FrequencyVectors_ property.* Change the second word of the data in _FrequencyVectors_ from _0D000000_ to _0800000_, and make sure the value of _CPUFloor_ property is _800_. This will enable CPU to run at 800MHz at idle.####For AppleGraphicsPowerManagement.kext**Step 1:** Browse into the kext’s content at:
	/System/Library/Extensions/AppleGraphicsPowerManagement.kext/Contents
		**Step 2:**

* Open Info.plist.
* Navigate into _IOKitPersonalities -> AGPM -> Machines -> [Your Board-id] -> IGPU -> Heuristic_.* Change the value of _GT2Floor_ and _GT3Floor_ properties to 6. This will enable iGPU to run at 300MHz at idle.Finally save the plist files, rebuild kext cache and restart. You can use Intel Power Gadget (it has a bug that will display the triple of your real iGPU frequency) or AppleIntelInfo.kext to verify if the changes are in effect.Actually, I included 2 dummy kexts in the installation pack namely _AppleGraphicsPowerManagement\_K501LX.kext_ and _X86PlatformPlugin\_K501LX.kext_, which contain the modified power profiles. You just have to install these two kexts to get the effect, thus no need to modify the original kexts.