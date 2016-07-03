##1. Các công cụ cần thiết- Một máy Mac hoặc Hackintosh để tạo bộ cài.- _Install OS X El Capitan.app_ tải từ App Store.- Gói cài đặt cho ASUS K501LX (tải ở [đây][el-capitan-k501lx-releases]).
- Các công cụ hỗ trợ (tải ở [đây][hackintosh-support-tools-k501lx]):
	+ EFI Mounter v3
	+ IORegistryExplorer v2.1
	+ KCPM Utility Pro v5.1
	+ MaciASL v1.31-RM
	+ Property List Editor v3.1- 1 USB từ 8GB trở lên.
	+ Khuyến nghị: nên dùng USB 3.0 từ 16GB trở lên.- BIOS update lên phiên bản mới nhất.
	+ Các bạn vào website của K501LX để tải các bản cập nhật BIOS.
	+ Phiên bản BIOS mới nhất tại thời điểm viết bài là 206.##2. Hướng dẫn tạo USB cài đặt**Bước 1:** Tải và giải nén gói cài đặt ra Desktop.**Bước 2:** Erase USB bằng Disk Utility.

- Nhớ để Scheme là _GUID Partition Map_ và Name là _install\_osx_ trước khi click Erase.**Bước 3:** Mở Terminal và chạy dòng lệnh sau để tạo bộ cài đặt Mac OS X trên USB của bạn (yêu cầu password):	sudo /Applications/Install\ OS\ X\ El\ Capitan.app/Contents/Resources/createinstallmedia --volume /Volumes/install_osx --applicationpath /Applications/Install\ OS\ X\ El\ Capitan.app --nointeractionThời gian _createinstallmedia_ tạo bộ cài tùy thuộc vào tốc độ USB của bạn (khoảng 5 – 15 phút).**Bước 4:**

- Chạy EFI Mounter, mount phân vùng EFI trên ổ USB.
- Copy thư mục _EFI_ trong gói cài đặt vào phân vùng EFI trên USB.- Copy các file sau trong gói cài đặt vào vị trí đích tương ứng của chúng trên phân vùng EFI:<table>
	<tr>
		<th>File nguồn (trong gói cài đặt)</th>
		<th>Thư mục đích (trên phân vùng EFI)</th>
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
</table>**Bước 5:**

- Vào thư mục _/EFI/CLOVER/_, sau đó mở file _config.plist_ bằng một công cụ chỉnh sửa plist (VD: XCode hoặc PlistEditPro).
	+ Bạn cũng có thể dùng _Property List Editor.app_ đi kèm trong gói cài đặt.
- Làm theo chỉ dẫn ở [[Phụ lục A-3 | Hướng dẫn tạo serial để dùng trong SMBIOS]] để tạo system serial & board serial cho máy bạn, sau đó áp dụng chúng vào mục SMBIOS trong _config.plist_.
	+ Mặc dù trong guide này sẽ tạo serial cho model MacBookPro12,1, mình vẫn cung cấp script cho model MacBookAir7,2 để các bạn test thử. Hiện giờ vẫn chưa rõ là model nào cho hiệu năng tốt hơn, mặc dù mình đoán là MacBookPro12,1.Cuối cùng, bạn lưu file _config.plist_ lại, và USB cài đặt đã sẵn sàng để sử dụng rồi đó. :grin:[el-capitan-k501lx-releases]: http://bit.ly/el-capitan-k501lx-releases
[hackintosh-support-tools-k501lx]: http://bit.ly/support-tools-k501lx-v1-0-1