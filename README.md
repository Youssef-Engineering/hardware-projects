# Hardware Projects – Youssef Hamadache

Electrical design work from my university design teams. Schematics designed in **KiCad**.

## UW Electrium Mobility – e-HPVC Winter 2027 electric-assist vehicle
Three boards that power, monitor and display the vehicle's electric-assist system. They talk to each other over I2C through a shared board-to-board interface.

### 1. Power Distribution Board (main board) – `electrium-ehpvc/1_Power_Distribution_Board.pdf`
- **MCU:** STM32F407VGTx
- **Input:** 36V battery through a **20A main fuse** and **SMBJ48CA TVS** diode for surge protection
- **E-STOP:** normally-closed latching switch that cuts **only the motor rail**, so logic, telemetry and accessories stay live
- **Accessory rail:** separate **3A fused** 36V output
- **Power regulation:** **LM5161 buck converter (36V → 5V)**, then **AMS1117 LDO (5V → 3.3V)**, with an input undervoltage lockout divider
- **Monitoring:** resistor dividers scale battery and E-STOP voltages into the STM32 ADC range, with 100nF filter capacitors
- **Interfaces:** UART telemetry, SWD programming header, throttle output, buzzer driver (BSS138 MOSFET) and status LED
- PCB layout in progress

### 2. Sensor & Data Logging Board – `electrium-ehpvc/2_Sensor_Data_Logging_Board.pdf`
- **INA238** high-side current/voltage monitor (85V-rated) on a low-resistance shunt, read over **I2C**
- **MicroSD card logger over SPI** to record power data during endurance races
- 4.7k I2C pull-up resistors and decoupling capacitors

### 3. Driver Display Board – `electrium-ehpvc/3_Driver_Display_Board.pdf`
- **I2C OLED display** showing speed, battery state of charge and system faults to the driver
- **Screen-toggle button** with a 10k pull-up so the input never floats

## Skills shown
Schematic capture (KiCad) · power electronics (buck + LDO regulation, fusing, TVS protection) · safety design (E-STOP) · STM32 · I2C · SPI · UART · SWD · current/voltage sensing · data logging

Other projects: [data-science-projects](https://github.com/Youssef-Engineering/data-science-projects)
