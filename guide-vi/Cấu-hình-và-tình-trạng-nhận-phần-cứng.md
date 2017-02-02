## 1. Thông tin chungLaptop Asus K501L có 2 model là K501LX và K501LB. Chúng chỉ khác nhau ở một điểm duy nhất là card đồ họa rời (K501LX dùng nVidia GTX 950M, còn K501LB dùng nVidia 940M), còn lại các phần cứng khác là hoàn toàn giống nhau. Trong mỗi model lại có các phiên bản ứng với các tùy chọn về phần cứng như sau:

- CPU: Intel Core i7-5500U, i5-5200U và i3-5010U. Cả 3 CPU này đều thuộc kiến trúc Broadwell và có chung GPU tích hợp Intel HD Graphics 5500.- HDD: từ 500GB đến 1TB.- SSD: Có/không (chuẩn M.2).- WiFi: Atheros AR9485 802.11b/g/n hoặc Intel Dual Band Wireless-AC 7260.

Ví dụ như phiên bản máy mình là K501LX - DM083D thì trang bị CPU i7-5500U, HDD 500GB, WiFi Atheros AR9485 và không có SSD (sau đó mình phải tự lắp thêm).Mình sẽ cố gắng support tất cả các phiên bản của dòng K501L ở trong guide này, và để làm được điều đó thì mình rất mong nhận được ý kiến phản hồi từ các bạn.## 2. Cấu hình chi tiết và khả năng nhận diện
#### CPU* Model: Intel Core i7-5500U, i5-5200U hoặc i3-5010U.
* Tình trạng:	- Speedstep nhận đủ P-State.	- CPU/iGPU có thể giảm xung nhịp xuống 800MHz/600MHz ở trạng thái nghỉ.
* Phương thức:	- Dùng SSDT.aml tạo bởi script ssdtPRGen.sh của Pike R. Alpha.	- Cài X86PlatformPlugin\_Broadwell.kext và AppleGraphicsPowerManagement\_Broadwell.kext để giảm xung nhịp CPU/iGPU.#### Đồ họa tích hợp* Model: Intel HD Graphics 5500.* Tình trạng:
	- Nhận full QE/CI, tín hiệu hiển thị tốt.	- Xuất HDMI ngon lành.
* PHương thức:	- Chỉnh Pre-DVMT Allocated trong BIOS lên 64/128MB.	- Inject ig-platform-id = 0x16260006 trong config.plist.
#### Đồ họa rời* Model: nVidia GeForce GTX 950M.* Tình trạng: do công nghệ đồ họa kép nVidia Optimus không được OS X hỗ trợ nên mình chọn tắt card rời để tiết kiệm pin.* Phương thức: Dùng SSDT có chứa patch tắt card rời.#### Màn hình* Model: LCD 15.6", độ phân giải 1920x1080, kết nối eDP.* Tình trạng:
	- Nhận full độ phân giải, chỉnh được độ sáng.
	- Hỗ trợ HiDPI và Splendid Color Profile.* Phương thức:	- Cài IntelBacklight.kext để nhận chỉnh độ sáng.	- Dùng SwitchResX hoặc DisableMonitor nếu muốn chuyển sang 1280x720 HiDPI.	- Xuất color profile tương ứng với màn hình từ Splendid Utility.#### LAN* Model: Realtek RTL8111 Gigabit Ethernet.* Tình trạng: Nhận, kết nối mạng ngon lành.* Phương thức: Cài RealtekRTL8111.kext#### Wi-Fi* Model: Atheros AR9485 802.11b/g/n hoặc Intel Dual Band Wireless-AC 7260.* Tình trạng: Cả 2 model card WiFi gốc đều không được macOS hỗ trợ, phải thay bằng card khác (mình thay bằng Dell Wireless DW1702).* Phương thức (dành cho card Dell DW1702): Dùng SSDT có chứa patch để fake ID card WiFi. Nhận native bởi macOS.#### Bluetooth* Model: Dell Wireless DW1702 - chip bluetooth Atheros AR3011 (thay thế).* Tình trạng: Nhận, truyền dữ liệu ngon lành.* Phương thức: Nhận native bởi macOS. Cài BTFirmwareUploader.kext để nạp firmware khi khởi động.#### Webcam* Model: USB2.0 VGA UVC Webcam.* Tình trạng: Nhận, quay video ngon lành.* Phương thức: Nhận native bởi macOS. Có thể cài CustomPeripheral.kext để fake thành FaceTime HD Camera.
#### Đầu đọc thẻ nhớ* Model: Realtek USB2.0 SD Card Reader.* Tình trạng: Không hoạt động (nhận nhưng không được cấp nguồn).#### Âm thanh* Model: Realtek ALC233 + Intel HDMI Audio.
* Tình trạng:	- Nhận speaker, headphone và internal mic.
	- External mic (qua combo jack) không nhận.	- Nhận HDMI Audio.* Phương thức:	- Realtek ALC233:
		+ Cài AppleHDARealtekALC233.kext.
		+ Inject layout-id = 3 trong config.plist.
		+ Patch AppleHDA.kext on-the-fly trong config.plist.	- Intel HDMI audio:
		+ Bật UseIntelHDMI trong config.plist.
		+ Patch AppleIntelBDWFramebuffer.kext on-the-fly trong config.plist để sửa cổng kết nối về HDMI.	- Cài CodecCommander.kext để enable lại âm thanh sau khi sleep.#### USB* Model: Intel 9 Series USB (2 cổng USB 3.0 Port + 2 cổng USB 2.0).* Tình trạng:
	- Nhận đủ 4 cổng, full speed USB 3.0.
	- Không bị lỗi instant wake (vừa vào chế độ sleep thì máy bật trở lại).
* Phương thức:	- Thêm DSDT patch vào config.plist để rename EHCx thành EH0x.	- Inject thuộc tính USB trong config.plist.	- Dùng SSDT có chứa patch để fix lỗi instant wake.#### Pin* Model: Pin Li-Ion 3 Cell 48Wh (dùng khoảng 4 - 6 tiếng).* Tình trạng: Nhận thông số, trạng thái pin đầy đủ.* Phương thức: Cài ACPIBatteryManager.kext + dùng SSDT có chứa patch pin.#### Touchpad* Model: ELAN Touchpad với ASUS Smart Gesture.* Tình trạng: Nhận, hỗ trợ các cử chỉ đa điểm (tối đa 5 ngón).* Phương thức: Cài ApplePS2SmartTouchpad.kext.#### Bàn phím* Model: Bàn phím full-size, các phím chức năng chuẩn ASUS, có backlit.* Tình trạng:
	- Nhận full các phím thường cũng như phím chức năng.
	- Nhận backlit 16 mức sáng (so với 4 mức thông thường trên Windows).* Phương thức: Cài ApplePS2SmartTouchpad.kext + AsusNBFnKeys.kext + dùng SSDT có chứa patch hotkey + backlit.#### Sleep/Wake* Tình trạng: Sleep/Wake OK (delay khoảng 10-15 giây trước khi vào chế độ sleep).

