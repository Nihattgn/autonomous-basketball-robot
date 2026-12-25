# Autonomous Basketball Shooting Robot (ELE 495 Senior Capstone — Group 3)

**Author / Team Member:** Mohammed Nihad Mahmood Mahmood (`231210088`)  
**Team (Group 3):** Arda Polat (`231201078`), Ahmet Musab Sert (`231201079`), Ceren Çetin (`221201063`), Mohammed Nihad Mahmood Mahmood (`231210088`)  
**Institution:** TOBB ETÜ — Department of Electrical & Electronics Engineering (Summer 2026)

## 📌 Overview
Autonomous mobile basketball-shooting robot built on **ESP32-S3 (PlatformIO / C++)** with a dedicated hoop ESP32 node, custom catapult/flywheel launcher, gyroscope-assisted navigation, color/line sensing, and ultrasonic ranging.

## 🛠 Hardware & Software Stack
- **MCU & Firmware:** ESP32-S3 DevKitC-1 (`PlatformIO`, C++), companion hoop ESP32 module
- **Sensors:** MPU6050 IMU/Gyroscope (`gyro.h`), HC-SR04 Ultrasonic (`hcsr04.h`), TCRT5000 Line Sensor (`tcrt5000.h`), TCS3200 Color Sensor (`tcs3200.h`)
- **Control:** Finite State Machine (`state_machine.h`), DC Motor PWM control (`motor.h`), Catapult actuation (`catapult.h`)
- **Engineering Management:** Full WBS, Gantt chart, LaTeX progress report, and final capstone report

## 📂 Repository Structure
- `firmware_esp32_s3/` — Latest robot firmware (`include/`, `src/`, `platformio.ini`)
- `firmware_hoop_esp32/` — Hoop-side ESP32 node code
- `project_management/` — Project plan (`plan.md`), WBS, and Gantt charts
- `reports/` — Final report (`ELE495_Final_Raporu.pdf`), LaTeX progress report, system diagrams, and route design
