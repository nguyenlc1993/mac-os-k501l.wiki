**Bước 1:**

- Mở EFI Mounter, mount phân vùng EFI trên USB.
- Copy thư mục _EFI_ trong phân vùng ra ngoài Desktop.- Eject phân vùng EFI trên USB, sau đó mount phân vùng EFI trên ổ cứng.
- Copy thư mục _EFI_ ở ngoài Desktop vào trong phân vùng.**Bước 2:**

- Mở thư mục _Kexts_ trong gói cài đặt.
- Cài tất cả các kext trong đó vào _/Library/Extensions_ (thay vì _/System/Library/Extensions_) bằng KCPM Utility Pro, ngoại trừ CustomPeripheral.kext thì sẽ cài sau vì phải chỉnh lại Info.plist.
- Khi bạn khởi động lại máy, Mac OS X sẽ rebuild kext cache, nhưng vì quá trình này rất mất thời gian nên có thể bạn sẽ muốn rebuild cache thủ công. Nếu vậy bạn mở Terminal và chạy dòng lệnh sau:

		sudo kextcache -u / -v 6
	
	Thời gian để rebuild cache sẽ vào khoảng 5 - 10 phút.**Bước 3:**

- Khởi động lại máy, vào thiết lập BIOS.
- Vào mục _Boot_, chọn _Add New Boot Option_ để thiết lập boot entry khởi động Clover.
	+ Chọn _Add boot option_ và đặt tên tùy ý cho boot entry (VD: Clover Bootloader).
	+ Chọn _Path for boot option_ và đặt đường dẫn cho boot entry là _[Phân vùng EFI trên ổ cứng]:\EFI\CLOVER\CLOVERX64.EFI_.
	+ Chọn _Create_ để tạo boot entry.
- Thiết lập _Boot Option #1_ là boot entry mà bạn vừa tạo.
- Lưu thiết lập BIOS và khởi động lại.**Bước 4:** Nếu bạn tạo boot entry đúng thì Clover Bootloader trên ổ cứng sẽ tự động khởi chạy. Khi đó chọn boot vào phân vùng Mac của bạn xem có lỗi gì không.

Nếu không có lỗi gì thì bạn đã cài xong OS X El Capitan rồi đó. Giờ bạn có thể mở config.plist lên và tùy chỉnh thiết lập boot theo ý bạn (đặt timeout, logo, theme, v.v.). :grin: