# Kế hoạch kiểm chứng theo giai đoạn

## Quy tắc chung

Chuỗi đối chiếu: toán và ví dụ tính tay → Python float64 → C Q15 → RTL → board.
NumPy/SciPy FFT chỉ là đối chuẩn Python. C FFT phải tự triển khai từng phép toán.
RTL phải khớp C Q15 bit chính xác, cả từng tầng và đầu ra; báo cáo float chỉ
đánh giá sai số thuật toán/lượng tử hóa, không thay thế so khớp số nguyên.

Mỗi lần chạy lưu ID ca, ngày, lệnh, phiên bản công cụ, cấu hình, seed, dấu/scale
FFT, hash input và hệ số, kỳ vọng, thực tế, sai số và PASS/FAIL/NOT RUN/BLOCKED.
Không ghi đè raw hoặc kết quả cũ. `data/raw/` và thư mục private bị Git bỏ qua;
vector tổng hợp công khai có manifest riêng. Không dùng `.gitignore` như biện
pháp bảo mật duy nhất và không đưa đường dẫn nhạy cảm vào báo cáo chia sẻ.

Một cổng chỉ PASS khi toàn bộ tiêu chí của giai đoạn đạt và có báo cáo + HTML.
Thiếu công cụ cho một ca bắt buộc → BLOCKED, không coi là PASS. G0 chỉ kiểm tra
khởi tạo; việc thiếu compiler/simulator được ghi nhận là đầu việc cho giai đoạn sau.
Không tự chạy sang giai đoạn tiếp theo trong nhiệm vụ G0.

## Ma trận kiểm chứng

| ID | Giai đoạn | Ca kiểm tra và đối chuẩn | Tiêu chí đạt / bằng chứng |
| --- | --- | --- | --- |
| V00 | G0 | Git/Python, khám phá C compiler/simulator, trạng thái repo, cây file | Ghi kết quả thực và phạm vi tìm; không cài đặt hoặc sửa cấu hình |
| V01 | G0 | File bắt buộc, liên kết nội bộ, tiếng Việt UTF-8, đặc tả, công thức suy ra | Đủ tài liệu; Fs/N/FFT/Hann/phần cứng nhất quán; không có file triển khai mới |
| V02 | G0 | HTML offline: cấu trúc, JavaScript, chạy/dừng/từng bước/reset, cuối chuỗi | Kiểm tra cấu trúc và hành vi bằng harness; tự chứa, đủ 10 tầng; nêu rõ chưa kiểm bằng trình duyệt nếu chưa chạy |
| V03 | G0 | .gitignore và Git diff | Temp/build/env/private bị ignore; tài liệu, vector công khai không bị ignore; không commit/push, không tác động dữ liệu |
| V10 | G1 | DFT trực tiếp float64 N = 1024 so NumPy FFT, cùng dấu/normalization | max_abs_error / max(1, max_abs_reference) ≤ 1e−10; ca có window phải dùng cùng bảng |
| V11 | G1 | Zero, impulse, DC, tone k=64/128, hai tone 25/50 Hz, tone lệch bin 25,2 Hz, nhiễu có seed | Đúng bin cho tone đúng bin; đối xứng liên hợp; DC/Nyquist và hiệu chỉnh Hann đúng; off-bin khớp đối chuẩn |
| V12 | G1 | Hann, gain, đảo bit, 10 tầng | Chốt loại Hann; kiểm CG và hệ số; reorder song ánh 0…1023; khớp mô hình DIT với DFT |
| V20 | G2 | Quantize, nhân thực/phức, butterfly: 0, ±1 LSB, −32768, 32767, tie rounding, sát saturation | Khớp mô hình nguyên độc lập Python bit chính xác; không overflow trung gian/undefined behavior; có ví dụ tay |
| V21 | G2 | Vector V11 + biên headroom, ngẫu nhiên seed cố định; kiểm từng tầng C | C khớp mô hình nguyên, thứ tự đúng; báo max/RMS error, SNR và saturation với float; đạt ngân sách đã chốt trước chạy |
| V30 | G3 | SPI, Data Ready, timestamp, count, ODR, overrun, hiệu chuẩn và tải truyền | Đo Fs thực, jitter, đếm mất/lặp mẫu; thử liên tục ít nhất 100 khung; không mất/lặp mẫu trong ca hợp lệ; vượt tải phải báo lỗi |
| V40 | G4 | Nhân Q15, butterfly, ROM, reorder, reset, valid/ready và stall nếu hỗ trợ | Tất cả đầu ra khớp C bit chính xác; không trộn mẫu khi reset/stall; kiểm mọi địa chỉ hệ số |
| V50 | G5 | Cùng vector C qua đủ 10 tầng RTL, khung nối tiếp, khoảng trống, reset giữa khung | Từng tầng và tất cả bin khớp C; không mất/lặp/trộn khung; ghi latency, interval và thứ tự đầu ra |
| V51 | G5 | Tổng hợp/P&R GW2AR-18 và báo timing | Fit tài nguyên; đạt clock đã chốt sau route; không có đường timing cần thiết bị bỏ ràng buộc; thông lượng ≥400 mẫu/s/trục đang xử lý |
| V60 | G6 | Cấp lại một khung raw cho board và C, kiểm format/CRC/byte order/CDC | Bin và frame ID khớp; lỗi truyền/mất khung được phát hiện; không tạo dữ liệu hợp lệ giả |
| V61 | G6 | Thu + truyền + xử lý liên tục; reset và ngắt kết nối | Ít nhất 100 khung không overlap, không mất/lặp ở tải định mức; latency/throughput đạt ngân sách; recovery đúng giao thức |
| V70 | G7 | RPM biết trước: 1500 rpm, lệch bin, thay đổi RPM, nhiễu, DC/Nyquist và ngoài dải | 25/50 Hz đúng bin ở 1500 rpm; ca ngoài dải bị đánh dấu; vị trí/biên độ đạt ngưỡng và đơn vị đã chốt |
| V80 | G8 | Bình thường/lỗi, lặp phép đo, raw bất biến và tập đánh giá độc lập | Có provenance, thống kê và khả năng tái lập; báo confusion matrix nếu phân loại, không trộn tập huấn luyện/đánh giá |

Mọi giai đoạn G1–G8 còn phải có tài liệu và animation của chính giai đoạn đó
theo [roadmap](roadmap.md); không dùng animation G0 để thay thế toàn bộ.

## Ngân sách phải chốt trước khi triển khai liên quan

- Trước C G2: loại Hann, bảng lượng tử hóa, rounding/tie, scale mỗi tầng,
  saturation, headroom, max/RMS error/SNR chấp nhận. Sai số RTL–C luôn bằng 0 LSB.
- Trước thu nhận G3: dung sai Fs thực và jitter, giới hạn overrun, cấu hình
  cảm biến và điều kiện hiệu chuẩn; chưa có số đo nên G0 không tự đặt dung sai.
- Trước RTL G4/G5: clock, latency/interval, tài nguyên, reorder và reset/stall;
  với khung không overlap phải nhận liên tục mỗi 2,56 s. Nếu overlap, phải tính
  lại tải theo hop size đã chốt, không thay Fs hoặc N.
- Trước tích hợp G6: format, CRC, timeout và chính sách frame không hợp lệ.
- Trước G7/G8: nguồn/sai số RPM, dải đặc trưng, ngưỡng biên độ/vị trí,
  baseline, số lần lặp và nhãn lỗi. Không lựa ngưỡng dựa trên tập kiểm thử cuối.

Các mục chưa chốt là điều kiện bắt buộc tại cổng tương ứng, không phải giấy phép
bỏ qua kiểm thử. G0 không chạy V10–V80 và không tuyên bố FFT đã đúng.

## Mẫu kết luận cổng

Ghi: giai đoạn, phạm vi, các ID đã chạy, đường dẫn bằng chứng, quyết định
PASS/FAIL/BLOCKED, hạn chế và công việc còn lại. Trạng thái G0 ở
[g0_environment.md](g0_environment.md). Báo cáo phải phân biệt kiểm tra tự động
HTML bằng harness với kiểm tra hiển thị/thao tác trong trình duyệt thật.
