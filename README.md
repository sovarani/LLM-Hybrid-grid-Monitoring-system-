# Hybrid Power System – Intelligent Monitoring, Protection and Energy Management Using IoT and LLM

## 1. Project Overview

The **Hybrid Power System – Intelligent Monitoring, Protection and Energy Management System** is an Arduino-based prototype developed to integrate conventional grid supply and renewable solar energy with battery backup, automated source switching, real-time electrical monitoring and AI-assisted system analysis.

The primary objective is to develop an integrated platform capable of monitoring electrical parameters, identifying abnormal operating conditions, managing available power sources and providing meaningful diagnostic information to the user.

Unlike conventional electrical monitoring systems that primarily display measured parameters, this project combines hardware-based monitoring and relay control with IoT communication and a locally hosted Large Language Model (LLM). This allows the system to collect electrical data, evaluate operating conditions and generate understandable system-status reports and recommendations.

The prototype integrates an Arduino Nano, PZEM-004T energy monitoring module, four-channel relay arrangement, solar charge controller, battery, voltage sensor, HC-05 Bluetooth module, LCD display and a Python-based application integrated with Ollama for local LLM inference.

---

## 2. Project Objectives

The major objectives of the project are:

- To develop an integrated monitoring platform for grid and solar-based hybrid power systems.
- To monitor essential electrical parameters such as voltage, current, frequency, active power and power factor.
- To implement automatic source switching using a relay-based control mechanism.
- To incorporate solar energy storage through a battery and solar charge controller.
- To monitor DC battery voltage and identify low-battery conditions.
- To implement protection logic against abnormal electrical operating conditions.
- To establish wireless communication between the Arduino and computer using Bluetooth.
- To integrate a locally hosted LLM using Ollama for intelligent interpretation of electrical data.
- To provide real-time monitoring, system-status information and diagnostic suggestions.

---

## 3. System Architecture

The proposed system is divided into four major functional subsystems.

### 3.1 Grid Power Subsystem

The grid subsystem provides the conventional AC power source for the hybrid system.

The AC supply is monitored using the PZEM-004T module, which measures important electrical parameters. A separate transformer and rectifier arrangement provides DC power to the Arduino control circuit.

A 12V DC adapter is also incorporated into the load-side power arrangement to provide an alternative DC supply.

**Major components:**
- AC Grid Supply
- PZEM-004T Energy Monitoring Module
- Step-Down Transformer
- Rectifier Circuit
- DC Voltage Regulation
- 12V DC Adapter

### 3.2 Solar Power and Battery Subsystem

The solar subsystem is designed to utilize renewable energy and provide stored electrical energy when required.

The solar panel supplies energy to the battery through a solar charge controller. The charge controller regulates the charging process and provides protection against improper battery charging.

The stored DC energy passes through a diode and switching arrangement before reaching the DC-DC buck converter. The buck converter reduces the 12V battery supply to the required 5V output for the connected low-voltage load.

A DC voltage sensor monitors the battery-side voltage to help identify battery conditions.

**Solar power flow:**

Solar Panel → Solar Charge Controller → Battery → Diode → Switch → Buck Converter (12V to 5V) → DC Load

**Major components:**
- Solar Panel
- Solar Charge Controller
- Rechargeable Battery
- Protection Diode
- DC Switch
- DC Voltage Sensor
- 12V-to-5V Buck Converter
- DC Load

### 3.3 Control and Switching Subsystem

The Arduino Nano acts as the central processing and control unit of the system.

It receives electrical measurement data, evaluates predefined operating conditions and controls the relay arrangement according to the programmed logic.

A four-relay configuration is incorporated into the prototype:

- Two relays are allocated to the grid-side switching arrangement.
- Two relays are allocated to the solar-side switching arrangement.

This arrangement provides control over the respective power paths and supports source selection according to the programmed operating conditions.

The control system evaluates voltage, frequency and battery voltage conditions to determine the appropriate switching response.

### 3.4 IoT and Intelligent Analysis Subsystem

The communication and intelligent analysis subsystem connects the hardware monitoring unit with a computer-based application.

The HC-05 Bluetooth module transmits electrical measurement data from the Arduino Nano to a Python application. The Python program receives, processes and organizes the incoming information.

The processed electrical data is then supplied to a locally hosted Large Language Model through Ollama.

The LLM interprets the available measurements and generates understandable diagnostic information, including system status, abnormal-condition warnings and recommendations.

The use of a locally hosted model reduces dependence on external cloud-based AI services during inference.

---

## 4. Hardware Components and Their Functions

| Component | Function |
|---|---|
| Arduino Nano | Central processing and control unit of the system. |
| PZEM-004T | Measures AC voltage, current, frequency, active power and power factor. |
| HC-05 Bluetooth Module | Provides wireless communication between Arduino and computer. |
| 16×2 I2C LCD | Displays measured electrical parameters and system status. |
| Four-Channel Relay Arrangement | Controls grid-side and solar-side switching operations. |
| Solar Panel | Converts solar energy into electrical energy. |
| Solar Charge Controller | Regulates battery charging from the solar panel. |
| Rechargeable Battery | Stores solar energy and provides backup power. |
| Diode | Prevents reverse current flow in the DC power path. |
| DC Voltage Sensor | Monitors battery-side DC voltage. |
| Step-Down Transformer | Reduces AC voltage for the controller power supply. |
| Rectifier Circuit | Converts transformer output AC into DC. |
| 12V DC Adapter | Provides an alternative DC supply for the load. |
| Buck Converter | Steps down 12V DC to the required 5V output. |
| 7805 Voltage Regulator | Provides regulated 5V DC where used in the circuit. |
| Capacitors and Resistors | Support filtering, voltage regulation and circuit operation. |
| Potentiometer | Provides adjustable resistance for the associated circuit or display contrast. |
| Heat Sink | Helps dissipate heat from the voltage regulator. |
| DC Load | Demonstrates the operation of the prototype under different supply conditions. |

---

## 5. Electrical Parameters Monitored

The system monitors the following parameters:

| Parameter | Unit | Purpose |
|---|---|---|
| AC Voltage | V | Monitors grid supply voltage. |
| Current | A | Measures load current. |
| Frequency | Hz | Evaluates AC supply frequency. |
| Active Power | W | Indicates real electrical power consumption. |
| Power Factor | PF | Indicates the relationship between active and apparent power. |
| DC Battery Voltage | V | Monitors the battery-side voltage condition. |

The PZEM-004T is used for AC electrical measurements, while a separate DC voltage sensor is used for monitoring the battery-side voltage.

---

## 6. Software Implementation

### 6.1 Arduino Firmware Development

The Arduino Nano is programmed using the Arduino IDE with Embedded C/C++.

The firmware performs the following operations:

- Initializes the PZEM-004T energy monitoring module.
- Reads electrical parameters from the AC supply.
- Acquires DC battery voltage information.
- Compares measured values with predefined threshold limits.
- Executes relay switching logic according to the system conditions.
- Updates the 16×2 I2C LCD with measurement values and status information.
- Transmits monitoring data to the computer through Bluetooth.

### 6.2 Python-Based Data Processing

A Python application is developed to receive and process the data transmitted by the Arduino Nano.

The application performs the following tasks:

- Establishes serial communication through the HC-05 Bluetooth module.
- Receives electrical parameters in a structured CSV format.
- Extracts and organizes incoming measurement values.
- Processes the received data for system-condition analysis.
- Prepares structured information for the LLM.
- Displays the generated diagnostic information to the user.

### 6.3 Local LLM Integration Using Ollama

One of the important features of this project is the integration of a locally hosted Large Language Model using Ollama.

Instead of depending entirely on conventional threshold-based monitoring, the system uses an LLM to interpret electrical measurements and provide human-readable diagnostic information.

The Python application prepares a structured prompt containing the available electrical parameters and system conditions. This information is passed to the locally running LLM through Ollama.

The model generates an analytical response that can include:

- Interpretation of the current electrical operating condition.
- Identification of abnormal voltage conditions.
- Battery-voltage status analysis.
- Warning messages for potentially abnormal operating conditions.
- Suggestions for checking or monitoring the system.

The LLM functions as an intelligent analysis and advisory layer. The actual hardware protection and relay switching remain governed by the programmed Arduino control logic.

---

## 7. Working Principle

The overall operation of the system follows these stages:

**Stage 1 – Power Supply:**  
The system receives power through the available grid and solar-based arrangements. The solar panel charges the battery through the charge controller.

**Stage 2 – Electrical Measurement:**  
The PZEM-004T measures the AC electrical parameters, while the DC voltage sensor monitors the battery voltage.

**Stage 3 – Data Acquisition:**  
The Arduino Nano collects the measured information and processes it according to the programmed control logic.

**Stage 4 – Condition Evaluation:**  
The controller checks the measured parameters against predefined operating limits to identify normal and abnormal conditions.

**Stage 5 – Relay-Based Switching:**  
The four-relay arrangement controls the respective grid and solar power paths according to the implemented switching logic.

**Stage 6 – Local Display:**  
The 16×2 I2C LCD displays the electrical measurements and system operating status.

**Stage 7 – Bluetooth Communication:**  
The Arduino transmits the collected monitoring information to the computer using the HC-05 Bluetooth module.

**Stage 8 – Python Data Processing:**  
The Python application receives, separates and organizes the transmitted data.

**Stage 9 – LLM-Based Analysis:**  
The processed information is supplied to the locally hosted LLM through Ollama for intelligent interpretation.

**Stage 10 – Diagnostic Output:**  
The LLM generates system-status information, warnings and recommendations that are displayed through the Python interface.

---

## 8. System Performance and Testing

The prototype is evaluated under different operating conditions to examine its monitoring, protection and switching behaviour.

The major test scenarios include:

| Test Condition | Parameter Condition | Expected System Response |
|---|---|---|
| Normal Operation | Voltage within 200–240V, frequency 50Hz, battery above 12V | Normal monitoring and operation. |
| Low Voltage | Grid voltage below 200V | Abnormal voltage identification and configured switching response. |
| High Voltage | Grid voltage above 240V | High-voltage warning and configured protection response. |
| Low Frequency | Frequency below 50Hz | Abnormal frequency identification. |
| Grid Failure | Grid voltage becomes unavailable | Identification of grid failure and backup-source selection, subject to availability. |
| Low Battery | Battery voltage below 12V | Low-battery identification and configured source switching. |
| Overload Condition | Load current exceeds the configured limit | Overload identification and configured protection response. |
| Fault Condition | Abnormal operating parameters | Fault indication and corresponding programmed response. |

The prototype also demonstrates the transmission of real-time electrical data through Bluetooth and the generation of diagnostic messages using the local LLM.

*Note: The table represents the intended test conditions and configured responses. Actual measured results and successful protection actions should be documented separately based on hardware testing.*

---

## 9. Challenges Encountered and Solutions Implemented

During hardware development and integration, several practical challenges were encountered.

| Challenges | Solutions Implemented |
|---|---|
| Fluctuation in solar panel output | Integrated a battery and solar charge controller to support more stable energy availability. |
| Reverse current flow | Incorporated a diode in the DC power path. |
| Different voltage requirements | Used a DC-DC buck converter to obtain the required 5V output from the 12V battery supply. |
| Controller power supply arrangement | Implemented a transformer-rectifier-based DC supply for the Arduino control circuit. |
| Grid and solar source coordination | Developed a four-relay switching arrangement for source control. |
| Wireless data communication | Configured the HC-05 Bluetooth module and serial communication with Python. |
| Interpretation of electrical measurements | Integrated a locally hosted LLM through Ollama for understandable diagnostic analysis. |

---

## 10. Technology Stack

### Hardware
- Arduino Nano (ATmega328P)
- PZEM-004T Energy Monitoring Module
- HC-05 Bluetooth Module
- 16×2 I2C LCD
- Four-Channel Relay Arrangement
- Solar Panel and Charge Controller
- Rechargeable Battery
- DC Voltage Sensor
- Transformer and Rectifier
- 12V DC Adapter
- DC-DC Buck Converter

### Software
- Arduino IDE
- Embedded C/C++
- Python
- PySerial
- Ollama
- Locally Hosted Large Language Model
- Serial Communication (UART)
- Bluetooth Communication

---

## 11. Key Outcomes

The project demonstrates the integration of electrical monitoring, source management, hardware protection and AI-assisted analysis in a single prototype.

The major outcomes include:

- Development of an integrated grid and solar-based hybrid power monitoring prototype.
- Implementation of AC electrical parameter measurement using PZEM-004T.
- Integration of battery-based solar energy storage.
- Development of a four-relay source switching arrangement.
- Implementation of DC battery voltage monitoring.
- Real-time parameter visualization through an LCD.
- Wireless data transmission through HC-05 Bluetooth.
- Development of a Python-based monitoring and processing interface.
- Integration of Ollama for locally hosted LLM-based electrical data analysis.
- Generation of understandable system warnings and diagnostic recommendations.

---

## 12. Future Scope

The system can be further developed through the following improvements:

- **Advanced Energy Management:** Implement more sophisticated source-selection algorithms based on grid availability, solar generation and battery state.
- **Individual Source Monitoring:** Incorporate separate voltage, current and power measurements for grid, solar and battery subsystems.
- **Improved Battery Management:** Integrate battery state-of-charge estimation and advanced battery protection.
- **Advanced AI Analysis:** Improve the LLM-based diagnostic system using domain-specific electrical datasets and validated diagnostic rules.
- **Web-Based Dashboard:** Develop a graphical monitoring interface with historical data, graphs and fault logs.
- **IoT Connectivity:** Introduce internet-based remote monitoring and data logging.
- **Industrial Scalability:** Extend the design for higher-power applications with appropriately rated switching and protection equipment.
- **Standalone Edge Intelligence:** Deploy the monitoring and AI processing functions on an embedded computing platform.

---

## 13. Conclusion

The Hybrid Power System – Intelligent Monitoring, Protection and Energy Management System demonstrates a practical approach to combining conventional grid supply, renewable solar energy and battery storage with intelligent electrical monitoring and control.

By integrating Arduino-based data acquisition, PZEM-004T electrical measurement, relay-based switching, Bluetooth communication and a locally hosted LLM through Ollama, the prototype provides a unified platform for monitoring electrical conditions and generating meaningful diagnostic information.

The project highlights the potential of combining electrical engineering, embedded systems, renewable energy technology, IoT and artificial intelligence to develop smarter and more accessible energy management solutions.

---

## 14. Repository Structure

The repository can be organized as follows:

```text
Hybrid-Power-System/
│
├── Arduino_Code/
│   └── Hybrid_System_Controller.ino
│
├── Python_Application/
│   ├── main.py
│   ├── data_processing.py
│   └── llm_integration.py
│
├── Circuit_Diagrams/
│   ├── Block_Diagram.png
│   └── Circuit_Schematic.png
│
├── Hardware_Images/
│   ├── Complete_Prototype.jpg
│   ├── Solar_Subsystem.jpg
│   └── Control_Subsystem.jpg
│
├── Results/
│   ├── Normal_Condition.png
│   ├── Voltage_Warning.png
│   ├── Battery_Condition.png
│   └── LLM_Output.png
│
├── Documentation/
│   └── Project_Report.pdf
│
└── README.md
```

---

## 15. Project Information

**Project Name:** Hybrid Power System – Intelligent Monitoring, Protection and Energy Management System

**Controller:** Arduino Nano

**Communication:** HC-05 Bluetooth

**Energy Monitoring:** PZEM-004T

**AI Integration:** Local LLM using Ollama

**Programming Languages:** Embedded C/C++ and Python

**Project Domain:** Electrical Engineering, Renewable Energy, Embedded Systems, IoT and Artificial Intelligence

**Project Type:** Hardware and Software Integrated Prototype

**Application:** Hybrid Power Monitoring, Source Switching and Intelligent Electrical Analysis
