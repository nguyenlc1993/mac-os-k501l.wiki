**Bước 2:** Mở Terminal và chạy lệnh sau để cho phép chạy ứng dụng không rõ nguồn gốc:

	sudo spctl --master-disable

**Bước 2:**

- Mở Clover Configurator, mount phân vùng EFI của USB và của ổ cứng.
- Copy thư mục _/EFI/CLOVER_ từ phân vùng EFI của USB vào vị trí tương ứng trên phân vùng EFI của ổ cứng.**Bước 3:**

- Chạy KCPM Utility Pro, vào tab Installation và chọn đường dẫn cài kext là _/Library/Extensions_
- Mở thư mục Kexts trong gói cài đặt, chọn tất cả các kext (trừ CustomPeripheral.kext) và kéo vào giao diện của KCPM Utility Pro để ứng dụng tự động cài đặt.**Bước 3:**

- Sau khi cài kext xong, khởi động lại máy, vào thiết lập BIOS.
- Vào tab _Boot_, chọn _Add New Boot Option_ để thiết lập boot entry khởi động Clover.
	+ Chọn _Add boot option_ và đặt tên tùy ý cho boot entry (VD: _Clover Bootloader_).
	+ Chọn _Path for boot option_ và đặt đường dẫn cho boot entry là _[Phân vùng EFI trên ổ cứng]:\EFI\CLOVER\CLOVERX64.EFI_.
	+ Chọn _Create_ để tạo boot entry.
- Thiết lập _Boot Option #1_ là boot entry mà bạn vừa tạo.
- Lưu thiết lập BIOS và khởi động lại.**Bước 4:** Nếu bạn tạo boot entry đúng thì Clover Bootloader trên ổ cứng sẽ tự động khởi chạy. Khi đó chọn boot vào phân vùng Mac của bạn xem có lỗi gì không.

Nếu không có lỗi gì thì bạn đã cài xong macOS rồi đó. Giờ bạn có thể mở config.plist lên và tùy chỉnh thiết lập boot theo ý bạn (đặt timeout, logo, theme, v.v.). :grin: