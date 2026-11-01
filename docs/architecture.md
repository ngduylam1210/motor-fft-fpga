# Kiến trúc hệ thống và cơ sở toán học

Trạng thái: tài liệu nền G0, ngày 2026-11-01. Các công thức dưới đây giải thích
thiết kế dự kiến, chưa có firmware, FFT C hay RTL được triển khai.

## 1. Đặc tả cố định

| Khối | Đặc tả |
| --- | --- |
| Thu nhận | STM32F103C8T6 |
| Cảm biến | ADXL345, SPI và Data Ready |
| FPGA | Tang Nano 20K, GW2AR-18 |
| Lấy mẫu | Fs = 400 Hz |
| Khung | N = 1024 mẫu |
| Biến đổi | FFT Radix-2 DIT, Q15, 10 tầng |
| Window | Hann |
| Phân tích | Rung 1X và 2X theo tốc độ quay |

## 2. Phân chia chức năng

```mermaid
flowchart LR
    V[Rung động cơ] --> A[ADXL345]
    A -->|SPI: dữ liệu; Data Ready: ngắt| M[STM32F103C8T6]
    M -->|Giao tiếp chưa chốt| B[Nhận khung và kiểm tra dữ liệu]
    subgraph FPGA Tang Nano 20K / GW2AR-18
        B --> P[Chuẩn hóa và loại DC]
        P --> H[Hann Q15]
        H --> R[Sắp thứ tự DIT]
        R --> F[FFT Pipeline 10 tầng]
        F --> S[Phổ và đặc trưng 1X / 2X]
    end
    S --> O[Máy tính: lưu kết quả và đánh giá]
    RPM[Nguồn RPM chưa chốt] --> S
```

STM32 chịu trách nhiệm cấu hình cảm biến, đọc mẫu theo Data Ready, đếm mẫu,
phát hiện mất mẫu/overrun và đóng khung. Data Ready chỉ báo mẫu mới; clock
ODR của ADXL345 quyết định tốc độ mẫu thực, không phải timer đọc SPI.
Phải đo tốc độ thực và jitter, vẫn giữ cấu hình danh định 400 Hz.

Theo [datasheet ADXL345, bảng 7 và phần SPI/Interrupts](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf),
ODR 400 Hz có rate code `1100`, bandwidth danh định 200 Hz; SPI dùng
CPOL = 1, CPHA = 1. Data Ready có thể ánh xạ ra INT1 hoặc INT2; đọc các
thanh ghi dữ liệu để giải phóng điều kiện ngắt. G0 chưa gán chân hoặc tần số SCLK.

FPGA dự kiến thực hiện các khối xử lý số. Vị trí chính xác của chuẩn hóa,
loại DC, window và trích đặc trưng sẽ được chốt theo tài nguyên và giao tiếp,
không thay đổi FFT đã chốt. Máy tính chạy Python/C làm đối chuẩn và lưu bằng chứng.
Không dùng kết nối UART của board như một giả định đã chốt cho liên kết STM32–FPGA.

Theo [Sipeed Tang Nano 20K](https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/nano-20k.html),
tên chip đầy đủ trên board là GW2AR-LV18QN88C8/I7, thuộc mục tiêu GW2AR-18.
Theo [ST STM32F103C8](https://www.st.com/en/microcontrollers-microprocessors/stm32f103c8),
C8 có Flash 64 KB, SRAM 20 KB; không dựa vào giả định board có 128 KB Flash.
Pin, mức điện áp bank và clock FPGA phải kiểm tra trên board thực trước G3/G6.

## 3. Thời gian và miền tần số

Với chỉ số mẫu n = 0…1023 và bin k = 0…1023:

\[
T_s=1/F_s=2.5\text{ ms},\quad T_{frame}=N/F_s=2.56\text{ s},
\qquad \Delta f=F_s/N=0.390625\text{ Hz},\quad f_k=k\Delta f.
\]

Thời gian từ mẫu đầu tới mẫu cuối là (N−1)/Fs = 2,5575 s; 2,56 s là chu kỳ
thu một khung liên tục không overlap. Độ trễ đầu-cuối còn cộng thời gian truyền
và xử lý; không coi 10 tầng là 10 chu kỳ clock.

Nyquist Fs/2 = 200 Hz. Với đầu vào thực, giữ phổ một phía k = 0…512 (513 bin);
bin 0 là DC, bin 512 là Nyquist. Hann làm rộng đỉnh phổ; không tuyên bố hai
tần số cách nhau một bin luôn tách được. Không tự tăng Fs khi gặp aliasing.

Một trục 16 bit có payload 800 byte/s, một khung 2048 byte; ba trục là
2400 byte/s và 6144 byte/khung, chưa tính header, CRC và dự phòng.
Double buffer ba trục cần 12288 byte, chưa gồm stack và phần mềm khác;
phải lập ngân sách SRAM STM32. FIFO, overlap, giao thức và số trục chưa chốt.

## 4. Tiền xử lý và Hann

Mã ADXL345 là dữ liệu cảm biến có dấu, **không tự động là Q15**. Cần chọn trục,
thang ±g, chế độ phân giải và hệ số hiệu chuẩn trước khi quy đổi:

\[
a[n]=s_g(d[n]-b),\quad \bar a=\frac1N\sum_{n=0}^{N-1}a[n],
\quad x[n]=\frac{a[n]-\bar a}{A_{ref}},\quad y[n]=x[n]w[n].
\]

d là mã cảm biến; b là bias theo mã; s_g có đơn vị g/count; A_ref có đơn vị g;
x là đại lượng chuẩn hóa không đơn vị. A_ref phải chừa headroom sau loại DC.
Loại DC là đề xuất để giảm ảnh hưởng trọng lực/bias, cần kiểm chứng trước khi chốt.

Hai quy ước Hann cần phân biệt:

\[
w_{sym}[n]=\tfrac12\left(1-\cos\frac{2\pi n}{N-1}\right),\qquad
w_{per}[n]=\tfrac12\left(1-\cos\frac{2\pi n}{N}\right).
\]

Cả hai đều là Hann. **G0 chưa chốt symmetric hay periodic**; G1 phải chọn một,
lập bảng hệ số và dùng cùng quy ước ở Python/C/RTL. Không lấy mặc định thư viện
làm đặc tả. Coherent gain CG = (1/N)∑w[n]; với Hann periodic CG = 1/2,
với Hann symmetric CG = (N−1)/(2N) = 1023/2048. Khi lượng tử hóa,
tính lại CG từ đúng bảng hệ số sử dụng nếu cần hiệu chỉnh biên độ.

## 5. DFT, DIT và butterfly

Dùng biến đổi thuận có dấu âm, chưa chuẩn hóa:

\[
X[k]=\sum_{n=0}^{N-1}y[n]e^{-j2\pi kn/N},\quad
W_m^r=e^{-j2\pi r/m}.
\]

Tách các chỉ số n chẵn/lẻ cho X[k] = E[k] + W_N^k O[k] và
X[k+N/2] = E[k] − W_N^k O[k]. Đây là cơ sở của Radix-2 DIT.
Tại tầng s = 1…10, m = 2^s, r = 0…m/2−1, butterfly nhận u, v:

\[
t=W_m^rv,\quad z_0=u+t,\quad z_1=u-t.
\]

Nếu W = c + jd và v = v_r + jv_i thì phải giải thích và triển khai riêng:

\[
p_0=cv_r,\ p_1=dv_i,\ p_2=cv_i,\ p_3=dv_r,
\quad t_r=p_0-p_1,\quad t_i=p_2+p_3,
\]
\[
z_{0r}=u_r+t_r,\ z_{0i}=u_i+t_i,\quad
z_{1r}=u_r-t_r,\ z_{1i}=u_i-t_i.
\]

Mỗi tầng có N/2 = 512 butterfly, toàn FFT có 5120 butterfly.
Ví dụ tính tay W = 1, u = 0,25, v = 0,125 thì z0 = 0,375 và z1 = 0,125
trước scale. Đây chỉ là minh họa số thực, không thay cho quy tắc Q15.

Với cách DIT lặp tại chỗ thông thường: đảo bit 10 bit chỉ số đầu vào,
đầu ra thứ tự tự nhiên. Ví dụ index 1 → 512, 3 → 768. Thiết kế pipeline
phải nêu rõ khối reorder/buffer; không hứa vừa đầu vào tự nhiên vừa đầu ra
tự nhiên mà bỏ chi phí sắp thứ tự. Kiến trúc SDF/MDC, lịch valid/ready,
độ sâu delay và clock chưa chốt ở G0.

## 6. Hợp đồng Q15

Q15 ở dự án được hiểu là số có dấu 16 bit, 15 bit phần lẻ:

\[
x_q\in[-32768,32767],\quad x=x_q2^{-15}\in[-1,1-2^{-15}],
\qquad q(x)=\operatorname{sat}_{16}(R(x2^{15})).
\]

R là phép làm tròn phải chốt; sat16 giới hạn miền int16. +1 không biểu diễn
chính xác được. Bảng Hann/twiddle, cách xử lý ±1 và sai số phải giống ở C/RTL.
Tích hai Q15 có 30 bit phần lẻ, lưu trung gian đủ rộng trước khi đưa về Q15.
Hai tích cộng/trừ của phép nhân phức có thể cần hơn 32 bit có dấu ở biên;
C dùng int64_t hoặc chứng minh miền giới hạn, RTL dùng độ rộng tương ứng.

Butterfly có tăng trưởng biên độ; không được âm thầm wrap-around. Một phương án
để xét ở G2 là chia 2 sau mỗi tầng. Khi đó hệ số scale FFT là
S = 2^−10 = 1/1024, và X_hat ≈ S·X. Phương án này chưa được phê chuẩn;
headroom, điểm lượng tử hóa, độ rộng cộng, rounding và saturation cần chốt,
kiểm thử rồi mới viết C/RTL. Chia 2 mỗi tầng không tự bảo đảm không tràn cho
mọi cặp số phức toàn thang; phải chứng minh miền đầu vào và biến trung gian.

## 7. Phổ và 1X/2X

Với tốc độ r vòng/phút, f_1X = r/60 Hz, f_2X = 2r/60 Hz và vị trí bin
liên tục b_h = h·r/(60·Δf). Chọn bin gần nhất chỉ là khởi điểm;
RPM không đúng tâm bin gây leakage. Cần định nghĩa dải tìm đỉnh, sai số RPM,
phương pháp nội suy/tích phân phổ và đơn vị biên độ ở G7.

Ví dụ tổng hợp: r = 1500 rpm → 1X = 25 Hz (k = 64), 2X = 50 Hz (k = 128).
Đây không phải tốc độ động cơ đã đo hoặc thông số bắt buộc của thí nghiệm.
Để quan sát 2X nằm **dưới** Nyquist, r < 6000 rpm; giới hạn sử dụng thực còn
cần biên dự phòng của cảm biến và kiểm tra aliasing. Bandwidth danh định 200 Hz
không chứng minh đã triệt mọi thành phần trên Nyquist.

Ở đây X_hat là giá trị đầu ra đã diễn giải từ mã Q15 theo q·2^−15,
không phải trực tiếp mã nguyên int16. Độ lớn
M[k] = sqrt(Re(X_hat[k])² + Im(X_hat[k])²). Với sinusoid đúng bin,
đỉnh cách xa DC/Nyquist, biên độ đỉnh một phía ước lượng:

\[
A_{peak}[k]\approx\frac{2M[k]}{S\,N\,CG}\,A_{ref}.
\]

DC/Nyquist không nhân 2. Công thức trên chưa hiệu chỉnh mọi sai số off-bin,
nhiễu hoặc lượng tử hóa. Có thể so sánh công suất Re²+Im² để tránh căn bậc hai,
nhưng phải ghi scale, đơn vị và độ rộng số. 1X/2X là đặc trưng, không đủ để
tự gán nhãn mất cân bằng/lệch trục khi chưa có baseline và dữ liệu gán nhãn.

## 8. Quyết định phải giải quyết

| ID | Chưa chốt | Cổng cần giải quyết |
| --- | --- | --- |
| A01 | Trục đo, vị trí gắn, thang g, full-resolution, hiệu chuẩn, A_ref, loại DC | Trước G3; mô hình quy đổi trước G2 |
| A02 | Hann symmetric/periodic, cách tạo và lượng tử hóa bảng hệ số | G1 → G2 |
| A03 | Làm tròn, saturation, headroom, scale mỗi tầng, độ rộng trung gian | Trước viết C tại G2, trước RTL tại G4 |
| A04 | Liên kết STM32–FPGA, pin, tốc độ truyền, format, CRC, byte order, mất khung | Trước G3/G6 |
| A05 | Clock, SDF/MDC, reorder, buffering, CDC, reset, valid/ready | Trước G4/G5; tích hợp tại G6 |
| A06 | Nguồn RPM, độ ổn định tốc độ, dải 1X/2X, tiêu chí nhãn lỗi | Trước G7/G8 |
| A07 | Overlap, độ trễ cho phép, ngưỡng sai số, ngân sách tài nguyên | Theo cổng liên quan trong kế hoạch kiểm chứng |

Minh họa hiện có: [luồng dữ liệu G0](animations/g0_dataflow.html).
