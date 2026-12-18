# OCI Project Manager (bản demo giao diện)

Bản demo giao diện phần mềm **OCI-Project Manager**: theo dõi tiến độ nhiều dự án từ các file Excel danh mục trong thư mục dự án.

> **Toàn bộ dữ liệu trong repo này là dữ liệu mẫu giả** (tên dự án, tên người, email, bản vẽ). Không đưa dữ liệu thật của công ty (hợp đồng, bản vẽ, danh sách nhân sự) vào repo công khai này.

## Xem demo

Sau khi bật GitHub Pages, demo chạy tại:

`https://<tên-tài-khoản>.github.io/oci-project-manager-demo/`

Mở trên điện thoại rồi chọn "Thêm vào màn hình chính" để dùng như ứng dụng (PWA).

## Có gì trong demo

- Mỗi dự án một tab và một trang tổng quát riêng, không gộp số liệu nhiều dự án.
- Biểu đồ tròn trạng thái hạng mục (vành khuyên hoặc tròn đặc), tiến độ theo bộ phận.
- Màu cảnh báo theo hạn: xanh lá (xong), xanh dương (đúng tiến độ), vàng (còn 10 đến 30 ngày), đỏ (dưới 10 ngày), đỏ đậm (quá hạn), cam (vướng mắc), tím violet (vừa quá hạn vừa vướng mắc).
- Gantt, danh sách hạng mục có lọc, hồ sơ dự án, danh sách nhân sự.
- Trình xem bản vẽ DWG mẫu (vẽ bằng mã, không phải DWG thật), báo thiếu tham chiếu ngoài.
- Tóm tắt tuần và hỏi đáp về dự án (mẫu giả lập, bản thật do Claude soạn), tab "Tổng kết" sau dự án với báo cáo rút kinh nghiệm mẫu.
- Thông báo thay đổi từ lần xem trước, nút "Cập nhật ngay" mô phỏng một lần quét.
- Chọn vai trò xem thử: Quản lý, Nhân viên ("Việc của tôi"), Admin.
- Giao diện sáng/tối, dùng được trên điện thoại.

## Chạy trên máy

Đây là một trang tĩnh, không cần cài gì. Mở `index.html` trực tiếp, hoặc chạy:

```
python3 -m http.server 8000
```

rồi vào `http://localhost:8000`.

## Về bản chạy thật

Bản chạy thật nằm trên máy chủ Windows Server của công ty (duan.oci.com.vn), có bộ quét đọc thư mục dự án và cơ sở dữ liệu. Demo này chỉ có giao diện với dữ liệu giả lập trong `index.html`.

Màu trong `index.html` (khối `:root` ở đầu file) là màu tạm, đổi cho khớp màu thương hiệu khi có mã màu.
