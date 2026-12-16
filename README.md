# EMI Filtering for 4–20 mA Industrial Sensors

Low-cost signal-conditioning interface that reduces EMI from industrial motors on 4–20 mA sensor loops. An RC low-pass filter (15.9 Hz cutoff) attenuates high-frequency noise, and a 24-bit ADS1256 ADC with an Arduino digitizes and further filters the readings.

## Problem

Three-phase motor EMI corrupts 4–20 mA sensor readings (pressure, flow, pH, TDS, temperature) in an industrial desalination system.

## Signal Chain

120 Ω shunt → 10 kΩ / 1 µF RC low-pass filter (15.9 Hz) → ADS1256 24-bit ADC → Arduino Uno R3

**Why 120 Ω:** With the ADS1256 input buffer enabled, analog inputs must stay between 0 V and AVDD − 2 V (3 V at AVDD = 5 V). At 20 mA full scale, 20 mA × 120 Ω = 2.4 V, leaving 0.6 V of headroom. A standard 250 Ω shunt would produce 5 V and exceed the limit.

**Accuracy spec:** ±0.5% of span. The span is 16 mA × 120 Ω = 1.92 V, so the error budget is ±9.6 mV.

## Simulated Results (LTspice)

All results are simulated with ideal sources; hardware measurements come in spring 2027. Schematics are in [`sim/`](sim/).

| Simulation | What it tests | Result |
|---|---|---|
| `capstone_test` | 1 mA, 60 Hz noise on a 12 mA loop | 3.9x reduction at 60 Hz |
| `sim1_adc_loading` | 10 MΩ load vs 150 kΩ (ADS1256 buffer off) | 1.5 mV vs 91 mV error at 12 mA (spec ±9.6 mV) |
| `sim2_step_response` | 4→20 mA step, Cf = 1 / 2.2 / 4.7 µF | Settling to 0.5%: 54 / 118 / 252 ms; 60 Hz reduction: 3.9x / 8.4x / 18x |
| `sim3_monte_carlo` | Rf ±5%, Cf ±10%, 100 runs | fc ≈ 14–18 Hz; 60 Hz reduction ≈ 3.4–4.5x |
| `sim4_two_pole` | Two 10 kΩ / 1 µF stages in series | 17x at 60 Hz, ~144 ms settling |

<!-- Add plots after running each sim, e.g.:
![ADC loading](sim/plots/sim1_adc_loading.png)
-->

## Findings

1. **The ADS1256 input buffer must be enabled.** With the buffer off, the ADC's ~150 kΩ input resistance forms a divider with Rf and reads about 91 mV low, roughly 9x outside the ±9.6 mV budget.
2. **A single RC pole trades rejection for speed.** Raising Cf to 4.7 µF reaches ~18x at 60 Hz but settles in 252 ms, nearly 5x slower than the 1 µF design.
3. **A two-pole filter is the better upgrade.** It reaches ~17x at 60 Hz with ~144 ms settling, faster than a single pole with similar rejection. Its 20 kΩ series resistance makes the buffer requirement from finding 1 even stricter.
4. **Component tolerance shifts the cutoff by about ±15%**, but 60 Hz rejection stays between 3.4x and 4.5x, so the single-pole design is not sensitive to part variation.

The RC filter alone does not reach the 10x target at 60 Hz. The ADS1256's digital filter and firmware averaging close the remaining gap.

## Repository Layout

```
sim/        LTspice schematics (.asc) and plots/
docs/       Bill of materials
```

## Next Steps

- **Firmware:** SPI reads from the ADS1256, median/averaging filter, NAMUR NE43 fault flags (<3.6 mA, >21 mA)
- **Hardware testing:** measured noise with the motor on vs. off
- **PCB:** move from breadboard to a custom board
