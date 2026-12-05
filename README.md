<div align="center">

# 👋 Hi, I'm Minjee!

### Embedded Software · Edge AI · FPGA

STM32 펌웨어와 Linux 디바이스 드라이버로 센서·모터를 제어하고,
Jetson에서 영상 인식 모델을 실행하는 임베디드 개발자입니다.

</div>

---

## 🛠 Tech Stack

**Languages**

C · C++ · Python · Verilog HDL

**Firmware & Embedded Linux**

STM32 · AVR · FreeRTOS · STM32CubeIDE · Linux Device Drivers · Jetson Orin Nano

**Hardware Interfaces & FPGA**

CAN · UART · I²C · SPI · PWM · 엔코더 A/B · Basys 3 · Vivado · FSM

**Edge AI & Applications**

PyTorch · TensorFlow · YOLO · OpenCV · ONNX · TensorRT · Qt · SQLite · REST API · AWS

---

## 🚀 Featured Projects

### ⚙️ CAN DO · Motor Control & Diagnostics

Jetson·STM32·FPGA를 연결해 모터 엔코더 피드백 유실을 검증하는 팀 프로젝트입니다.

**담당** · NUCLEO-F103RB에서 FreeRTOS 기반 모터 제어, PWM 전·후진, 타이머 기반 엔코더 계수, INA226 전류·전압 측정과 CAN 보고를 구현했습니다. CAN 운전 허가 만료와 STOP 처리, 재기동 조건을 점검했습니다.

**진행 상태** · 펌웨어 빌드와 PC 모의 시험을 마쳤으며, 실물 통합 검증은 진행 중입니다.

<a href="https://github.com/hckim-dev/can-motor-diagnostics"><img src="assets/projects/can-do.png" width="390" alt="hckim-dev/can-motor-diagnostics 저장소"></a>

[모터 MCU 구현과 시험 기록](https://github.com/hckim-dev/can-motor-diagnostics/tree/master/firmware/motor-stm32)

### 📡 FPGA SPI Sensor Monitoring

Basys 3 두 대를 SPI로 연결해 온습도와 거리를 수집하고 OLED·FND·Qt에 표시하는 팀 프로젝트입니다.

**담당** · Slave FPGA에서 DHT11과 초음파 센서를 연동하고, 측정값을 SPI 응답으로 보내도록 구현했습니다. 센서 배선에 맞춰 Vivado 핀 제약도 정리했습니다.

<a href="https://github.com/hckim-dev/fpga-spi-sensor-monitoring"><img src="assets/projects/fpga-spi.png" width="390" alt="hckim-dev/fpga-spi-sensor-monitoring 저장소"></a>

### ⏱ FPGA Clock & Stopwatch

Verilog HDL과 FSM 기반 시계 및 스톱워치 구현

<a href="https://github.com/Minjee-Kwon/fpga_clock"><img src="assets/projects/fpga-clock.png" width="390" alt="Minjee-Kwon/fpga_clock 저장소"></a>

### 🍽 FPGA Microwave Controller

Basys 3와 Verilog HDL 기반 전자레인지 제어 시스템

로터리 시간 설정 · FSM 운전 제어 · DC 모터 정·역회전 · 서보 문 개폐 · FND 및 부저 알림

<a href="https://github.com/Minjee-Kwon/fpga-microwave"><img src="assets/projects/fpga-microwave.png" width="390" alt="Minjee-Kwon/fpga-microwave 저장소"></a>

[▶ 동작 영상 · 하드웨어 구성 · FSM 보기](https://github.com/Minjee-Kwon/fpga-microwave#동작-시연)

### 🚗 AI-based Parking Management

Qt, OpenCV, TensorFlow 및 ONNX를 활용한 차량 번호 인식 및 입·출차 관리 시스템

<a href="https://github.com/Parking-project-QT/car-recognition"><img src="assets/projects/parking.png" width="390" alt="Parking-project-QT/car-recognition 저장소"></a>

### 🌀 Linux Fan Control System

Jetson Orin Nano 기반 Linux 선풍기 제어 시스템

**담당** · 사용자 공간 제어 애플리케이션과 타이머 만료를 알리는 부저 드라이버 개발

<a href="https://github.com/twotwoship/Linux_fan"><img src="assets/projects/linux-fan.png" width="390" alt="twotwoship/Linux_fan 저장소"></a>

### ♻️ Smart Recycling Edge AI

YOLO 기반 폐기물 인식 및 TensorRT를 활용한 Edge AI 시스템

**담당** · 재활용품 재질 검출 모델 학습·비교와 PET 라벨·내용물 검사 모델 구성

<a href="https://github.com/hckim-dev/smart-recycling-edge-ai"><img src="assets/projects/smart-recycling.png" width="390" alt="hckim-dev/smart-recycling-edge-ai 저장소"></a>
