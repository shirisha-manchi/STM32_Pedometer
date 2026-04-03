# 📟 STM32 Pedometer (MPU6050 + FreeRTOS)

## 📌 Overview
This project implements a real-time pedometer (step counter) using an STM32 microcontroller and the MPU6050 sensor. It uses accelerometer and gyroscope data along with FreeRTOS multitasking to detect and count steps.

---

## 🎯 Features
- Real-time step detection  
- FreeRTOS-based multitasking  
- Timer-driven sampling (20 ms)  
- Motion analysis using accelerometer + gyroscope  
- Queue-based communication  
- UART output for step count  

---

## 🛠️ Hardware
- STM32F4 Series MCU  
- MPU6050 Sensor  
- I2C and UART interface  

---

## 💻 Software
- STM32CubeIDE  
- Embedded C  
- FreeRTOS  
- HAL Drivers  

---

## ⚙️ Working
- Sensor data (Ax, Ay, Az, Gy) is read via I2C  
- Acceleration magnitude is calculated  
- Swing motion is detected using gyro  
- A step is counted when thresholds are crossed  
- Step count is sent via queue and printed using UART  

---

## 🔧 Key Parameters
```c
#define THRESHOLD 19000.0f
#define SWING_SPEED_THRESHOLD 20.0f
#define ACCEL_SCALE 16384.0

## 🧵 FreeRTOS Tasks
Timer Task → triggers sensor read
Processing Task → detects steps
Notify Task → prints step count
#define GYRO_SCALE 131.0f
