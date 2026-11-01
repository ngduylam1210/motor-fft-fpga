# Motor FFT FPGA

FPGA-based motor vibration fault detection.

Hardware:
- STM32F103C8T6
- ADXL345
- Tang Nano 20K

FFT:
- Fs = 400 Hz
- N = 1024
- Radix-2 DIT
- Q15

## G0 – Khởi tạo dự án

Dự án nghiên cứu phát hiện dấu hiệu lỗi cơ khí động cơ từ phổ rung, với
chuỗi thu nhận STM32 → FPGA FFT Pipeline → phân tích thành phần 1X/2X.
Mục tiêu là hiểu và kiểm chứng từng phép toán, đối chuẩn Python → C Q15 → RTL,
đồng thời đánh giá sai số, tài nguyên, độ trễ và khả năng xử lý liên tục.
Chưa khẳng định chẩn đoán được một loại lỗi chỉ từ hai đỉnh phổ.

### Đặc tả đã chốt

| Hạng mục | Giá trị |
| --- | --- |
| MCU | STM32F103C8T6 |
| Cảm biến | ADXL345 qua SPI, Data Ready |
| FPGA | Tang Nano 20K, GW2AR-18 |
| Fs; N | 400 Hz; 1024 mẫu |
| FFT | Radix-2 DIT, Q15, 10 tầng |
| Window | Hann |
| Đặc trưng | Thành phần rung 1X và 2X |

Suy ra: chu kỳ mẫu 2,5 ms, chu kỳ khung không chồng lấn 2,56 s,
khoảng cách bin 0,390625 Hz, Nyquist 200 Hz. Khoảng cách bin không đồng nghĩa
với khả năng phân giải hai đỉnh sau window Hann.

### Tài liệu và cách xem

- [Quy tắc Codex](AGENTS.md).
- [Kiến trúc và cơ sở toán học](docs/architecture.md).
- [Lộ trình G0–G8](docs/roadmap.md).
- [Kế hoạch kiểm chứng và điều kiện chuyển giai đoạn](docs/verification_plan.md).
- [Kiểm kê môi trường, kết quả G0 và vấn đề còn mở](docs/g0_environment.md).
- [HTML animation G0](docs/animations/g0_dataflow.html): mở trực tiếp bằng trình duyệt,
  bấm Phát hoặc Từng bước; không cần mạng hay thư viện ngoài.

Các thư mục đã có: `firmware/` dành cho STM32, `python/` đối chuẩn,
`c_q15/` FFT tự triển khai, `rtl/` thiết kế FPGA, `testbench/` kiểm chứng,
`data/` dữ liệu, `results/` kết quả, `scripts/` công cụ và `docs/` tài liệu.
Ở G0 các thư mục triển khai vẫn để trống. Git không lưu thư mục rỗng.

### Nguyên tắc thực hiện

Giải thích toán học trước code. C phải trình bày rõ phép toán và biến trung gian,
không dùng FFT thư viện đóng gói. Python làm đối chuẩn; RTL so bit chính xác
với C Q15. Mỗi giai đoạn có tài liệu, HTML animation và bằng chứng kiểm thử;
chỉ chuyển giai đoạn sau khi giai đoạn hiện tại đạt kiểm chứng.

G0 chỉ kiểm kê và chuẩn bị tài liệu: không viết firmware, FFT C hoặc RTL;
không cài phần mềm hay đổi cấu hình hệ thống; không xóa/ghi đè dữ liệu thực nghiệm;
không commit hoặc push GitHub. Giữ nguyên các thông số đã chốt.

### Trạng thái

Tài liệu G0 và minh họa đã được tạo, kiểm tra theo báo cáo G0.
Git và Python hoạt động; chưa tìm thấy C compiler và trình mô phỏng Verilog
trong phạm vi kiểm kê. Đây là trở ngại cho các giai đoạn triển khai tương ứng,
không phải bằng chứng rằng mọi ổ đĩa đều không có công cụ.
Chưa bắt đầu G1 và chưa thực hiện kiểm thử thuật toán hoặc phần cứng.
