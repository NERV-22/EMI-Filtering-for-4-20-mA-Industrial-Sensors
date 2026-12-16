# Bill of Materials (prototype)

| Ref | Part | Value | Purpose |
|---|---|---|---|
| Rs | Shunt resistor | 120 Ω | Converts 4–20 mA loop current to 0.48–2.4 V |
| Rf | Filter resistor | 10 kΩ | RC low-pass filter |
| Cf | Filter capacitor | 1 µF | RC low-pass filter (fc ≈ 15.9 Hz) |
| U1 | ADS1256 | 24-bit ΔΣ ADC | Digitizes the filtered signal; input buffer must be enabled |
| U2 | Arduino Uno R3 | ATmega328P | Reads the ADC over SPI, digital filtering |

Tolerances and part numbers to be filled in once parts are ordered.
