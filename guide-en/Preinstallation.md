##1. Requirements
- A working Mac or Hackintosh.- _Install OS X El Capitan.app_ downloaded from App Store.- Installation pack for ASUS K501LX (download [here][el-capitan-k501lx-releases]).
- Tools to support the installation process (download [here][hackintosh-support-tools-k501lx]):
	+ EFI Mounter v3
	+ IORegistryExplorer v2.1
	+ KCPM Utility Pro v5.1
	+ MaciASL v1.31-RM
	+ Property List Editor v3.1- An USB flash drive with capacity of 8GB or higher.
	+ Recommendation: an USB 3.0 flash drive with capacity of 16 GB.- BIOS updated to the latest version.
	+ You can visit the product’s website to download BIOS updates.
	+ At the time of writing, the latest BIOS version for K501LX model is 206.##2. How to make the installation USB**Step 1:** Unzip the installation pack on your Desktop.**Step 2:** Erase your USB with Disk Utility.

- Remember to set Scheme as _GUID Partition Map_ and Name as _install\_osx_ before clicking Erase.**Step 3:** Open Terminal and run this command to extract the Mac OS X setup to your USB (password required):
	sudo /Applications/Install\ OS\ X\ El\ Capitan.app/Contents/Resources/createinstallmedia --volume /Volumes/install_osx --applicationpath /Applications/Install\ OS\ X\ El\ Capitan.app --nointeractionThe time _createinstallmedia_ will take depends on your flash drive speed, which is usually 5 – 15 minutes.**Step 4:**

- Open EFI Mounter, then mount the EFI partition on your USB.
- Copy the _EFI_ folder in the installation pack to the mounted EFI partition.- Copy the following files in the installation pack to their appropriate paths in the EFI partition:<table>
	<tr>
		<th>Source files (in the installation pack)</th>
		<th>Destination folder (in the EFI partition)</th>
	</tr>
	<tr>
		<td>/ACPI/DSDT.aml</td>
		<td rowspan="2">/EFI/CLOVER/ACPI/patched/</td>
	</tr>
	<tr>
		<td>/ACPI/[CPU Model]/SSDT.aml</td>
	</tr>
	<tr>
		<td>/Kexts/FakeSMC.kext</td>
		<td rowspan="4">/EFI/CLOVER/kexts/Other/</td>
	</tr>
	<tr>
		<td>/Kexts/ACPIBatteryManager.kext</td>
	</tr>
	<tr>
		<td>/Kexts/ApplePS2SmartTouchPad.kext</td>
	</tr>
	<tr>
		<td>/Kexts/RealtekRTL8111.kext</td>
	</tr>
	<tr>
		<td>/Config/config.plist</td>
		<td>/EFI/CLOVER/</td>
	</tr>
</table>
**Step 5:**

- Browse into _/EFI/CLOVER/_ folder, then open your _config.plist_ with a plist editor (e.g: XCode or PlistEditPro).
	+ You can also use _Property List Editor.app_ included in my installation package.
- Follow [[Appendix A-3 | How to generate proper serials for use in SMBIOS]] to generate your own system serial + board serial, then apply it into SMBIOS section in your _config.plist_.
	+ Although the Mac model of choice in this guide is MacBookPro12,1, I still include the script to generate serials for MacBookAir7,2 model. It is still unknown whether which model will give better performance, though I guess it should be MacBookPro12,1.Finally, save your _config.plist_, and now your installation USB is ready for use. :grin:
[el-capitan-k501lx-releases]: http://bit.ly/el-capitan-k501lx-releases
[hackintosh-support-tools-k501lx]: http://bit.ly/support-tools-k501lx-v1-0-1