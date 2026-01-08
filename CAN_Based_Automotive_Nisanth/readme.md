Name : Nisanth T

Date : 08/01/2026



📝Description: Designed a CAN-based automotive dashboard system using PIC microcontrollers to simulate real-time vehicle operations.

Multiple ECUs communicated over a shared CAN bus to transmit RPM, speed, gear, and indicator data. Analog and digital inputs were processed and displayed on a CLCD, with LEDs simulating turn indicators. The project provided hands-on experience in CAN communication, real-time embedded systems, and debugging.







ECU1.X – Speed \& Gear Transmitter

ECU2.X – Indicator \& RPM Transmitter

ECU3.X – CAN Receiver \& Display 





**### 🔧ECU1 – Speed \& Gear Transmitter**

\- Reads \*\*vehicle speed\*\* using ADC

\- Reads \*\*gear position\*\* using Matrix Keypad

\- Transmits \*\*Speed\*\* and \*\*Gear position\*\* to ECU3 via CAN



**## ✨Features**

\- Reads vehicle speed using ADC

\- Detects gear position using matrix keypad switches

\- Supports gear increment, decrement, and collision mode

\- Maintains current gear state internally

\- Transmits speed and gear data to ECU3 via CAN protocol



**### 🔧ECU2 – Indicator \& RPM Transmitter**

\- Reads \*\*Indicator status\*\* (Left / Right / Off) using switches

\- Reads \*\*Engine RPM\*\* using ADC

\- Transmits \*\*Indicator status\*\* and \*\*RPM\*\* to ECU3 via CAN



**## ✨Features**

\- Calculates RPM from ADC input

\- Reads indicator status (Left / Right / Off)

\- Transmits RPM and indicator data to ECU3 via CAN

\- Designed for real-time automotive signaling



**### 🔧ECU3 – CAN Receiver \& Display** 

\- Receives CAN messages from ECU1 and ECU2

\- Decodes data based on CAN Message IDs

\- Displays all vehicle parameters on \*\*CLCD\*\*



**## ✨Features**

\- Receives all data using CAN protocol

\- Identifies messages using CAN Message IDs

\- Processes speed, gear, RPM, and indicator data

\- Displays real-time vehicle information on 16×2 CLCD





**## ⚙️Requirements**

\- PIC18F4580

\- XC8 compiler

\- MPLAB X IDE





**## 🎯 Learning Outcomes**

\- Understanding CAN protocol fundamentals

\- Multi-ECU system design

\- Embedded C programming

\- ADC, keypad, and display interfacing

\- Real-time automotive data handling





