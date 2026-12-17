<p align="center"><b><a href="#english">English</a> · <a href="#tieng-viet">Tiếng Việt</a></b></p>

<a id="english"></a>

# Hi, I'm Hoang Dang Khoa !

Final-year student in **Control and Automation Engineering Technology** at the
**University of Technology and Education – The University of Da Nang** (expected graduation 2027), based in Da Nang, Vietnam.

I focus on **embedded systems and autonomous mobile robots**, and I like building complete systems end to end: PCB, firmware, Linux software and the mechanical frame.

- 🔧 Embedded: ESP32, Arduino (C++ / PlatformIO), Raspberry Pi 4 (Python, Linux)
- 👁️ Vision: camera calibration, AprilTag detection and 3D pose estimation (OpenCV)
- 🛠️ Hardware: single-layer PCB design and in-house fabrication, mechanical design in Autodesk Inventor, 3D printing
- 🏭 Automation: PLC S7-1200 / TIA Portal, MATLAB/Simulink, two internships in factory electrical maintenance

### ⭐ Featured project: AprilTag-guided AGV (graduation thesis)

An autonomous ground vehicle that localizes itself with a camera and AprilTag markers, then drives to target cells on a grid map.

<!-- Thêm GIF xe chạy khi có:
<p align="center">
  <img src="LINK_GIF" width="600" alt="AGV demo">
</p>
-->

| Part | What I built |
|---|---|
| Architecture | Raspberry Pi 4 (vision, localization, web UI) ↔ UART protocol with checksum ↔ ESP32 (real-time control) |
| Vision | Camera calibration, AprilTag detection and 3D pose estimation |
| Firmware | ESP32 C++ (PlatformIO): motors + encoders, IMU (MPU6050), path planning, ToF obstacle stop, INA219 battery monitor |
| Software | Python on the Pi with a Flask web map to send goals and watch the robot live |
| Hardware | Self-designed, self-fabricated single-layer PCB; multi-layer 3D-printed frame designed in Autodesk Inventor |
| Process | ~300 commits, versioned releases, test logs and measurements |

<!-- Thêm ảnh khi có:
| System diagram | PCB | 3D frame |
|---|---|---|
| ![](LINK_SO_DO) | ![](LINK_PCB) | ![](LINK_KHUNG) |
-->

> Source code is private (thesis project). Code walkthrough available on request.

### Other projects

- **QR product sorting with PLC** (course project): camera QR scanning + PLC S7-1200 (TIA Portal), KEPServerEX, LabVIEW monitoring, servo mechanism.
- **[minecraft-mods](https://github.com/HdkhoaXXI/minecraft-mods)**: Fabric mod for Minecraft adding AI behavior to foxes (Java).

---

<a id="tieng-viet"></a>

# Xin chào, mình là Hoàng Đăng Khoa !

Sinh viên năm cuối ngành **Công nghệ Kỹ thuật Điều khiển và Tự động hóa**,
**Trường Đại học Sư phạm Kỹ thuật – Đại học Đà Nẵng** (dự kiến tốt nghiệp 2027), sống tại Đà Nẵng.

Mình tập trung vào **hệ thống nhúng và robot tự hành**, thích tự làm trọn một hệ thống: mạch PCB, firmware, phần mềm Linux và khung cơ khí.

- 🔧 Nhúng: ESP32, Arduino (C++ / PlatformIO), Raspberry Pi 4 (Python, Linux)
- 👁️ Xử lý ảnh: hiệu chuẩn camera, nhận diện AprilTag, ước lượng tư thế 3D (OpenCV)
- 🛠️ Phần cứng: thiết kế và tự gia công PCB một lớp, thiết kế cơ khí Autodesk Inventor, in 3D
- 🏭 Tự động hóa: PLC S7-1200 / TIA Portal, MATLAB/Simulink, hai đợt thực tập bảo trì điện tại nhà máy

### ⭐ Dự án nổi bật: Robot AGV định vị bằng AprilTag (đồ án tốt nghiệp)

Xe tự hành tự xác định vị trí bằng camera và thẻ AprilTag, rồi tự chạy tới ô đích trên bản đồ lưới.

| Phần | Mình đã làm |
|---|---|
| Kiến trúc | Raspberry Pi 4 (xử lý ảnh, định vị, giao diện web) ↔ giao thức UART có checksum ↔ ESP32 (điều khiển thời gian thực) |
| Xử lý ảnh | Hiệu chuẩn camera, nhận diện AprilTag, ước lượng tư thế 3D |
| Firmware | ESP32 C++ (PlatformIO): động cơ + encoder, IMU (MPU6050), lập đường đi, dừng tránh vật cản bằng ToF, đo pin INA219 |
| Phần mềm | Python trên Pi, bản đồ web Flask để giao điểm đến và theo dõi xe trực tiếp |
| Phần cứng | Tự thiết kế, tự gia công PCB một lớp; khung nhiều tầng in 3D thiết kế bằng Autodesk Inventor |
| Quy trình | ~300 commit, phát hành theo phiên bản, có nhật ký kiểm thử và số đo |

> Mã nguồn để riêng tư (đồ án tốt nghiệp). Có thể trình bày chi tiết code khi được yêu cầu.

### Dự án khác

- **Phân loại sản phẩm bằng mã QR + PLC** (đồ án chuyên ngành): camera quét QR + PLC S7-1200 (TIA Portal), KEPServerEX, giám sát LabVIEW, cơ cấu servo.
- **[minecraft-mods](https://github.com/HdkhoaXXI/minecraft-mods)**: mod Fabric cho Minecraft, thêm hành vi AI cho cáo (Java).

---

### 🧰 Tech stack

`C++` `Python` `ESP32` `Arduino` `Raspberry Pi` `PlatformIO` `OpenCV` `AprilTag` `Flask` `Linux` `Git` `Autodesk Inventor` `PLC S7-1200` `MATLAB/Simulink`
