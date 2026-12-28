# Báo cáo Lab F6 – Dialog, SnackBar, Menu & khung điều hướng Flutter

**Môn:** INT4211 – Lập trình trên các thiết bị di động
**Họ tên:** Nguyễn Thị Thanh Triều · **MSSV:** 231A310126 · **Lớp:** [VHU-261] LTDD
**Repo:** https://github.com/thanhtrieu231a310126/F6_231A310126

## 1. Sản phẩm

App Công việc trong một file `lib/main.dart`: model `CongViec` bất biến + copyWith, khung `HomeShell` là một `Scaffold` gồm AppBar (PopupMenuButton lọc/xóa việc đã xong), NavigationDrawer có header tên/email, NavigationBar ba tab dùng chung biến `_tab` với Drawer, FAB chỉ hiện ở tab Công việc. Chạm một dòng mở bottom sheet hành động, giữ lâu mở dialog xác nhận xóa nêu tên việc, xóa xong SnackBar HOÀN TÁC chèn lại đúng vị trí cũ. Dialog thêm việc validate không để trống và chỉ đóng khi hợp lệ, controller dispose sau await. Tab Thống kê đếm việc đã xong trên tổng số kèm thanh tiến trình, tab Cài đặt có Switch hiện việc đã xong, xóa toàn bộ có hỏi lại, AboutListTile. Nâng cao: NC1 IndexedStack giữ trạng thái tab, NC3 chế độ tối.

Chưa chạy Flutter thật và chưa chạy `flutter analyze` (máy không có Flutter) nên chưa có ảnh chụp thật; bản Word nộp kèm có hình minh họa giao diện dự kiến vẽ theo đúng code, cột quan sát là kết quả kỳ vọng theo phân tích code.

## 2. Bảng 8 kịch bản kiểm thử

| # | Thao tác | Kết quả đúng phải thấy | Quan sát |
|---|---|---|---|
| 1 | Mở app, vuốt từ mép trái | Drawer trượt ra, có đủ ba mục và phần đầu hiện tên | Kỳ vọng: đúng, NavigationDrawer + UserAccountsDrawerHeader tên/email |
| 2 | Chọn Thống kê trong Drawer | Drawer tự đóng, sang tab Thống kê, thanh dưới cũng sáng mục đó | Kỳ vọng: đúng, chung biến _tab, Navigator.pop đóng Drawer |
| 3 | Bấm + rồi bấm Thêm khi để trống | Báo lỗi dưới ô nhập, hộp thoại không đóng | Kỳ vọng: đúng, validator và chỉ pop khi validate qua |
| 4 | Nhập tên việc rồi bấm Thêm | Việc mới nằm ở đầu danh sách | Kỳ vọng: đúng, insert(0, CongViec(tieuDe)) |
| 5 | Giữ lâu một dòng rồi bấm Xóa | Hộp thoại hỏi lại nêu đúng tên việc | Kỳ vọng: đúng, onLongPress mở _xacNhanXoa |
| 6 | Bấm HOÀN TÁC trên SnackBar | Việc trở lại đúng vị trí cũ | Kỳ vọng: đúng, giữ vị trí i và insert(i, cv) |
| 7 | Menu ⋮ → Ẩn việc đã xong | Chỉ còn việc chưa xong; tab Thống kê vẫn đếm đủ cả hai | Kỳ vọng: đúng, _hienThi lọc hiển thị, thống kê đếm trên _ds |
| 8 | Chạm ra ngoài hộp thoại xác nhận | Hộp thoại đóng, không xóa gì cả | Kỳ vọng: đúng, showDialog trả null, dongY ?? false |

## 3. Câu hỏi phân tích

**1. Vì sao tab Thống kê vẫn đếm đủ cả việc đã ẩn? Biến nào là dữ liệu gốc, biến nào là dữ liệu hiển thị?**
`_ds` là dữ liệu gốc chứa toàn bộ công việc; `_hienThi` là dữ liệu hiển thị suy ra từ `_ds` theo cờ `_hienDaXong`. Ẩn việc đã xong chỉ đổi cách lọc hiển thị ở tab Công việc, không xóa phần tử khỏi `_ds`. Tab Thống kê đếm trực tiếp trên `_ds` nên vẫn đủ cả việc đã ẩn. Tách gốc/hiển thị giúp lọc không làm mất dữ liệu, giống bài học danh sách gốc và danh sách lọc ở các lab trước.

**2. Nếu viết if (dongY) thay vì return dongY ?? false thì chuyện gì xảy ra? Trình phân tích báo gì?**
`showDialog<bool>` trả `Future<bool?>` vì chạm ra ngoài đóng hộp thoại cho kết quả null, nên `dongY` có kiểu `bool?`. Viết `if (dongY)` trình phân tích báo lỗi kiểu: điều kiện phải là bool nhưng nhận bool? (The condition can't be 'bool?' because it isn't a 'bool'). Phải xử lý null bằng `dongY ?? false` hoặc `if (dongY == true)`.

**3. Bỏ dòng kiểm tra mounted trong if (dongY && mounted) rồi chạy flutter analyze thì cảnh báo gì?**
Cảnh báo `use_build_context_synchronously`: dùng BuildContext sau một khoảng async gap mà không kiểm tra widget còn mounted. Sau `await`, màn hình có thể đã bị hủy; gọi `_xoa` dùng context qua ScaffoldMessenger lúc đó có thể lỗi hoặc tác động lên cây widget không còn tồn tại. Kiểm tra `mounted` bảo đảm State còn sống trước khi dùng context/setState. (Chưa chạy analyze thật trên máy này; đây là cảnh báo chuẩn của lint này theo tài liệu Flutter.)

## 4. Đối chiếu với Lab A11 (Android)

| Việc cần làm | Android (Java + XML) | Flutter (Dart) |
|---|---|---|
| Menu của màn hình | res/menu/*.xml + onCreateOptionsMenu | PopupMenuButton trong actions |
| Menu của một dòng | registerForContextMenu + ContextMenuInfo | showModalBottomSheet hoặc onLongPress |
| Hộp thoại xác nhận | AlertDialog.Builder + setPositiveButton | showDialog + AlertDialog + Navigator.pop |
| Nhận kết quả hộp thoại | Callback trong setPositiveButton | await showDialog<bool>(…) |
| Báo nhanh | Toast.makeText(...).show() | SnackBar (Flutter không có Toast) |
| Hoàn tác | Snackbar + setAction | SnackBarAction |
| Thanh điều hướng dưới | BottomNavigationView + file menu | NavigationBar trong Scaffold |
| Ngăn kéo trái | DrawerLayout + NavigationView | drawer: NavigationDrawer(...) |

Việc Flutter làm gọn hơn hẳn: dialog nhập liệu không tự đóng khi dữ liệu sai chỉ cần đặt `Navigator.pop` trong nhánh validate thành công, trong khi Android phải dùng mẹo gán lại listener sau `show()` mà tài liệu chính thức không nói rõ. Cả khung màn hình cũng chỉ là các thuộc tính của một Scaffold, Drawer tự sinh nút ba gạch.

Việc Android kiểm soát tốt hơn: menu và chuỗi chữ tách hẳn trong XML/strings nên người làm giao diện và người viết logic làm song song được, dịch đa ngôn ngữ chỉ thêm file strings; Flutter viết nhãn trực tiếp trong code nên muốn i18n phải thêm lớp localization riêng.

## 5. Bài nâng cao

- NC1 IndexedStack: body dùng `IndexedStack(index: _tab, children: [...])` thay switch expression, mỗi tab giữ nguyên trạng thái như vị trí cuộn khi chuyển qua lại. Đánh đổi là dựng sẵn cả ba tab ngay từ đầu nên tốn bộ nhớ hơn, nhưng trải nghiệm mượt và không mất dữ liệu nhập dở.
- NC3 Chế độ tối: biến `_cheDoToi` giữ ở State của MyApp, MaterialApp nhận `themeMode` tương ứng và `darkTheme` cùng seed color; Switch ở tab Cài đặt gọi callback lên widget gốc. Toàn bộ giao diện đổi sáng/tối ngay mà không cần khởi động lại.

## 6. Câu hỏi ôn tập

**Scaffold nhận những thành phần nào?** appBar, drawer, body, bottomNavigationBar, floatingActionButton (và endDrawer, bottomSheet...).

**Vì sao Drawer và NavigationBar phải dùng chung một biến?** Một nguồn sự thật duy nhất: chọn ở đâu thì nơi kia sáng theo, không bao giờ lệch nhau.

**showDialog trả về gì? Vì sao xử lý null?** Trả Future của giá trị Navigator.pop truyền về; chạm ra ngoài đóng hộp thoại cho null nên phải `?? false` hoặc so sánh `== true`.

**Khi nào SnackBar, khi nào AlertDialog?** SnackBar báo việc đã xong và cho Hoàn tác; AlertDialog hỏi trước khi làm việc nguy hiểm, chặn thao tác tới khi trả lời.

**Vì sao kiểm tra mounted sau await?** Sau await widget có thể đã bị hủy; dùng context/setState lúc đó gây lỗi, mounted bảo đảm State còn sống.
