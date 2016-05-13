##1. Thông tin chung:- Model: ASUS K501LX - DM083D- Nền tảng: Broadwell- Kiểu dáng: Portable
	+ Trọng lượng: 2.0kg
	+ kích thước: 382 x 255 x 21.7 mm- Website: <https://www.asus.com/vn/Notebooks/K501LX/>Các phiên bản của ASUS K501LX khác nhau ở một số điểm như sau:- CPU: i7 - 5500U, i5 - 5200U và i3-5010U (đều có chung iGPU Intel HD 5500).- HDD: từ 500GB đến 1TB.- SSD: Có/không (chuẩn M.2).- WiFi: Atheros AR9485 802.11b/g/n hoặc Intel Dual Band Wireless-AC 7260.Mình sẽ cố gắng support tất cả các phiên bản ở trong guide này, và để làm được điều đó thì mình rất cần ý kiến phản hồi từ các bạn.##2. Cấu hình chi tiết và khả năng nhận diện:
#### CPU* Model: Intel Core i7-5500U @ 2.4GHz (TurboBoost 3.0 GHz).
* Tình trạng:	- Speedstep nhận đủ P-State.	- CPU/iGPU có thể giảm xung nhịp xuống 800MHz/600MHz ở trạng thái nghỉ.
* Phương thức:	- Dùng SSDT.aml tạo bởi script ssdtPRGen.sh của Pike R. Alpha.	- Cài X86PlatformPlugin\_K501LX.kext và AppleGraphicsPowerManagement\_K501LX.kext để giảm xung nhịp CPU/iGPU.#### Đồ họa tích hợp* Model: Intel HD Graphics 5500.* Tình trạng:
	- Nhận full QE/CI, tín hiệu hiển thị tốt.	- Xuất HDMI ngon lành.
* PHương thức:	- Chỉnh Pre-DVMT Allocated trong BIOS lên 64/128MB.	- Inject ig-platform-id = 0x16160002 trong config.plist hoặc DSDT.
	- Patch AppleIntelBDWFramebuffer.kext on-the-fly trong config.plist để:
		+ Sửa cổng kết nối về HDMI.
		+ Khắc phục vấn đề màn hình đen khi sleep.
		+ Khắc phục vấn đề màn hình đen khi rút cáp HDMI.#### Đồ họa rời* Model: nVidia GeForce GTX 950M.* Trạng thái: do công nghệ đồ họa kép nVidia Optimus không được OS X hỗ trợ nên mình chọn tắt card rời để tiết kiệm pin.* Phương thức: Patch DSDT để tắt card rời.#### Màn hình* Model: LCD 15.6", độ phân giải 1920x1080, kết nối eDP.* Trạng thái:
	- Nhận full độ phân giải, chỉnh được độ sáng.
	- Hỗ trợ HiDPI và Splendid Color Profile.* Phương thức:	- Cài IntelBacklight.kext + patch DSDT để nhận chỉnh độ sáng.	- Dùng SwitchResX nếu muốn chuyển sang 1280x720 HiDPI.	- Xuất color profile tương ứng với màn hình từ Splendid Utility.#### Ổ cứng* Model:
	- Seagate HDD 500GB 5400rpm.	- Samsung SSD 850 EVO M2 256GB.* Trạng thái: Nhận cả 2 ổ cứng, hỗ trợ TRIM cho SSD.* Phương thức: Patch IOAHCIBlockStorage on-the-fly trong config.plist để bật TRIM.#### LAN* Model: Realtek RTL8111 Gigabit Ethernet.* Trạng thái: Nhận, kết nối mạng ngon lành.* Phương thức: Cài RealtekRTL8111.kext#### Wi-Fi* Model:
	- Qualcomm Atheros AR9485 (đi kèm máy).
	- Dell Wireless DW1702 - chip Atheros AR9285 (thay thế).* Trạng thái: Card gốc không nhận. Card thay thế thì nhận.* Phương thức (dành cho card Dell DW1702):	- Cài AtherosARPT.kext để nhận Wi-Fi.	- Mod ROM để fix warning ATHR: Unknown Locale 60.#### Bluetooth* Model: Dell Wireless DW1702 - chip bluetooth Atheros AR3011 (thay thế).* Trạng thái: Nhận, truyền dữ liệu ngon lành.* Phương thức:	- Nhận native bởi OS X.	- Cài BTFirmwareUploader.kext để nạp firmware khi khởi động.#### Webcam* Model: USB2.0 VGA UVC Webcam.* Trạng thái: Nhận, quay video ngon lành.* Phương thức:	- Nhận native bởi OS X.	- Cài CustomPeripheral.kext để fake thành FaceTime HD Camera.
#### Card Reader* Model: Realtek USB2.0 SD Card Reader.* Trạng thái: Không hoạt động (nhận nhưng không được cấp nguồn). * Phương thức: Có thể là route các cổng USB2.0 sang EHCI controller (chưa test).#### Audio* Model:
	- Realtek ALC233.
	- Intel HDMI Audio.
* Trạng thái:	- Nhận speaker, headphone và internal mic.
	- External mic (qua combo jack) không nhận.	- Nhận HDMI Audio.* Phương thức:	- Realtek ALC233:
		+ Cài AppleHDARealtekALC233.kext.
		+ Nạp layout-id = 3 trong config.plist hoặc DSDT.
		+ Patch AppleHDA.kext on-the-fly trong config.plist.	- Intel HDMI audio:
		+ Nạp layout-id = 3, hda-gfx = onboard-1 trong device HDAU và IGPU.
		+ Patch AppleIntelBDWFramebuffer on-the-fly trong config.plist.	- Cài CodecCommander.kext để enable lại âm thanh sau khi sleep.#### USB* Model: Intel 9 Series USB (2 cổng USB 3.0 Port + 2 cổng USB 2.0).* Trạng thái:
	- Nhận đủ 4 cổng, full speed USB 3.0.
	- Không bị lỗi instant wake (vừa vào chế độ sleep thì máy bật trở lại).
* Phương thức:	- Thêm DSDT patch vào config.plist để rename EHCx thành EH0x.	- Nạp thuộc tính USB vào config.plist.	- Patch DSDT để fix lỗi instant wake.#### Pin* Model: Pin Li-Ion 3 Cell 48Wh (dùng khoảng 4 - 6 tiếng).* Trạng thái: Nhận thông số, trạng thái pin đầy đủ.* Phương thức: Cài ACPIBatteryManager.kext + patch DSDT.#### Touchpad* Model: ELAN Touchpad với ASUS Smart Gesture.* Trạng thái: Nhận, hỗ trợ các cử chỉ đa điểm (tối đa 5 ngón).* Phương thức: Cài ApplePS2SmartTouchpad.kext.#### Bàn phím* Model: Bàn phím full-size, các phím chức năng chuẩn ASUS, có backlit.* Trạng thái:
	- Nhận full các phím thường cũng như phím chức năng.
	- Nhận backlit 16 mức sáng (so với 4 mức thông thường trên Windows).* Phương thức: Cài ApplePS2SmartTouchpad.kext + AsusNBFnKeys.kext + patch DSDT.#### Sleep/Wake* Trạng thái: Sleep/Wake OK (delay khoảng 10-15 giây trước khi vào chế độ sleep).
#### iMessage/Facetime* Trạng thái: Đang test.* Phương thức: Dùng script SerialGen.py để tạo bộ serial cho SMBIOS.