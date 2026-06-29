# 🌤️ ESP32-C3 Smart Weather Station | Zephyr RTOS

A real-time embedded weather station built on the **ESP32-C3 SuperMini** using **Zephyr RTOS v4.3.0**. The project demonstrates RTOS-based multitasking, thread synchronization, peripheral driver integration, and efficient I²C resource management while monitoring environmental conditions through an OLED display.

---

# 📖 Overview

This project was developed to gain hands-on experience with **real-time embedded firmware development** using Zephyr RTOS.

The system continuously acquires temperature and humidity data from an **AHT10 sensor**, displays it on an **SSD1306 OLED**, controls PWM peripherals, stores persistent data in flash memory, and uses RTOS synchronization primitives to safely coordinate concurrent tasks.

The firmware emphasizes modular design, scalability, and efficient hardware resource management.

---

# 🚀 Features

* Zephyr RTOS based multithreaded firmware
* Real-time temperature and humidity monitoring
* SSD1306 OLED display interface
* Thread-safe I²C communication
* Flash-based persistent storage using NVS
* Dual-channel PWM generation
* GPIO interrupt handling
* Software timers and kernel timers
* Watchdog Timer (WDT) for fault recovery
* LED heartbeat for system health monitoring

---

# 🏗 Software Architecture

The firmware is organized into independent modules:

```
                Main Application
                      │
      ┌───────────────┼────────────────┐
      │               │                │
      ▼               ▼                ▼
Display Task     Sensor Task      PWM Manager
      │               │
      └─────── I²C Bus Manager ───────┘
              (Mutex Protected)
                      │
          SSD1306 OLED & AHT10 Sensor
                      │
               Flash NVS Storage
```

---

# ⚙️ RTOS Design

## Threads

| Thread       | Priority   | Responsibility         |
| ------------ | ---------- | ---------------------- |
| Main Thread  | Default    | System initialization  |
| Display Task | 7          | OLED rendering         |
| Sensor Task  | 7          | AHT10 data acquisition |
| PWM Manager  | Background | PWM signal generation  |

---

## Synchronization

The project uses multiple Zephyr RTOS synchronization mechanisms:

* Mutex (`i2c_mutex`) for shared I²C bus access
* Binary Semaphores
* Kernel Timers
* Atomic operations
* GPIO Interrupts

These mechanisms ensure safe concurrent access to shared peripherals while maintaining deterministic behavior.

---

# 🔌 Hardware Components

| Component                         | Interface     |
| --------------------------------- | ------------- |
| ESP32-C3 SuperMini                | MCU           |
| SSD1306 OLED Display              | I²C           |
| AHT10 Temperature/Humidity Sensor | I²C           |
| Status LED                        | GPIO          |
| PWM Outputs                       | GPIO2 & GPIO3 |

---

# 📡 Peripheral Configuration

## I²C

* Standard Mode (100 kHz)
* Shared between OLED and AHT10
* Mutex-protected access

---

## PWM

| GPIO  | Frequency | Duty Cycle |
| ----- | --------- | ---------- |
| GPIO2 | 20 kHz    | 10%        |
| GPIO3 | 10 kHz    | 20%        |

---

## Storage

* Zephyr NVS
* Flash persistence
* Boot counter
* Configuration storage

---

## Watchdog

A 3-second watchdog timer continuously monitors firmware execution and automatically resets the system if a task becomes unresponsive.

---

# 🛠 Technologies Used

* C
* Zephyr RTOS 4.3
* ESP32-C3
* DeviceTree
* GPIO
* I²C
* PWM
* Kernel Timers
* Mutexes
* Binary Semaphores
* Watchdog Timer
* Flash Memory (NVS)

---

# 📂 Project Structure

```
.
├── app/
├── boards/
├── drivers/
├── src/
├── include/
├── dts/
├── img/
├── prj.conf
├── CMakeLists.txt
└── README.md
```

---

# 🧠 Embedded Concepts Demonstrated

* RTOS Task Scheduling
* Thread Synchronization
* Mutex-based Resource Protection
* Peripheral Driver Development
* DeviceTree Configuration
* Interrupt Handling
* Flash Memory Management
* Watchdog Integration
* Embedded Debugging
* Concurrent Programming

---

# 📈 Future Improvements

* Wi-Fi connectivity
* BLE sensor broadcasting
* MQTT cloud integration
* OTA firmware updates
* SD card data logging
* Low-power sleep modes
* FreeRTOS port comparison

---

# 📷 Hardware

## ESP32-C3 SuperMini Pinout

![ESP32-C3 Pinout](img/pinout.png)

## Circuit Diagram

![Circuit](img/circuit.png)

## ESP32-C3 Schematic

![ESP32-C3 Circuit](img/esp32c3_circuit.png)

---

# 📊 Memory Usage

![Memory Report](img/memory_usage_report.png)

---

# ⚡ Flashing Firmware

![Firmware Flash](img/flash_fw.png)

---

# 🎯 Learning Outcomes

This project strengthened my understanding of:

* Real-Time Operating Systems (RTOS)
* Embedded firmware architecture
* Thread-safe peripheral communication
* DeviceTree configuration
* Embedded synchronization primitives
* Hardware abstraction
* Embedded debugging and system reliability

---

## 👨‍💻 Author

**Krishna Sai Kaushik Nivarthi**

Embedded Systems | Firmware Development | RTOS | IoT | Machine Learning

⭐ If you found this project useful, consider starring the repository.
