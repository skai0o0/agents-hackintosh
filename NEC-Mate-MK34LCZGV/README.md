# NEC Mate MK34LCZGV

EFI OpenCore đang chạy macOS Tahoe trên máy này, khởi động từ SSD không cần USB.

> **Trước khi dùng:** `EFI/OC/config.plist` chỉ chứa serial, MLB, UUID và ROM giả. Xem mục [Điền SMBIOS](#điền-smbios).

## Thông số

| Thành phần | Chi tiết | PCI ID |
| --- | --- | --- |
| Máy | NEC Mate MK34LCZGV (type MC), bo mạch có subsystem ID Lenovo `17aa:310f` | |
| Chipset | Intel B250 | `8086:a2c8` |
| CPU | Intel Core i3-7100T, 2 nhân 4 luồng, 3.40 GHz (Kaby Lake) | |
| GPU | Intel HD Graphics 630 | `8086:5912` |
| RAM | 8 GB DDR4-2400 (2 x 4 GB) | |
| SSD | PNY CS1031 256 GB, NVMe PCIe 3.0 x4 | `1987:5013` |
| LAN | Intel I219-V | `8086:15b8` |
| WiFi / Bluetooth | Intel Wireless-AC 7260 | `8086:08b1` |
| Âm thanh | Realtek ALC294 (`10ec:0294`, revision `100004`) | `8086:a2f0` |

## Phần mềm

| | |
| --- | --- |
| macOS | Tahoe 26.7.5 (25G450) |
| OpenCore | 1.0.8 |
| SMBIOS | `iMac20,1` |
| SIP | Bật |
| `SecureBootModel` | `Disabled` |
| boot-args | `-v keepsyms=1 debug=0x100 alcid=12 shda-lang=en igfxonln=1` |

`-v keepsyms=1 debug=0x100` chỉ để gỡ lỗi, có thể bỏ nếu không muốn thấy chữ chạy lúc khởi động.

## Trạng thái

Kiểm tra ngày 23/12/2026.

| Tính năng | Trạng thái |
| --- | --- |
| Đồ họa HD 630 | Chạy, Metal 3, 1920x1080 @ 200 Hz qua DisplayPort |
| Ethernet | Chạy, 1 Gb/s |
| Âm thanh qua DisplayPort | Chạy. macOS không chỉnh được volume của đầu ra này, dùng nút trên màn hình |
| Loa trong máy | macOS nhận là Built-in Output, có thanh volume |
| WiFi | Kết nối được qua HeliPort. Máy thử chưa gắn ăng-ten nên sóng rất yếu |
| Bluetooth | Tắt. Ba kext Bluetooth có sẵn nhưng `Enabled = false` vì từng gây crash trên Tahoe |
| AirDrop, Handoff | Không hoạt động với card 7260 và `itlwm` |
| Ổ SATA | Bị ẩn khỏi macOS, xem bên dưới |
| Sleep, line-in, map cổng USB | Chưa kiểm tra |

## Kext

| Kext | Phiên bản | Bật |
| --- | --- | --- |
| [Lilu](https://github.com/acidanthera/Lilu) | 1.7.2 | Có |
| [VirtualSMC](https://github.com/acidanthera/VirtualSMC), SMCProcessor | 1.3.8 | Có |
| [WhateverGreen](https://github.com/acidanthera/WhateverGreen) | 1.7.1 | Có |
| [AppleALC](https://github.com/acidanthera/AppleALC) | 1.9.8 | Có |
| [SimpleHDA](https://github.com/laobamac/SimpleHDA) | 1.0.3 | Có, từ Darwin 25 |
| IntelMausiEthernet | 3.0.1 | Có |
| RealtekRTL8111 | 3.0.0 | Có, máy này không cần |
| [itlwm](https://github.com/OpenIntelWireless/itlwm) | 2.3.0 | Có |
| [NVMeFix](https://github.com/acidanthera/NVMeFix) | 1.1.3 | Có |
| [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), IntelBTPatcher | 2.4.0 | Không |
| BlueToolFixup | 2.7.2 | Không |

## Cấu hình đáng chú ý

**Đồ họa.** `AAPL,ig-platform-id` = `00001259`, `device-id` = `12590000`, `framebuffer-stolenmem` 19 MB, `framebuffer-fbmem` 9 MB.

**Âm thanh.** macOS 26 đã bỏ `AppleHDA.kext`, nên AppleALC đứng một mình không có tác dụng. SimpleHDA khôi phục driver này, AppleALC vá codec với `alcid=12` (layout của Lenovo M710Q, cùng codec ALC294). SimpleHDA cần `Kernel → Quirks → DisableLinkeditJettison = true`. Đã có [báo cáo treo hoặc panic lúc khởi động](https://github.com/laobamac/SimpleHDA/issues/15) trên một máy khác, nên hãy giữ một USB có EFI không bật SimpleHDA.

**WiFi.** `itlwm` hiện ra như một card Ethernet. Cần cài [HeliPort](https://github.com/OpenIntelWireless/HeliPort) để chọn mạng.

**Ổ SATA.** `DeviceProperties` gán ID giả cho controller `PciRoot(0x0)/Pci(0x17,0x0)` để tránh xóa nhầm ổ SATA khi cài macOS. Xóa mục này nếu muốn dùng ổ SATA trong macOS.

**Menu chế độ 1/2/3.** Các mục này trong `Misc → Tools` đã tắt. Chúng chỉ dùng với USB cài đặt.

## Điền SMBIOS

1. Tạo serial, MLB và UUID cho `iMac20,1` bằng [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).
2. Điền vào `PlatformInfo → Generic` trong `EFI/OC/config.plist`: `SystemSerialNumber`, `MLB`, `SystemUUID`, và `ROM` (địa chỉ MAC của card LAN).
3. Không đưa file đã điền lên nơi công khai.

## Cài lên SSD

1. Trong BIOS (F2): tắt Secure Boot, Fast Boot và CSM, đặt SATA ở AHCI.
2. Tìm phân vùng EFI của SSD bằng `diskutil list`. Các lệnh dưới dùng `disk0s1`, thay lại nếu máy bạn khác.
3. Sao lưu EFI cũ nếu có, rồi chép:

   ```bash
   sudo diskutil mount disk0s1
   sudo cp -RX EFI /Volumes/EFI/
   sudo diskutil unmount disk0s1
   ```

4. Rút USB và khởi động lại. Nhấn F12 để chọn ổ nếu máy không tự vào OpenCore.

## Nguồn

[OpenCore](https://github.com/acidanthera/OpenCorePkg) và các kext thuộc về tác giả tương ứng, theo giấy phép của từng dự án.
