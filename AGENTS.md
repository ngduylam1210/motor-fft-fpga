# Quy tắc bắt buộc cho Codex

## Phạm vi và trạng thái

- Dự án nghiên cứu phát hiện lỗi cơ khí động cơ bằng FFT Pipeline trên FPGA.
- Giai đoạn hiện tại: **G0 – Khởi tạo dự án**. Chỉ kiểm kê, soạn tài liệu và HTML giải thích. Chưa viết firmware, FFT C, RTL hay testbench phần cứng.
- Chỉ chuyển giai đoạn khi các tiêu chí của giai đoạn hiện tại trong `docs/verification_plan.md` đạt và có báo cáo bằng chứng. Hoàn thành G0 không tự động cho phép triển khai G1.
- Đọc `README.md`, `docs/architecture.md`, `docs/roadmap.md`, `docs/verification_plan.md` trước khi thay đổi thiết kế. Báo cáo bằng tiếng Việt.

## Đặc tả đã chốt

| Hạng mục | Giá trị bắt buộc |
| --- | --- |
| MCU | STM32F103C8T6 |
| Cảm biến | ADXL345 qua SPI, lấy mẫu theo Data Ready |
| FPGA | Tang Nano 20K, GW2AR-18 |
| Tần số lấy mẫu | Fs = 400 Hz |
| Độ dài FFT | N = 1024 |
| FFT | Radix-2 DIT, Q15, 10 tầng |
| Window | Hann |
| Thành phần rung | 1X và 2X theo tốc độ quay |

Không tự đổi các giá trị trên, đổi sang DIF, giảm số tầng hoặc thay lõi FFT bằng IP đóng gói. Ghi rõ quyết định chưa chốt; không biến giả định thành kết quả đã kiểm chứng.

## Quy trình nghiên cứu

1. Giải thích công thức, ý nghĩa biến, đơn vị, miền giá trị và ví dụ tính tay **trước khi viết code** cho thuật toán tương ứng.
2. Python dùng làm đối chuẩn số thực và sinh vector có thể tái lập. Có thể dùng NumPy/SciPy FFT cho đối chuẩn độc lập; phải ghi phiên bản, dấu biến đổi và chuẩn hóa.
3. C Q15 phải tự triển khai FFT. Không dùng FFT thư viện, CMSIS-DSP FFT, FFTW, KissFFT hoặc lõi FFT đóng gói thay cho thuật toán nghiên cứu.
4. C phải tách rõ từng phép nhân, cộng/trừ, biến trung gian, chuyển Q-format, làm tròn, dịch và bão hòa. Không giấu butterfly trong biểu thức gộp khó kiểm tra.
5. Dùng kiểu có độ rộng rõ ràng; chứng minh đủ bit cho biến trung gian. Tránh tràn số có dấu, dịch trái số âm và phụ thuộc cách dịch phải số âm của compiler. Tích phức Q15 cần xét cả bit nhớ khi cộng/trừ hai tích.
6. RTL phải đối chiếu **bit chính xác với C Q15**, gồm từng tầng, thứ tự mẫu, hệ số, scale, overflow và đầu ra. Python số thực không thay thế đối chiếu RTL–C.
7. Mỗi G0–G8 cần tài liệu, HTML animation giải thích luồng dữ liệu và báo cáo kiểm thử riêng. HTML chỉ có minh họa phải được ghi rõ, không gọi là kết quả mô phỏng RTL.
8. Mỗi kiểm thử ghi cấu hình, seed nếu có, đầu vào, kỳ vọng, kết quả, lệnh chạy và hạn chế. Không đánh dấu PASS cho kiểm thử chưa chạy; dùng NOT RUN hoặc BLOCKED kèm lý do.
9. Dừng ở giai đoạn hiện tại khi còn tiêu chí không đạt; sửa và kiểm lại trước khi chuyển tiếp. Không nới ngưỡng sai số sau khi thấy kết quả để hợp thức hóa lỗi.

## Bảo toàn workspace và hệ thống

- Kiểm tra file và trạng thái Git trước khi sửa. Tạo file còn thiếu; khi cần bổ sung tài liệu có sẵn, giữ nội dung hữu ích và chỉnh có chủ đích.
- Không xóa, ghi đè hoặc sửa dữ liệu thực nghiệm. Dữ liệu gốc là bất biến; dữ liệu xử lý và kết quả mới phải có tên riêng, truy vết nguồn và cấu hình.
- Không tự cài phần mềm, nâng phiên bản, thay PATH, registry, driver, cấu hình hệ thống hoặc Git. Chỉ báo công cụ thiếu và tác động.
- Không commit, push, force-push hay công bố dữ liệu lên GitHub trong phạm vi G0.
- Không đưa khóa, token, thông tin cá nhân, dữ liệu nhạy cảm vào tài liệu/log/Git. `.gitignore` không bảo vệ file đã được Git theo dõi.
- Không chạy lệnh phá hủy như `git reset --hard`, `git clean`, xóa cây thư mục hoặc thay thế dữ liệu để làm sạch kết quả.
- Kiểm tra thích hợp với thay đổi thực tế; G0 kiểm tra tài liệu, liên kết, thông số và animation, không tạo mã FFT/firmware/RTL để chứng minh môi trường.

## Khi kết thúc một giai đoạn

Báo cáo file đã tạo/sửa, công thức và giả định, kiểm thử thực sự đã chạy, vấn đề tồn tại, trạng thái cổng kiểm chứng và bước tiếp theo được phép. Phân biệt hoàn tất tài liệu với khả năng build/chạy phần cứng.
