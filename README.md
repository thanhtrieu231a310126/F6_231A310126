# Lab F6 – Dialog, SnackBar, Menu & khung điều hướng Flutter

**Môn:** INT4211 – Lập trình trên các thiết bị di động
**Họ tên:** Nguyễn Thị Thanh Triều · **MSSV:** 231A310126 · **Lớp:** [VHU-261] LTDD
**Project:** `f6_congviec` · Flutter Material 3

App Công việc dựng bằng một `Scaffold` duy nhất: AppBar có PopupMenuButton ba chấm (ẩn/hiện việc đã xong, xóa các việc đã xong), NavigationDrawer và NavigationBar dùng chung biến `_tab`, FAB thêm việc. Dialog xác nhận xóa trả kết quả bằng `await showDialog<bool>` và xử lý null, dialog nhập liệu validate không đóng khi sai, SnackBar HOÀN TÁC trả việc về đúng vị trí cũ, bottom sheet hành động cho từng dòng.

Bài nâng cao: NC1 `IndexedStack` giữ trạng thái từng tab; NC3 chế độ tối bằng Switch ở tab Cài đặt, `themeMode` giữ ở widget gốc.

Báo cáo chi tiết: xem `BAO_CAO_F6.md`.
