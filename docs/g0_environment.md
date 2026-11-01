# Báo cáo G0 – Môi trường và khởi tạo

Ngày kiểm tra: 2026-11-01, múi giờ Asia/Saigon. Hệ điều hành: Windows 11 x64;
shell PowerShell. Chỉ dùng kiểm tra đọc, tạo file thiếu và bổ sung README.

## Hiện trạng ban đầu

- Repository đã có `.git`, nhánh `main`, **chưa có commit**. `git status --short --branch`
  trả `## No commits yet on main` và `?? README.md`.
- File duy nhất ngoài `.git` là README.md (170 byte), giới thiệu ngắn phần cứng và FFT.
- Các thư mục `c_q15/`, `data/`, `docs/`, `firmware/`, `python/`, `results/`,
  `rtl/`, `scripts/`, `testbench/` đã có và trống.
- Không có AGENTS.md trong repo hoặc các thư mục cha đã kiểm tra.
- SHA-256 README ban đầu: `E18548951E834EA861A4D8B2D3D4CE96AE6F2A94AEFA4666DA26D25B582DC55A`.
  Giữ nguyên nội dung giới thiệu ban đầu và thêm phần G0.

## Công cụ

| Hạng mục | Kết quả thực tế | Phạm vi / tác động |
| --- | --- | --- |
| Git | 2.55.0.windows.2; chạy được | Repo sẵn có; không chạy git init, commit, push hoặc đổi config |
| Python | CPython 3.12.6; chạy được | Kiểm tra import và phép tính nguyên; không tạo venv/cài package |
| NumPy / SciPy | 2.2.6 / 1.16.2; import được | Sẵn cho đối chuẩn Python, chưa chạy FFT nghiên cứu |
| C compiler host | Chưa tìm thấy công cụ chạy được | `gcc`, `clang`, `cl`, `cc`, `tcc` không trong PATH; chưa thể build C G2 |
| Visual Studio | Community 2026, 18.10.2 có cài | vswhere không tìm được `VC/Tools/MSVC/**/bin/Hostx64/x64/cl.exe`; quét tên cl/clang trong installation cũng không thấy; IDE không chứng minh có workload C/C++ |
| ARM cross-compiler | `arm-none-eabi-gcc` không trong PATH | Cần xác minh trước firmware G3 |
| Verilog simulator | Chưa tìm thấy | `iverilog`, `vvp`, `verilator`, `vsim`, `vlog`, `xrun` không trong PATH; chưa thể chạy RTL G4/G5 |
| Công cụ bổ trợ FPGA/build | `yosys`, `gw_ide`, `make`, `cmake` không trong PATH | Chưa xác minh toolchain synth/P&R và nạp Tang Nano 20K |
| Node.js | v24.15.0; chạy được | Chỉ dùng kiểm tra JavaScript của HTML G0; không phải phụ thuộc khi mở HTML |

`python3` trỏ đến WindowsApps nên không lấy alias đó làm bằng chứng interpreter;
`python --version`, `py -0p` và `sys.executable` xác nhận Python312 thực.
Không tìm thấy thư mục cài phổ biến MSYS64, MinGW, Icarus, LLVM, OSS-CAD-Suite
đã kiểm tra trên C:. Kiểm tra danh sách uninstall của Windows không thấy
Icarus/Verilator/ModelSim/Questa/Gowin/Vivado/Quartus/LLVM/MinGW/MSYS.
Đây là kiểm kê PATH, registry cài đặt và một số vị trí phổ biến; không quét toàn
bộ ổ đĩa, không kết luận tuyệt đối phần mềm không tồn tại ở vị trí khác.

## Các lệnh/nhóm lệnh đã dùng

```powershell
Get-Location
Get-ChildItem -Force
rg --files --hidden -g '!**/.git/**'
git --version
git rev-parse --show-toplevel
git status --short --branch
python --version
py -0p
```

Kiểm tra từng tên công cụ bằng `Get-Command ... -ErrorAction SilentlyContinue`;
đọc danh sách Visual Studio qua vswhere, đọc registry uninstall, tìm tên compiler
bằng `rg --files`. `git log -1 --oneline` trả lỗi dự kiến vì repo chưa có commit;
đây không phải repo hỏng. Không ghi cấu hình, chạy compiler, cài đặt hay flash board.

## Tài liệu được tạo/bổ sung

| Tệp | Thay đổi |
| --- | --- |
| [README.md](../README.md) | Bổ sung tiếng Việt, đặc tả, mục tiêu, liên kết; giữ phần ban đầu |
| [AGENTS.md](../AGENTS.md) | Tạo quy tắc Codex, phạm vi G0, số học và bảo toàn dữ liệu |
| [.gitignore](../.gitignore) | Tạo quy tắc temp/build/Python/private; không ignore toàn bộ dữ liệu công khai |
| [architecture.md](architecture.md) | Tạo kiến trúc, công thức, Q15, 1X/2X và quyết định còn mở |
| [roadmap.md](roadmap.md) | Tạo lộ trình G0–G8 và sản phẩm mỗi cổng |
| [verification_plan.md](verification_plan.md) | Tạo ma trận kiểm chứng, điều kiện chuyển giai đoạn |
| [g0_dataflow.html](animations/g0_dataflow.html) | Tạo animation offline có điều khiển; minh họa đủ 10 tầng |
| [g0_environment.md](g0_environment.md) | Tạo báo cáo này, bằng chứng và hạn chế |

## Giả định và vấn đề còn mở

1. Giữ nguyên STM32F103C8T6, ADXL345 SPI/Data Ready, Tang Nano 20K/GW2AR-18,
   Fs = 400 Hz, N = 1024, FFT Radix-2 DIT Q15 10 tầng, Hann, 1X/2X.
2. G0 dùng khung không overlap để tính tải ban đầu, chưa chốt số trục và overlap.
   Quy ước Q15 là int16 có 15 bit phần lẻ; scale mỗi tầng/rounding chưa chốt.
3. Chưa chốt Hann symmetric/periodic, headroom, hiệu chuẩn, thang đo và A_ref.
4. Chưa chốt liên kết STM32–FPGA, pin, clock, buffer, CDC và giao thức.
5. Chưa có nguồn RPM, tốc độ thực hoặc dữ liệu gán nhãn lỗi; ví dụ 1500 rpm
   chỉ là tổng hợp. Chưa thể khẳng định phân loại lỗi từ 1X/2X.
6. Fs thực cần đo theo Data Ready; 2X phải dưới Nyquist và cần kiểm tra aliasing.
7. Chưa có C compiler và simulator sử dụng được trong phạm vi kiểm kê.
   Chỉ ghi nhận nhu cầu, chưa cài thêm hoặc yêu cầu thay đổi hệ thống trong G0.

Xem bảng A01–A07 trong [kiến trúc](architecture.md) để biết cổng cần giải quyết.

## Kết quả kiểm chứng G0

| ID | Kiểm tra thực hiện | Kết quả |
| --- | --- | --- |
| V00 | Git/Python, import NumPy/SciPy, khám phá công cụ, repo và cây thư mục | PASS kiểm kê; các công cụ chưa tìm thấy được ghi rõ, không có cài đặt |
| V01 | Python stdlib kiểm kê chính xác 8 file, UTF-8, newline/whitespace, 21 liên kết nội bộ, công thức thời gian/bin/butterfly | PASS; không có liên kết nội bộ hỏng hoặc file triển khai mới |
| V01-B | SHA-256 của 170 byte đầu README sau bổ sung so với file gốc | PASS; nội dung README ban đầu được giữ nguyên từng byte |
| V02 | HTMLParser: 28 ID duy nhất, đủ S1–S10, không phụ thuộc asset ngoài; Node.js VM thực thi JavaScript với DOM/timer giả lập | PASS phạm vi cấu trúc và logic: đủ 17 bước, 10 tầng; trước/sau, phát/dừng, tự dừng cuối, phát lại, đổi tốc độ, thanh vị trí và reset |
| V03 | 28 đường dẫn thử `git check-ignore --no-index -z --stdin` | PASS: 12 đường dẫn temp/build/env/private bị bỏ qua; 16 đường dẫn tài liệu/source/vector công khai được giữ |
| V03-B | Kiểm kê file cuối và `git status --short --branch`; `git diff --check` | PASS phạm vi G0; vẫn chưa có commit trên main; chỉ README và tài liệu mới; không có thay đổi dữ liệu |

Hai bộ kiểm tra độc lập được truyền qua stdin PowerShell vào `python -` và
`node -`, không lưu mã triển khai trong repo. Bộ Python dùng pathlib, re,
HTMLParser, hashlib, math và subprocess; bộ Node dùng fs, vm và assert/strict,
đọc script từ chính HTML và kích hoạt handler/timer để kiểm tra hành vi.
Kết quả bộ Python: `files=8`, `valid_local_links=21`, `html_ids=28`,
`ignore_probes=28`, tất cả assertion đạt. Bộ Node: `steps=17`, `fft_stages=10`,
các điều khiển và dừng cuối chuỗi đều đạt. Trong lần kiểm tra đầu, wrapper
stdin gặp CRLF/Unicode của PowerShell; đã sửa wrapper dùng NUL cho Git và
assert không phụ thuộc encoding console, sau đó chạy lại cả hai bộ thành công.

Vì các file hiện chưa được Git theo dõi, `git diff --check` riêng lẻ chưa đủ;
bộ Python đã kiểm tra UTF-8, trailing whitespace và newline cho cả 8 file.
Các đường dẫn thử ignore chỉ được gửi vào Git qua stdin, không tạo dữ liệu giả.

**Kết luận cổng G0: PASS trong phạm vi khởi tạo tài liệu và kiểm kê.**
Chưa kiểm tra hiển thị/thao tác trong trình duyệt thật; V02 chỉ chứng minh cấu
trúc và logic bằng harness, không chứng minh bố cục pixel hoặc hoạt động board.
Thiếu compiler/simulator tiếp tục là đầu việc trước các giai đoạn liên quan.
Không tự chuyển sang G1.

V10–V80: **NOT RUN**, nằm ngoài G0. Chưa kiểm thử cảm biến, firmware,
FFT C, RTL, tổng hợp hoặc phần cứng.
