**Bước 1:**

- Khởi động lại máy, vào thiết lập BIOS.
- Vào mục Advanced -> Graphics Configuration.
- Thiết lập DVMT Pre-Allocated thành 64MB hoặc 128MB (mình chọn 128MB).
- Lưu thiết lập BIOS và khởi động lại.**Bước 2:**

- Bấm ESC liên tục để hiện danh sách boot device.
- Chọn USB của bạn (nhớ là chọn mục có UEFI ở đằng trước) để khởi động Clover Bootloader.**Bước 3:**

- Boot vào USB cài đặt của bạn, nhớ là nên boot verbose để còn theo dõi log xem có vấn đề gì không.- Nếu không có lỗi gì xảy ra, máy sẽ boot thành công và cửa sổ _OS X Utilities_ sẽ hiện lên.**Bước 4:**

- Mở _Disk Utility_ và thực hiện phân vùng để cài Mac OS X.
	+ Phân vùng cài Mac nên để ít nhất là 40 GB.
	+ Nếu bạn cài Windows trước và đã để sẵn 1 phân vùng FAT32 để cài Mac thì chỉ cần erase phân vùng đó sang _OS X Extended (Journalled)_ là được.
	+ Nếu bạn phân vùng bằng trình cài đặt Windows thì phân vùng EFI trên ổ cứng sẽ có kích thước là 100MB, và nó sẽ gây ra lỗi khi bạn erase phân vùng Mac trên Disk Utility. Bạn có thể khắc phục lỗi này bằng cách dùng Linux USB chứa GParted để resize phân vùng EFI lên ít nhất là 210MB.
	+ Nếu bảng phân vùng của ổ cứng đang là MBR thì bạn phải convert sang GPT, tuy vậy nó có thể khiến cho phân vùng Windows của bạn không boot được. Cách đơn giản nhất, đồng thời cũng là tồi nhất, đó là backup dữ liệu của bạn ra ổ cứng gắn ngoài và phân vùng lại từ đầu.
- Sau khi bạn đã phân vùng xong, thoát Disk Utility để quay lại với việc cài đặt.**Bước 5:**

- Chạy Install OS X.
- Bấm Continue -> Agree.
- Chọn phân vùng cài Mac và bấm Install.
- Đợi cho trình cài đặt chạy xong Phase 1, máy sẽ tự khởi động lại.
	+ Mặc dù trình cài đặt thông báo là _About a second remaining_, nhưng thực tế bạn sẽ phải chờ khoảng 5 – 10 phút.**Bước 6:**

- Làm theo **Bước 2** và **Bước 3** để boot vào USB cài đặt.
- Trình cài đặt sẽ thực hiện Phase 2 để cài Mac OS X vào ổ cứng máy bạn, sau khi xong máy sẽ tự khởi động lại.**Bước 7:**

- Làm theo **Bước 2** để khởi chạy Clover Bootloader, tuy nhiên thay vì boot vào USB thì bạn sẽ boot vào phân vùng Mac OS X.
- Sau khi boot thành công, giao diện thiết lập Mac cho máy mới sẽ hiện ra.**Bước 8:**

- Làm theo hướng dẫn để thiết lập Mac OS X và tạo account. Lưu ý là nên tạo local account thay vì đăng nhập bằng Apple ID.
- Sau khi hoàn thành xong, giao diện OS X El Capitan sẽ hiện ra.Mac OS X thật đẹp phải không nào, nhưng như vậy vẫn chưa xong đâu nhé. :wink: