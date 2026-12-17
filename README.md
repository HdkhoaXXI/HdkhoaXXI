# Hi, I'm Hoang Dang Khoa 👋

Final-year student in **Control and Automation Engineering Technology** at the
**University of Technology and Education – The University of Da Nang** (expected graduation 2027), based in Da Nang, Vietnam.

I focus on **embedded systems and autonomous mobile robots**, and I like building complete systems end to end: PCB, firmware, Linux software and the mechanical frame.

- 🔧 Embedded: ESP32, Arduino (C++ / PlatformIO), Raspberry Pi 4 (Python, Linux)
- 👁️ Vision: camera calibration, AprilTag detection and 3D pose estimation (OpenCV)
- 🛠️ Hardware: single-layer PCB design and in-house fabrication, mechanical design in Autodesk Inventor, 3D printing
- 🏭 Automation: PLC S7-1200 / TIA Portal, MATLAB/Simulink, two internships in factory electrical maintenance

---

## ⭐ Featured project: AprilTag-guided AGV (graduation thesis)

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

---

## Other projects

- **QR product sorting with PLC** (course project): camera QR scanning + PLC S7-1200 (TIA Portal), KEPServerEX, LabVIEW monitoring, servo mechanism.
- **[fox-ai-mod](https://github.com/HdkhoaXXI/fox-ai-mod)**: Fabric mod for Minecraft adding AI behavior to foxes (Java).

---

## Tech stack

`C++` `Python` `ESP32` `Arduino` `Raspberry Pi` `PlatformIO` `OpenCV` `AprilTag` `Flask` `Linux` `Git` `Autodesk Inventor` `PLC S7-1200` `MATLAB/Simulink`
