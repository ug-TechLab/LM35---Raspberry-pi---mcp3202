# LM35 Temperature Monitoring using Raspberry Pi & Blynk IoT

## Project Overview

This project demonstrates an IoT-based temperature monitoring system using an LM35 temperature sensor, Raspberry Pi and MCP3202 ADC.

The LM35 senses the surrounding temperature and generates an analog voltage proportional to the temperature. MCP3202 ADC converts this analog signal into digital data, which is read and processed by Raspberry Pi using Python.

The calculated temperature is uploaded to Blynk IoT Cloud through Wi-Fi and displayed on a mobile or web dashboard for remote monitoring.

## Hardware Requirements

- Raspberry Pi 3 / 4
- LM35 Temperature Sensor
- MCP3202 ADC (12-bit)
- Jumper Wires
- Power Supply

## Software Requirements

- Raspberry Pi OS
- Python 3
- SPI Interface
- spidev library
- requests library
- Blynk IoT Account

## Working Principle

1. LM35 senses the surrounding temperature and generates an analog voltage.
2. MCP3202 ADC converts the analog voltage into a 12-bit digital value.
3. Raspberry Pi reads the ADC value through SPI communication.
4. Python calculates the corresponding temperature in °C.
5. The temperature data is sent to Blynk IoT Cloud using the HTTP API.
6. Blynk displays the temperature on the configured dashboard through Virtual Pin V0.

## Temperature Conversion

**ADC to Voltage:**

`Voltage = (ADC Value × Vref) / 4095`

**Voltage to Temperature:**

`Temperature (°C) = Voltage × 100`

Note: Vref must match the actual MCP3202 reference voltage used in the circuit and Python program.

## Blynk IoT Configuration

- Create a Blynk IoT account.
- Create a device template for temperature monitoring.
- Configure a Virtual Pin V0 datastream.
- Create a device using the template.
- Obtain the Device Authentication Token.
- Add a Gauge or Value Display widget to the dashboard.
- Link the widget to the Temperature datastream (V0).

## Python Libraries

Install the required libraries:

```bash
pip install spidev requests
```

Enable the SPI interface on Raspberry Pi before executing the program.

## How to Run

1. Connect LM35 to MCP3202 ADC.
2. Connect MCP3202 to Raspberry Pi using SPI.
3. Configure the Blynk IoT device and dashboard.
4. Enter your own Blynk Device Authentication Token in the Python program.
5. Execute the Python program:

```bash
python3 lm35_blynk.py
```

6. Observe the temperature readings on the Raspberry Pi terminal and Blynk dashboard.

## Expected Output

- Temperature readings displayed on the Raspberry Pi terminal.
- Temperature data uploaded to Blynk IoT Cloud.
- Real-time temperature monitoring through the Blynk mobile or web dashboard.

## Applications

- Smart home temperature monitoring.
- Environmental monitoring.
- Industrial temperature monitoring.
- Remote temperature monitoring systems.

## Project Structure

```text
LM35_BlynkIoT_RaspberryPi/
│
├── README.md
├── lm35_blynk.py
├── Interfacing_Diagram/
└── Output_dashboard/
```

## Result

Successfully interfaced the LM35 temperature sensor with Raspberry Pi using MCP3202 ADC and uploaded the measured temperature data to Blynk IoT Cloud for remote monitoring.
