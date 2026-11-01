# Lộ trình G0–G8

Đặc tả xuyên suốt: STM32F103C8T6; ADXL345 qua SPI, Data Ready;
Tang Nano 20K/GW2AR-18; Fs = 400 Hz; N = 1024; FFT Radix-2 DIT,
Q15, 10 tầng; Hann; thành phần rung 1X/2X.

Mỗi giai đoạn đi theo thứ tự: công thức và ví dụ → tài liệu thiết kế →
HTML giải thích luồng dữ liệu → triển khai được phép → kiểm chứng → báo cáo.
Giai đoạn sau chỉ được mở khi cổng giai đoạn trước đạt. Các đường dẫn G1–G8
trong bảng là sản phẩm **dự kiến**, chưa tạo và chưa cho phép triển khai ở G0.

| Giai đoạn | Mục tiêu và công việc | Sản phẩm bắt buộc | Điều kiện kết thúc |
| --- | --- | --- | --- |
| G0 – Khởi tạo | Kiểm kê công cụ/Git/cây thư mục; đặc tả, quy tắc, cơ sở toán và kế hoạch | README, AGENTS, .gitignore, architecture, roadmap, verification_plan, g0_environment; `docs/animations/g0_dataflow.html` | Kiểm tra tài liệu/liên kết/thông số/animation đạt, thiếu công cụ được ghi nhận; không có triển khai |
| G1 – Mô hình toán và Python | Giải thích lấy mẫu, DFT, DIT, Hann, bin, leakage; chốt Hann; mô hình float và vector tổng hợp | `docs/g1_math_python.md`, `docs/animations/g1_reference.html`; Python đối chuẩn, manifest vector, báo cáo | DFT trực tiếp và FFT đối chuẩn phù hợp; ca DC/tone/leakage/1X–2X đạt |
| G2 – C Q15 | Chốt rounding/scale/overflow/độ rộng; tính tay butterfly; C tự triển khai Hann và FFT từng phép toán | `docs/g2_c_q15.md`, `docs/animations/g2_q15.html`; C, hệ số, vector theo tầng, báo cáo sai số | C qua kiểm tra an toàn số học, đúng với mô hình nguyên độc lập và đạt ngân sách sai số với Python |
| G3 – Thu nhận STM32 | Chốt pin, SPI/Data Ready, hiệu chuẩn, trục và format; sau đó mới viết firmware | `docs/g3_acquisition.md`, `docs/animations/g3_acquisition.html`; firmware, log timing, dữ liệu có provenance | Fs danh định 400 Hz, tốc độ thực/jitter đo được, không mất/lặp mẫu trong thử nghiệm đã định; dữ liệu gốc được bảo toàn |
| G4 – RTL khối cơ sở | Chốt clock/CDC/giao ước; triển khai nhân Q15, butterfly, ROM window/twiddle và reorder | `docs/g4_rtl_blocks.md`, `docs/animations/g4_butterfly.html`; RTL khối, testbench, trace | So bit chính xác C ở số học biên, địa chỉ, hệ số, reset và điều khiển |
| G5 – FFT Pipeline 10 tầng | Ghép Radix-2 DIT đủ 10 tầng; kiểm thứ tự, delay, valid và khung liên tiếp | `docs/g5_fft_pipeline.md`, `docs/animations/g5_pipeline.html`; RTL FFT, scoreboard, log và báo cáo tổng hợp | Mỗi tầng và đầu ra khớp C; timing/tài nguyên/throughput đạt ngân sách đã chốt |
| G6 – Tích hợp phần cứng | STM32 → FPGA → máy tính; chốt liên kết, CDC và xử lý lỗi truyền | `docs/g6_integration.md`, `docs/animations/g6_system.html`; format giao tiếp, trace, báo cáo board | Cùng khung raw cho kết quả FPGA/C giống nhau; liên tục, reset, mất khung/CRC kiểm đúng |
| G7 – Đặc trưng 1X/2X | Dùng RPM có nguồn; chốt dải tìm đỉnh, hiệu chỉnh Hann/scale, ngưỡng và đơn vị | `docs/g7_features.md`, `docs/animations/g7_orders.html`; bộ trích đặc trưng, baseline, báo cáo | Định vị và biên độ đạt sai số định trước trên tone đúng/lệch bin, RPM thay đổi và nhiễu |
| G8 – Thí nghiệm và tổng kết | Thiết kế ca bình thường/lỗi, số lần lặp, chia tập dữ liệu; đo và viết kết quả | `docs/g8_experiments.md`, `docs/animations/g8_evidence.html`; manifest, kết quả, báo cáo nghiên cứu tái lập | Đủ bằng chứng, thống kê sai số/nhầm lẫn, giới hạn và truy vết raw → đặc trưng → kết luận |

## Trạng thái tại G0

- Tài liệu nền và animation G0 đã chuẩn bị; bằng chứng ở [báo cáo G0](g0_environment.md).
- G1–G8 chưa bắt đầu. Không có số liệu thực nghiệm hoặc kết quả hiệu năng được tuyên bố.
- Python chạy được; C compiler chưa tìm thấy sẽ chặn build G2; simulator Verilog
  chưa tìm thấy sẽ chặn G4/G5. Công cụ synth/P&R, nạp board và ARM cross-compiler
  còn cần kiểm tra ở cổng triển khai tương ứng. Không cài công cụ trong G0.
- G0 có thể đạt kiểm chứng khởi tạo dù công cụ cho giai đoạn sau chưa sẵn sàng;
  điều đó không cấp trạng thái PASS cho bất kỳ bài kiểm thử thuật toán/phần cứng nào.
