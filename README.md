# Pedometer

Developed a pedometer using STM32 and MPU6050, designed to track steps through real-time motion sensing. The MPU6050 accelerometer and gyroscope data is processed by the STM32 microcontroller using C and I2C communication. A step detection algorithm is implemented to identify movement patterns and count steps accurately.

📌 Project Overview


This project implements a pedometer system using STM32 microcontroller and MPU6050 sensor to track steps based on real-time motion data. The system processes accelerometer and gyroscope signals to detect walking patterns and count steps accurately.

⚙️ Features


Real-time step detection

Motion sensing using MPU6050 (Accelerometer + Gyroscope)

I2C communication between STM32 and sensor

Noise reduction using filtering techniques

Efficient and low-power embedded implementation

🛠️ Hardware Requirements


STM32 Microcontroller (e.g., STM32F429ZIT6)

MPU6050 Sensor 

Connecting wires

💻 Software Requirements


STM32CubeIDE

Embedded C

STM32 HAL Libraries

🔌 Working Principle


MPU6050 continuously captures motion data.

STM32 reads data via I2C communication.

Signal processing and threshold-based logic are applied.

Peaks in acceleration are detected as steps.

🚀 How to Run


Clone or download the repository.

Open the project in STM32CubeIDE.

Connect the STM32 board and MPU6050 properly.

Build and flash the code to the microcontroller.

Observe step count output via serial monitor or debugging interface.

