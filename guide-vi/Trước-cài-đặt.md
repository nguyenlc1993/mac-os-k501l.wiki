##1. Các công cụ cần thiết- Một máy Mac hoặc Hackintosh để tạo bộ cài đặt (nên có kết nối Internet).- Bộ cài Mac phiên bản mới nhất (nên tải từ Mac App Store hoặc tải ở [đây](http://macintosh.vn/forum/threads/tong-hop-link-download-bo-cai-tat-ca-cac-phien-ban-tu-10-8-den-10-12-link-fshare.109901/)).- Gói cài đặt cho ASUS K501L (tải ở [đây](https://github.com/nguyenlc1993/mac-os-k501l/releases)).
- Các công cụ hỗ trợ (tải ở [đây](https://goo.gl/CciI0q) hoặc xem mục **Nguồn cập nhật thủ công** để tải về phiên bản mới nhất).
- 1 USB từ 8GB trở lên (nên dùng USB 3.0 từ 16GB trở lên).- BIOS update lên phiên bản mới nhất.
	+ Các bạn vào website của [K501LX]() hoặc [K501LB](https://www.asus.com/vn/Notebooks/K501LB/HelpDesk_Download/) để tải bản cập nhật BIOS.
##2. Hướng dẫn tạo USB cài đặt**Bước 1:** Giải nén gói cài đặt và các công cụ ra Desktop.**Bước 2:** Tạo bộ cài macOS lên USB bằng 1 trong 2 phương pháp: createinstallmedia hoặc BaseBinaries clone.

Ví dụ nếu tạo bộ cài macOS Sierra bằng createinstallmedia thì cách làm sẽ như sau:

1. Erase USB bằng Disk Utility, trong đó đặt Scheme là _GUID Partition Map_ và Name là _install\_osx_.
2. Mở Terminal và chạy dòng lệnh sau (yêu cầu password):
		sudo /Applications/Install\ macOS\ Sierra.app/Contents/Resources/createinstallmedia --volume /Volumes/install_osx --applicationpath /Applications/Install\ macOS\ Sierra.app --nointeraction	Thời gian createinstallmedia tạo bộ cài sẽ vào khoảng 5 - 15 phút tùy vào tốc độ ghi của USB.**Bước 3:**

1. Cài đặt Clover Bootloader lên phân vùng EFI của USB (có thể dùng Clover Configurator để tải Clover phiên bản mới nhất). Khi cài thì bạn đánh dấu những tùy chọn sau:
	- Install for UEFI booting only + Install Clover in the ESP
	- Themes
		+ embedded
	- Drivers64UEFI
		+ CsmVideoDxe-64
		+ OsxAptioFixDrv-64
2. Vào thư mục _/EFI/CLOVER/drivers64UEFI_ trên phân vùng EFI của USB, xóa driver VBoxHfs-64.efi và thay bằng driver HFSPlus.efi (dùng Clover Configurator để cài driver hoặc tải ở [đây](https://github.com/JrCs/CloverGrowerPro/raw/master/Files/HFSPlus/X64/HFSPlus.efi)).

	**Tip:** Để tăng tốc độ khởi động Clover thì bạn có thể xóa các driver không cần thiết trong thư mục drivers64UEFI và chỉ giữ lại những driver sau: CsmVideoDxe-64.efi, FSInject-64.efi, OsxAptioFixDrv-64.efi, OsxFatBinaryDrv-64.efi, HFSPlus.efi
**Bước 4:** Copy các file sau trong gói cài đặt vào vị trí đích tương ứng của chúng trên phân vùng EFI:<table>
	<tr>
		<th>File nguồn (trong gói cài đặt)</th>
		<th>Thư mục đích (trên phân vùng EFI)</th>
	</tr>
	<tr>
		<td>/SSDT/SSDT-HACK-K501L.aml</td>
		<td rowspan="3">/EFI/CLOVER/ACPI/patched/</td>
	</tr>
	<tr>
		<td>/SSDT/SSDT-BATT-ASUS.aml</td>
	</tr>
	<tr>
		<td>/SSDT/<b>[CPU Model]</b>/SSDT.aml</td>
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

1. Chạy Clover Configurator, mở file config.plist đã copy vào _/EFI/CLOVER_ ở trên.
2. Vào tab SMBIOS và chạy thuật sĩ để tạo SMBIOS cho MacBookPro12,1.

Sau khi xong, bạn lưu file config.plist, và USB cài macOS đã sẵn sàng rồi đó. :grin:

**Tip:** Với bước 2 và bước 3, bạn có thể dùng công cụ [Pandora Box](http://www.insanelymac.com/forum/files/file/11-pandoras-box-os-x-installer/) để tạo bộ cài cho đơn giản hơn.