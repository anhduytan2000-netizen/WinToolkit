# WinToolkit (All-in-One)(đang sửa lỗi )

## Giới thiệu
**WinToolkit** là công cụ PowerShell tích hợp nhiều tiện ích bảo trì, dọn dẹp, kiểm tra phần cứng/bản quyền và tùy biến giao diện Windows 10/11 trong một menu dòng lệnh duy nhất.

### Các nhóm tính năng chính
- **Tiện ích hệ thống (`C1` – `C6`, `B`):**
  - `[C1]` **Dọn rác 13 bước:** Xóa file tạm người dùng/hệ thống, cache trình duyệt (Chrome, Edge, Brave), cache Windows Update, Crash Dumps, Delivery Optimization, cache ảnh thu nhỏ/Store, làm mới DNS, chạy Disk Cleanup và có bước hỏi xác nhận riêng cho `Prefetch`, `Windows.old`, `Thùng rác`, `Hibernate & Fast Startup`.
  - `[C2]` **Cài app nhanh qua `winget`:** Hỗ trợ cài lẻ hoặc cài toàn bộ gói phần mềm phổ biến (`7-Zip`, `VLC`, `Brave`, `PowerToys`, `Git`).
  - `[C3]` **Fix Wi-Fi & Sửa lỗi hệ thống:** Đặt lại Winsock/IP, làm mới DNS, khởi động lại card Wi-Fi và chạy `DISM /RestoreHealth` kèm `sfc /scannow`.
  - `[C4]` **Kiểm tra bản quyền & Mainboard:** Hiển thị thông tin OS, Mainboard, BIOS và trạng thái kích hoạt Windows/Office (ẩn bớt ký tự key để bảo mật).
  - `[C5]` **Kiểm tra phần cứng:** Xem nhanh thông số CPU, RAM, GPU, ổ cứng (dung lượng & trạng thái sức khỏe), Mainboard, BIOS và Pin.
  - `[C6]` **Ẩn tên icon Desktop:** Tạo shortcut tên rỗng bằng ký tự Unicode không hiển thị (`U+200B`) cho các tệp `.lnk` trên màn hình nền.
  - `[B]` **Bỏ qua kiểm tra cấu hình Windows 11:** Ghi khóa Registry `LabConfig` và `MoSetup` để bỏ qua kiểm tra TPM, RAM, CPU và Secure Boot.
- **Giao diện & Màu sắc (`1` – `6`):** Chuyển chế độ Sáng/Tối, bật/tắt hiệu ứng trong suốt, đổi Accent Color theo mã HEX, bật/tắt màu nhấn trên Title Bar/Taskbar và đổi hình nền Desktop.
- **Taskbar & Explorer (`7` – `12`):** Đổi vị trí Taskbar (Trái/Giữa), ẩn/hiện Task View, bật/tắt giây trên đồng hồ, bật menu chuột phải cổ điển trên Windows 11, hiện đuôi file & file ẩn, hiện icon `This PC`.
- **Hệ thống & Tối ưu (`13` – `17`):** Bật/tắt Snap Layouts, tắt dịch vụ Telemetry (`DiagTrack`), mở khóa gói nguồn `Ultimate Performance`, chỉnh hiệu ứng hiển thị sang `Best Performance` và tắt gợi ý tìm kiếm Bing.
- **Tác vụ nhanh (`P`, `A`, `R`):** Tạo điểm khôi phục hệ thống (`System Restore Point`), chạy nhanh bộ tùy chỉnh khuyên dùng (`2, 4, 9, 10, 11, 12, 14, 17`) và khởi động lại `explorer.exe` để áp dụng thay đổi giao diện.

---

## Lưu ý
- **Bắt buộc quyền Administrator:** Script có khai báo `#Requires -RunAsAdministrator`, vì vậy phải mở PowerShell/Windows Terminal bằng quyền quản trị viên mới chạy được.
- **Tạo điểm khôi phục trước khi chỉnh sửa:** Nên bấm `[P]` để tạo **System Restore Point** trước khi thực hiện dọn dẹp sâu (`C1`), chạy bộ tối ưu (`A`) hoặc can thiệp Registry (`B`).
- **Cẩn trọng khi xác nhận trong mục `[C1]`:**
  - Xóa `Windows.old` và dọn sạch `Thùng rác` sẽ **không thể khôi phục lại**.
  - Xóa `Prefetch` có thể khiến ứng dụng mở chậm hơn ở lần chạy kế tiếp.
  - Tắt `Hibernate` sẽ xóa tệp `hiberfil.sys` và vô hiệu hóa chế độ ngủ đông cùng Fast Startup.
- **Yêu cầu khi cài ứng dụng (`[C2]`):**
  - Cần có sẵn công cụ `winget` (gói *App Installer* từ Microsoft Store) và kết nối Internet.
  - Không dùng `winget` trong **Windows Sandbox** vì trình quản lý gói này chỉ hoạt động ổn định trên máy thật.
- **Lưu ý về bỏ qua kiểm tra Windows 11 (`[B]`):** Lệnh chỉ hỗ trợ bỏ qua kiểm tra TPM, RAM, CPU và Secure Boot; khi cài mới Windows 11 vẫn cần chuẩn khởi động **UEFI/GPT** phù hợp.
- **Áp dụng thay đổi giao diện:** Một số mục chỉnh sửa Taskbar/Explorer cần bấm `[R]` (khởi động lại Explorer) hoặc đăng xuất/khởi động lại máy để thấy hiệu lực ngay.

---

## Hướng dẫn sử dụng

### Cách 1: Chạy trực tiếp bằng PowerShell (Khuyên dùng)
Lệnh dưới đây có kèm tham số ngẫu nhiên `?v=` để luôn tải bản `code` mới nhất từ GitHub mà không bị dính cache cũ:

1. Mở **Windows Terminal** hoặc **PowerShell** với quyền **Administrator**.
2. Dán toàn bộ lệnh sau và nhấn **Enter**:
   ```powershell
      $r = Get-Random; irm ("https://raw.githubusercontent.com/anhduytan2000-netizen/WinToolkit/main/code?v=" + $r) | iex
   ```
3. Nhập mã chức năng tương ứng trên menu (ví dụ: `C1`, `C4`, `10`, `A`, `P`...) và nhấn **Enter**.
4. Sau khi chỉnh giao diện, nhập `R` để khởi động lại Explorer nếu thay đổi chưa hiển thị ngay.

### Cách 2: Tải về máy và chạy ngoại tuyến
1. Tải tệp `code` từ repository [anhduytan2000-netizen/WinToolkit](https://github.com) về máy và đổi tên thành `WinToolkit.ps1`.
2. Mở **PowerShell (Administrator)** tại thư mục chứa tệp và chạy:
   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   .\WinToolkit.ps1
   ```

### Xử lý lỗi nhanh
- **Báo lỗi không đủ quyền khi mở script:** Đóng cửa sổ hiện tại, chuột phải vào PowerShell/Terminal và chọn **Run as administrator**.
- **Lỗi chặn chạy script (`ExecutionPolicy`):** Chạy `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` trước khi mở tệp `.ps1`.
- **Mục `[C2]` báo thiếu `winget`:** Cập nhật hoặc cài đặt **App Installer** từ Microsoft Store rồi thử lại.
