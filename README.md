# Class-A RF power amplifier for 433 MHz

A single-stage, common-emitter Class-A power amplifier for the 433 MHz ISM band, designed and simulated at transistor level in Cadence Virtuoso with a generic 90 nm process kit.

433 MHz is a common band for small wireless devices such as remote controls and sensors. The power amplifier is the last stage before the antenna, so it decides how far the signal goes and how fast the battery drains.

![Transistor-level schematic with matching networks](images/rf-schematic.webp)

## Two versions

The work started as a course project and was then redesigned for a conference paper.

| Simulated at 433 MHz | Course project, July 2025 | Published design, 2026 |
| --- | --- | --- |
| Power gain | 10.11 dB | 23.42 dB |
| Peak power-added efficiency | 7.52% | 42.3% |
| Saturated output power | 18.01 dBm | 17.03 dBm |

More figures for the published design:

| Measure | Result |
| --- | --- |
| Output power at 1 dB compression | 13.9 dBm |
| Input third-order intercept | −1.16 dBm |
| Input and output reflection | −13.38 dB and −13.43 dB |
| Bias current | 24.59 mA |
| Stability | Unconditionally stable from 1 MHz to 1 GHz |

![Simulated gain against frequency](images/rf-gain.webp)

These are simulation results. The amplifier has not been fabricated.

## How it was designed (course version)

1. **Bias.** A 10 V supply and a 40 mA collector current put the transistor near the middle of its range, which Class-A needs. That gave an emitter resistor of 25 Ω and a collector resistor of 100 Ω.
2. **Without matching,** the gain (S21) was only 3.16 dB.
3. **Matching.** LC networks at the input and output were designed in QUCS Studio and brought back into Virtuoso, which raised the gain above the 10 dB target.
4. **Checks.** DC, AC, S-parameter, transient and power sweeps.

## Links

- Paper: [IEEE ICECTE 2026, doi 10.1109/ICECTE69292.2026.11429413](https://doi.org/10.1109/ICECTE69292.2026.11429413)
- Course presentation, report and plots: [the team's original repository](https://github.com/mohammad-al-hosan/Class_A_RF_Power_Amplifier_433MHz), kept by Mohammad Al Hosan Kanon
- [Video of the course presentation](https://youtu.be/OEaMlSve1Es)

The Cadence design library is not included, because the process kit has its own license.

## Team

Mohammad Al Hosan Kanon, Shohan Ahmed Rifat, Ilias Ahmad and Md. Alamgir Islam. The course version was made for EEE 466, Analog Integrated Circuits and Design Laboratory, BUET.
