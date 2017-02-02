**Bước 1:**

- Khởi động lại máy, bấm ESC liên tục, sau đó vào thiết lập BIOS.
- Vào tab _Advanced_ mục _Graphics Configuration_, thiết lập _DVMT Pre-Allocated_ thành 64MB hoặc 128MB (mình chọn 128MB).
- Vào tab _Boot_, thiết lập _Launch CSM_ thành _Enabled_.
- Lưu thiết lập BIOS và khởi động lại.**Bước 2:**

- Bấm ESC liên tục để hiện danh sách thiết bị.
- Chọn USB của bạn (nhớ là chọn mục có UEFI ở đằng trước) để khởi động Clover Bootloader.**Bước 3:**

- Boot vào USB cài đặt của bạn, nhớ là nên boot verbose để còn theo dõi log xem có vấn đề gì không.- Nếu không có lỗi gì xảy ra, máy sẽ boot thành công và cửa sổ _macOS Utilities_ sẽ hiện lên (nếu tạo bộ cài bằng createinstallmedia).**Bước 4:**

- Mở _Disk Utility_ và thực hiện phân vùng để cài macOS.
	+ Phân vùng cài macOS nên để ít nhất là 40 GB.
	+ Nếu bạn cài Windows trước và đã để sẵn 1 phân vùng FAT32 để cài macOS thì chỉ cần erase phân vùng đó sang _OS X Extended (Journalled)_ là được.
	+ Nếu bạn phân vùng bằng trình cài đặt Windows thì phân vùng EFI trên ổ cứng sẽ có kích thước là 100MB, và nó sẽ gây ra lỗi khi bạn erase phân vùng macOS trên Disk Utility. Bạn có thể khắc phục lỗi này bằng cách resize phân vùng EFI lên ít nhất là 210MB (dùng GParted hoặc MiniTool Partition Wizard).
	+ Nếu bảng phân vùng của ổ cứng đang là MBR thì bạn phải convert sang GPT, tuy vậy nó có thể khiến cho phân vùng Windows của bạn không boot được. Cách đơn giản nhất (đồng thời cũng là tồi nhất) là backup dữ liệu của bạn ra ổ cứng gắn ngoài và phân vùng lại từ đầu.
- Sau khi bạn đã phân vùng xong, thoát Disk Utility để quay lại với việc cài đặt.**Bước 5:**

- Chạy Install macOS.
- Bấm Continue -> Agree.
- Chọn phân vùng cài Mac và bấm Install.
- Đợi cho trình cài đặt chạy xong Phase 1, máy sẽ tự khởi động lại.

	**Lưu ý:** Mặc dù trình cài đặt thông báo là _About a second remaining_, nhưng thực tế bạn sẽ phải chờ khoảng 5 – 10 phút.**Bước 6:**

- Làm theo **Bước 2** và **Bước 3** để boot vào USB cài đặt.
- Trình cài đặt sẽ thực hiện Phase 2 để cài macOS vào ổ cứng máy bạn, sau khi xong máy sẽ tự khởi động lại.**Bước 7:**

- Làm theo **Bước 2** để khởi chạy Clover Bootloader, tuy nhiên thay vì boot vào USB thì bạn sẽ boot vào phân vùng macOS.
- Sau khi boot thành công, giao diện thiết lập Mac cho máy mới sẽ hiện ra.**Bước 8:**

- Làm theo hướng dẫn để thiết lập macOS và tạo account. Lưu ý là nên tạo local account thay vì đăng nhập bằng Apple ID.
- Sau khi hoàn thành xong, giao diện macOS sẽ hiện ra.macOS thật đẹp phải không nào, nhưng như vậy vẫn chưa xong đâu nhé. :wink: