# 안녕하세요, 전장 임베디드 SW · 펌웨어 개발자 이민정입니다 👋

> **LEE MIN-JEONG** · 한국항공대학교 항공전자정보공학부 전기전자공학전공 (2027.02 졸업 예정)  
> **관심 분야**: Automotive Embedded SW · MCU Firmware (STM32 / Bare-Metal / FreeRTOS) · Vehicle Communication (CAN-FD) · Control Modeling (MATLAB/Simulink)  
> **Contact**: `alswjd5105@naver.com`

---

## Featured Engineering Projects

### 1. CAN-FD 기반 분산 제어 자율주행 RC카 — Main·Sensing ECU 펌웨어 및 EKF 설계
`2026.04 – 2026.07` · 4인 팀 (캡스톤디자인 · NRF WE-Meet 수료) · **[포트폴리오 PDF 보기 (23p)](portfolio/LeeMinJeong_Automotive_Embedded_SW_Portfolio.pdf)** · **[실차 주행 시연 영상 (YouTube)](https://www.youtube.com/watch?v=MXOgNW0Z2NE)**

* **담당 역할**: STM32H753ZI 기반 Main·Sensing 노드 펌웨어 전체 구현, FreeRTOS 다중 주기 태스크 설계, 4-State EKF 상태추정 및 이상 복구(Watchdog/I2C) 설계
* **주요 구현**:
  * 3-Node CAN-FD+BRS(`1M/5Mbps`, `0x101–0x404`, `0x202` 50 Hz Global TimeSync) 분산 제어 구조에서 IMU(50 Hz)·MAG(20 Hz)·GPS(10 Hz, UART DMA+IDLE 수신/파싱 분리) 비동기 수집 처리
  * Encoder+Gyro DR 예측 기반 4-State EKF + GPS/MAG 조건부 약보정(Tiered Gate) 및 Heartbeat-gated IWDG · I2C 자동 재초기화 복구 구현
* **정량 검증 성과**: 팀 실외 통합 주행 **13 cycles 완주(누적 약 260.79 m, 평균 20.061 m / 이론 대비 99.93%, EKF 경로 기준 CTE 중앙값 0.145 m, ALIGN 재진입 79.8% 감소, 주행 중 Main reset 0건)** · 300초 **48,239 CAN-FD frames** 주기·누락 분석 *(※ FPGA 조종기 및 Motor 노드는 타 팀원 담당)*

---

### 2. DE1-SoC Nios II Bare-Metal 오실로스코프·스펙트럼 분석기 & LoRa 원격 경보 펌웨어
`2026.11 – 2026.12` · 2인 팀 (주도 · 마이크로프로세서응용) · **[저장소 보기](https://github.com/minjung030-del/DE1-SoC-BareMetal-DSO-LoRa)** · **[인터랙티브 펌웨어 해부 웹](https://minjung030-del.github.io/DE1-SoC-BareMetal-DSO-LoRa/)**

* **주요 구현**:
  * OS 없는 Nios II Bare-Metal 환경에서 Timer 0(IRQ0, 1 ms)·Audio Core(IRQ6, 8 kS/s) 2-IRQ 구조, WM8731 I2C 직접 초기화 및 1-point 전압 캘리브레이션(`1414 mVpk`)
  * `PIE=0` Atomic Snapshot(477샘플), 15 mV 히스테리시스 트리거, 32-bit DDS 정현파(`0–3.5 kHz`), Q2.14 64-pt 고정소수점 FFT, 30 fps 차분 VGA 렌더링, PS/2+조이스틱+KEY0 듀얼 포인터 통합
  * 하드웨어 UART 부재를 해결한 **Timer 1 기반 115200 bps 8N1 소프트웨어 비트뱅잉 UART**(`PIE=0` 바이트당 `86.8 µs` 최소화) → LoRa(E220) Mode 1/2 래치 경보 송신
* **검증 성과**: 실보드 **10개 검증 항목 ALL PASS**, 최장 인터럽트 마스킹 Timer 0 대비 **8.68%** / Audio FIFO 여유 대비 **< 2.2%**, 정적 RAM **3.35 KB** · 스택 **< 2 KB**

---

### 3. 12V 자동차 전동식 조향장치(C-EPS) 동역학 모델링·제어기 설계 및 Simulink 강인성 검증
`2026.11 – 2026.12` · 3인 팀 (설계·검증 주도 · 제어공학응용) · **[저장소 보기](https://github.com/minjung030-del/Automotive-EPS-Control)**

* **주요 구현**: 12 V 컬럼형 EPS 비선형 마찰·복원토크(`tanh`) 원점 선형화, Simulink 물리 플랜트 검증(전달함수 대비 오차 `< 10⁻⁴ rad`), 근궤적(PID+Lag) vs 보드선도(PI+Lead) 동일 조건 Batch 자동 비교 파이프라인(`run_all.m`)
* **검증 성과**: 12 V 포화 제약(보드선도 `10.46 V` 무포화 · PM `77.65°` · OS `0.21%` vs 근궤적 `64.87 V` 포화 · Ramp 오차 `1.25%` · 외란 회복 `0.314 s`) 트레이드오프 규명, Anti-windup 오버슈트 **-88.8%** 및 100 Hz 미분 필터 노이즈 **-92.97%** 확인

---

## Technical Stack

| Category | Skills & Tools |
| :--- | :--- |
| **Languages & Modeling** | `C (Embedded / Bare-Metal)` · `MATLAB / Simulink` · `Python (Log & Data Analysis)` |
| **MCU, RTOS & Linux** | `STM32H753ZI (Cortex-M7)` · `FreeRTOS / CMSIS-RTOS2` · `DE1-SoC Nios II/f` · `Raspberry Pi 5 / RDK X5 (Linux, Docker)` |
| **Protocols & Interfaces** | `CAN-FD + BRS` · `UART (DMA+IDLE, SW Bit-Banging)` · `I2C (Recovery)` · `SPI` · `PWM` · `LoRa (E220)` · `MQTT / RTSP` |
| **Debug & Verification** | `STM32CubeIDE` · `Intel FPGA Monitor Program` · `Oscilloscope` · `Logic Analyzer` · `InfluxDB / Grafana` · `Git` |

---

## Experience & Credentials

* **한국항공대학교** 항공전자정보공학부 전기전자공학전공 (`2023.03 – 2027.02 예정`)
* **전공 교과목 실습조교(TA)** — 기초회로 및 디지털실험 (`2025.09 – 2025.12`): 브레드보드 결선·계측기·디지털 회로 파형 오류 진단 및 현장 지도
* **MathWorks MATLAB/Simulink 집중 교육** (`2025.08.11 – 2025.08.20`): 전자 스로틀 폐루프 제어 모델링 및 V-Process 학습
* **ACTFL OPIc English — IM2** (`2026.09`)
