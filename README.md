# OptiLens 0.2.1

Bản mới có giao diện tối mặc định cho lần đầu sử dụng, bộ lọc tệp từ 100 MiB và tính năng chặn xóa khi có tệp đã chọn bị ẩn bởi bộ lọc.

**Clean smarter. Run smoother.** Theo dõi thiết bị, tìm tệp lớn và kiểm tra tệp trùng trên Windows và Android. Không yêu cầu tài khoản.

[Xem video 7 bước](https://github.com/taudomite/OptiLens/releases/latest/download/OptiLens-Tour.mp4) · [**Tải phiên bản mới nhất**](https://github.com/taudomite/OptiLens/releases/latest) · [Hướng dẫn sử dụng](./OptiLens-Guide-VI.pdf) · [Ảnh chụp chức năng](./OptiLens-Screens-VI.pdf)

![Giao diện OptiLens](./home.png)

## Chọn bộ cài

| Thiết bị | Tệp trong Releases | Cách sử dụng |
| --- | --- | --- |
| Windows 10/11 x64 | [OptiLens.msi](https://github.com/taudomite/OptiLens/releases/latest/download/OptiLens.msi) | Cài cho người dùng hiện tại. |
| Windows x64 di động | [OptiLens-win64.zip](https://github.com/taudomite/OptiLens/releases/latest/download/OptiLens-win64.zip) | Giải nén toàn bộ rồi chạy OptiLens.exe. |
| Android 10+ ARM64 | [OptiLens-arm64.apk](https://github.com/taudomite/OptiLens/releases/latest/download/OptiLens-arm64.apk) | Mở APK và làm theo hộp thoại hệ thống. |

Gói Windows chưa có chữ ký Authenticode. Mỗi bản phát hành có SHA256SUMS.txt để đối chiếu tệp. APK dùng khóa phát hành của OptiLens từ 0.2.0. Bản thử nghiệm 0.1.0 ký bằng khóa khác nên Android có thể yêu cầu gỡ bản cũ. Gỡ ứng dụng sẽ mất cài đặt và nhật ký cục bộ.

## Bắt đầu trong ứng dụng

- Mở **Hướng dẫn** ở thanh bên hoặc **Công cụ → Hướng dẫn** trên điện thoại. Nhấn phát để tự chuyển mỗi 8 giây. Dùng mũi tên, vuốt ngang phần xem trước hoặc nhấn **Mở** để thao tác trên màn hình thật.
- Vào **Cài đặt → Cập nhật → Kiểm tra ngay**. Tùy chọn tự kiểm tra mỗi 10 phút mặc định tắt. Khi bật, ứng dụng hỏi GitHub lúc đang mở và báo nếu có bản ổn định mới. Bạn chọn tải và cài.
- Quét thông minh chỉ liệt kê tệp .tmp từ 7 ngày ở cấp đầu thư mục tạm người dùng Windows hoặc cache riêng của OptiLens trên Android. **Xóa vĩnh viễn, không hoàn tác.** Xem đường dẫn trước khi chọn. Phân tích thư mục và tìm tệp trùng chỉ đọc, tối đa 20.000 mục mỗi phiên.

## Quyền riêng tư

Chỉ số và nhật ký tổng hợp lưu trên máy. Kiểm tra cập nhật gửi yêu cầu mạng đến GitHub, không đính kèm đường dẫn, nhật ký hay nội dung tệp. Khi chọn thư mục đồng bộ, nhà cung cấp tài liệu có thể tải tệp qua mạng.

[Phản hồi lỗi](https://github.com/taudomite/OptiLens/issues) · Vui lòng ẩn tên người dùng, đường dẫn và dữ liệu riêng trong ảnh đính kèm.