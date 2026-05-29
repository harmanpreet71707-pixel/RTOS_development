# 🚀 RTOS on STM32F446RE

> Hands-on Embedded Systems and FreeRTOS experiments using the STM32F446RE Cortex-M4 microcontroller.

<p align="center">
  <img src="https://img.shields.io/badge/MCU-STM32F446RE-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/RTOS-FreeRTOS-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/IDE-STM32CubeIDE-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Core-ARM_Cortex_M4-red?style=for-the-badge">
</p>

---

# 📖 Overview

This repository contains a collection of **Embedded Systems** and **FreeRTOS** experiments developed on the **STM32F446RET6** microcontroller using **STM32CubeIDE**, **STM32 HAL**, and **FreeRTOS middleware**.

The project demonstrates the transition from:

* Bare-metal Embedded Programming
* Peripheral Configuration
* Timer & PWM Applications
* UART Communication
* RTOS Multitasking
* Synchronization Mechanisms
* Inter-Task Communication

This repository is ideal for:

* 🎓 Academic Lab Work
* 📚 RTOS Learning
* 💼 Embedded Systems Interview Preparation
* 🔬 STM32 Peripheral Exploration
* 🛠️ Hands-on Cortex-M4 Development

---

# ✨ Features

✅ GPIO Programming
✅ External Interrupt Handling
✅ UART Communication
✅ PWM Signal Generation
✅ Ultrasonic Sensor Interfacing
✅ FreeRTOS Task Scheduling
✅ Queue Communication
✅ Binary Semaphores
✅ Counting Semaphores
✅ SWV ITM Debugging
✅ CMSIS-RTOS V2 API
✅ Real-Time Task Management

---

# 🧠 Skills Demonstrated

* STM32 HAL Programming
* GPIO Configuration
* Timer & PWM Configuration
* USART Communication
* RTOS Task Scheduling
* Queue-Based IPC
* Binary & Counting Semaphores
* Interrupt Handling
* Deferred Interrupt Processing
* SWV ITM Debugging
* CMSIS-RTOS V2 API
* Preemptive Scheduling

---

# 🛠️ Hardware & Tools

| Item      | Details                 |
| --------- | ----------------------- |
| MCU       | STM32F446RET6           |
| Core      | ARM Cortex-M4 @ 180 MHz |
| Flash     | 512 KB                  |
| RAM       | 128 KB                  |
| RTOS      | FreeRTOS                |
| IDE       | STM32CubeIDE            |
| Framework | STM32 HAL               |
| Board     | Nucleo-F446RE           |

---

# 🧩 System Architecture

```text
+-----------------------+
|     Application       |
|  Tasks / Queues / IPC |
+-----------------------+
            |
            v
+-----------------------+
|      FreeRTOS         |
| Scheduler & Kernel    |
+-----------------------+
            |
            v
+-----------------------+
|      STM32 HAL        |
| GPIO | UART | TIMERS  |
+-----------------------+
            |
            v
+-----------------------+
|   STM32F446RET6 MCU   |
+-----------------------+
```

---

# 📂 Repository Structure

```text
RTOS-ON-STM32F446RE/
│
├── 01_GPIO_LED_Blink/
├── 02_Button_LED_Toggle/
├── 03_HCSR04_USART/
├── 04_PWM_LED_Control/
├── 05_FreeRTOS_Single_Task/
├── 06_FreeRTOS_Task_Priority/
├── 07_FreeRTOS_SWV_ITM_Tracing/
├── 08_FreeRTOS_Binary_Semaphore/
├── 09_Queue/
├── 10_Counting_Semaphore/
│
├── Docs/
├── Images/
└── README.md
```

---

# 🚀 Experiments Included

| Experiment           | Description                     |
| -------------------- | ------------------------------- |
| GPIO LED Blink       | Basic GPIO output control       |
| Button Toggle        | External interrupt handling     |
| HCSR04 USART         | Ultrasonic distance measurement |
| PWM LED Control      | PWM signal generation           |
| FreeRTOS Single Task | Basic RTOS task creation        |
| Task Priority        | Priority-based scheduling       |
| SWV ITM Tracing      | Real-time debugging             |
| Binary Semaphore     | Task synchronization            |
| Queue                | Inter-task communication        |
| Counting Semaphore   | Resource management             |

---

# ⚙️ Getting Started

## 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/RTOS-ON-STM32F446RE.git
```

---

## 2️⃣ Open in STM32CubeIDE

* Launch STM32CubeIDE
* Import Existing Projects
* Select project folder
* Build & Flash to board

---

## 3️⃣ Required Software

* STM32CubeIDE
* STM32CubeMX
* ST-Link Drivers
* FreeRTOS Middleware

---

# 📸 Demo & Screenshots

## GPIO LED Blink

*Add screenshot/gif here*

## FreeRTOS Task Scheduling

*Add screenshot/gif here*

## Queue Communication

*Add logic analyzer / serial monitor screenshot*

---

# 📚 Learning Outcomes

After completing these experiments, you will understand:

* RTOS fundamentals
* Real-time task scheduling
* Task synchronization
* Inter-process communication
* STM32 peripheral interfacing
* Embedded debugging techniques

---

# 🔮 Future Improvements

* Mutex Implementation
* Event Groups
* Software Timers
* ADC with DMA
* SPI/I2C Communication
* CAN Bus Interface
* Ethernet & LWIP
* OTA Firmware Update
* Low Power Modes

---

# 🤝 Contribution

Contributions are welcome!

If you'd like to improve this repository:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

# 📜 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Harmanpreet Singh**

Embedded Systems & RTOS Enthusiast

* STM32 Developer
* FreeRTOS Learner
* Electronics Engineer

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository
🍴 Fork the project
📢 Share with others

---

# 📬 Contact

Feel free to connect for collaboration or discussions on:

* Embedded Systems
* STM32 Development
* FreeRTOS
* ARM Cortex-M Projects
