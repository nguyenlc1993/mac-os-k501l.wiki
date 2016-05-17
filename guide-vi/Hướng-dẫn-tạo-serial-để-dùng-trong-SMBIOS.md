SMBIOS (System Management BIOS) là một tập hợp các bảng dữ liệu có nhiệm vụ mô tả hệ thống máy bạn (VD: model, serial, thông tin CPU, RAM, v.v.). Một số thông tin quan trọng trong SMBIOS có thể kể đến như:

Thuộc tính SMBIOS | Ý nghĩa | Ví dụ trên máy K501LX | Ví dụ trên máy Mac
--- | --- | --- | ---ProductName | Model máy | K501LX | MacBookPro12,1Manufacturer | Nhà sản xuất | ASUSTek Inc. | Apple Inc.SerialNumber | Serial của máy (in ở mặt đáy) | F7N0CX123456789 | C02PP2V8FVH8Family | Dòng sản phẩm | K-Series | MacBook ProSmUUID | UUID (Unique Universal Identifier) của máy | 078CE464-5BAD-4493-9995-5A123A5C8F37 | 25EF0280-EC82-42B0-8FB6-10ADCCC67C02Board-ID | ID của mainboard | K501LX | Mac-E43C1C25D4880AD6BoardSerialNumber | Serial của mainboard | BSN12345678901234567 | C0251830058GDVN1K

Để làm cho máy bạn trông giống như máy Mac, Chameleon/Clover cho phép  bạn nạp các thông tin SMBIOS từ file cấu hình, cụ thể với Clover là mục SMBIOS trong config.plist. Các giá trị SMBIOS nên được giữ nguyên không đổi qua các lần cài đặt và được tạo ra một cách duy nhất ứng với máy bạn, nếu không thì một số dịch vụ của Apple mà có kiểm tra thông tin máy bạn như iCloud, iMessage và FaceTime có thể sẽ không hoạt động. Các thuộc tính SMBIOS có ảnh hưởng đến các dịch vụ trên bao gồm:

Tên | Thuộc tính trong config.plist | Độ dài | Chi tiết
--- | --- | --- | ---System Serial | SMBIOS -> SerialNumber | 13 kí tự chữ cái hoặc số có quy tắc | Thuộc tính này là serial của máy Mac, được hiển thị trong mục _About this Mac -> Serial Number_ hoặc _System Information -> Hardware Overview -> Serial number (system)_. Cấu trúc của system serial bao gồm nơi sản xuất, thời điểm sản xuất, mã số sản phẩm và model máy. Serial của máy có ảnh hưởng đến hoạt động của dịch vụ iCloud.Board Serial (hay MLB serial) | SMBIOS -> BoardSerialNumber hoặc RtVariables -> MLB (cái sau ưu tiên cao hơn) | 17 kí tự chữ cái hoặc số có quy tắc | Thuộc tính này là serial của logic board máy Mac, được lấy từ SMBIOS và lưu trữ trong NVRAM. Cấu trúc của board serial bao gồm nơi sản xuất, thời điểm sản xuất, mã số sản phẩm và mã EEE. Mỗi máy cần có một giá trị riêng và hợp chuẩn để dịch vụ iMessage/FaceTime có thể hoạt động.ROM | RtVariables -> ROM (ưu tiên thay cho ROM mặc định lấy từ SmUUID) | 12 kí tự hex | Giá trị ROM của máy Mac được lấy từ địa chỉ MAC của FireWire/Thunderbolt. 6 kí tự đầu là một tiền tố địa chỉ MAC của Apple, còn 6 kí tự sau thì tùy ý. Thông thường nếu không quy định ROM trong config.plist, Clover sẽ dùng 12 ký tự cuối của UUID làm giá trị ROM. Mỗi máy cần có một giá trị riêng để dịch vụ iMessage/FaceTime có thể hoạt động.System UUID | SMBIOS -> SmUUID hoặc SystemParameters -> CustomUUID (cái sau ưu tiên cao hơn) | 32 kí tự hex chia làm 5 nhóm | Thuộc tính này là UUID máy Mac, và là duy nhất cho mỗi máy. Khi bạn đăng nhập iMessage lần đầu, UUID sẽ được lưu trên server Apple và gắn với Apple ID của bạn. Việc này nhằm mục đích ngăn không cho dùng cùng một cặp MLB + ROM trên nhiều máy khác nhau.Platform UUID | | 32 kí tự hex chia làm 5 nhóm | Thuộc tính này không có trong config.plist mà được tạo bởi Mac OS X từ tất cả các thuộc tính ở trên, và là duy nhất cho mỗi máy. Nó có thể được tìm thấy ở mục _System Information -> Hardware Overview -> Hardware UUID_.

Tại thời điểm viết bài, cộng đồng Hackintosh đã tìm ra cấu trúc của một system serial hợp chuẩn, còn cấu trúc của MLB serial thì vẫn chỉ ở mức giả thiết. Tuy vậy, Apple dường như không còn kiểm tra MLB serial và ROM một cách nghiêm ngặt nữa, cho nên MLB serial tạo bởi các tool được chia sẻ trên Internet hiện nay có thể hoạt động tốt với iMessage/FaceTime. Tuy vậy khả năng cao là bạn vẫn phải liên hệ với Apple Support để đưa MLB và ROM của máy bạn vào danh sách ngoại lệ.Trong gói cài đặt này có bao gồm 2 script Python dùng để tạo system serial và board serial cho 2 model máy Mac là MacBookPro12,1 và MacBookAir7,2. Tùy theo việc bạn thích sử dụng model Mac nào mà bạn sẽ phải chạy script tương ứng. Trong tương lai có thể mình sẽ viết lại script bằng ngôn ngữ Swift và phát triển thêm để script có thể tạo serial cho mọi model máy Mac.

Cần phải lưu ý rằng thuật toán tạo serial của script dựa trên những kiến thức và khám phá được chia sẻ trên trang [Pattern of MLB (Main Logic Board)](http://www.insanelymac.com/forum/topic/303073-pattern-of-mlb-main-logic-board/) trên InsanelyMac, cũng như giả thiết của riêng mình về cấu trúc của MLB serial. Vì vậy mình không bảo đảm rằng MLB serial tạo bởi script của mình là hợp chuẩn 100%, nhưng mình hi vọng rằng nó sẽ giúp iMessage/FaceTime hoạt động trên máy bạn.

Nếu những điều mình viết ở trên có chỗ không rõ ràng, hoặc bạn muốn hiểu rõ tường tận cách kích hoạt iMessage/FaceTime trên Hackintosh, vui lòng truy cập vào thread [How to fix iMessage](http://www.tonymacx86.com/threads/how-to-fix-imessage.110471/).

Các bước tạo serial bằng script như sau:

**Bước 1:** Mở Terminal và chạy script bằng câu lệnh:
	python [đường dẫn tới SerialGen_xxx.py]
	
Chẳng hạn nếu bạn giải nén gói cài đặt ra Desktop và bạn muốn tạo serial cho model MacBookPro12,1, thì câu lệnh để chạy script sẽ có dạng như sau:

	python ~/Desktop/el-capitan-k501lx/Config/SerialGen/SerialGen_MBP121.py

**Bước 2:** Trong Phase 1, script sẽ tạo ra 5 system serial ứng với  model Mac mà bạn chọn. Làm theo chỉ dẫn để kiểm tra xem serial nào chưa được dùng cho máy Mac thật và có thể dùng được cho máy Hackintosh của bạn. Sau đó nhập chỉ số của serial mà bạn chọn và bấm Enter để chuyển sang Phase 2.

**Bước 3:** Trong Phase 2, script sẽ tạo ra 5 board serial ứng với system serial mà bạn chọn lúc trước. Cả 5 serial đều được tạo ra bởi cùng một thuật toán nên bạn chỉ cần chọn cái nào mà bạn thích là được.

**Bước 4:** Trong Phase 3, script sẽ hỏi bạn có muốn tạo config.plist ở ngoài Desktop không. Chọn YES, script sẽ tạo file config.plist chứa thông tin SMBIOS cho model Mac mà bạn chọn rồi kết thúc.

**Bước 5:** Mở file _config.plist_ của bạn trong _/EFI/CLOVER_ và file _config.plist_ được tạo ra trên Desktop. Sau đó chép đè mục SMBIOS trong _config.plist_ tạo bởi script thay cho mục SMBIOS trong _config.plist_ của bạn.

**Bước 6:** Nếu bạn muốn dùng một UUID khác thay vì UUID của máy bạn thì làm như sau:

- Mở Terminal, chạy lệnh _uuidgen_ vài lần để tạo UUID ngẫu nhiên.
- Áp dụng UUID mà bạn đã tạo vào thuộc tính _config.plist -> SMBIOS -> SmUUID_.

Do SMBIOS của máy ASUS K501LX không gặp lỗi SId (System UUID thay đổi sau mỗi lần khởi động lại máy) nên không cần phải dùng custom UUID, trừ khi mà bạn cài nhiều bản OS X trên ổ cứng và mỗi bản dùng một bộ serial khác nhau.

**Bước 7:** Sau khi chỉnh sửa xong, bạn lưu file _config.plist_ lại và tạo một bản backup để sau này nếu có cài đặt lại thì vẫn dùng bộ serial cũ.