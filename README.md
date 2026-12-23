# EMI-Filtering-for-4-20-mA-Industrial-Sensors
Low-cost signal conditioning interface that reduces EMI produced by industrial motors on 4-20 mA sensor loops. An RC low-pass filter (15.9 Hz cutoff frequency) attenuates high-frequency noise, and a 24-bit ADS1256 ADC with an Arduino digitizes and further filters the readings.

## Problem
Three-phase motor EMI corrupting 4-20 mA readings (pressure, flow, pH, TDS, temperature) in an industrial 
desalination system.

## Signal chain
120 Ω shunt resistor -> 10k Ω 1 μF RC low-pass filter (15.9 Hz) -> ADS 1256 24-bit ADC -> Arduino Uno Rev3

## Decisions
**Why a 120 Ω Shunt:** With the ADS1256 input buffer enabled, analog input must stay between 0 V and AVDD - 2 V (3 V at AVDD = 5 V) At 20mA full scale, 20 mA x 120 Ω = 2.4 V, leaving 0.6 V of headroom. 

## Result and Findings:
Calculated filter attenuation: 63x at 1 kHz and 630x at 10 kHz.

## Next Steps: 
- Firmware: Read the ADS1256 over SPI and add digital filtering through Arduino Uno R3
- Hardware measurements and Testing: Build the circuit and measure noise before and after filtering
- PCB: Design a board once the prototype is tested
