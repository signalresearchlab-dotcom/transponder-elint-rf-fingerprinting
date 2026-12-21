# Mode-S / ADS-B Transponder ELINT & Physical-Layer RF Fingerprinting

An **Electronic Intelligence (ELINT)** and **Signal Intelligence (SIGINT)** toolkit in **Python & NumPy** that extracts hardware-level RF signatures from 1090 MHz aircraft transponders (`2.4 MSPS` complex IQ captures).

Unlike standard protocol decoders that only read decoded bits, this project analyzes the **physical-layer RF waveform** of every individual burst to profile hardware clock drift, link budget, and flight dynamics.

## Core ELINT Capabilities
* **Transponder Oscillator Fingerprinting (CFO):** Measures per-burst Carrier Frequency Offset from `1090.000 MHz` (`-23.73 kHz` to `+199.80 kHz`), isolating distinct crystal oscillator signatures across **31 tracked emitters**.
* **Burst SNR & Link-Budget Profiling:** Computes burst-gated RSSI (`dBFS`) and Signal-to-Noise Ratio (`16.58 dB` – `21.21 dB` over a `-20.23 dBFS` baseline) correlated against 3D Slant Range (`4.7 km` – `633.6 km`).
* **Flight Phase & Approach Classification:** Combines barometric altitude with `TC=19` vertical rate (`ft/min`) to automatically separate **Final Approach / Descending** traffic (`-672` to `-2,688 ft/min`), **Departure / Climbing** traffic (`+896` to `+2,944 ft/min`), and **High-Altitude Cruise**.

## ELINT Physical-Layer Dashboard
![ELINT RF Fingerprinting Dashboard](visuals/elint_rf_fingerprinting_dashboard.png)

## Repository Contents
* `scripts/elint_transponder_fingerprinter.py` — Burst-gated IQ power, SNR, and FFT carrier frequency offset (CFO) extractor.
* `scripts/cpr_range_solver.py` — Global (`Even+Odd`) and receiver-anchored single-frame Local CPR solver for 3D slant-range geometry.
* `data/transponder_elint_signatures.csv` — Per-emitter hardware CFO, SNR, slant range, and flight-phase dataset.
* `visuals/elint_rf_fingerprinting_dashboard.png` — 4-panel ELINT RF signature & traffic density dashboard.

---

## Author & License

- **Author:** Shahnawaz Khurram — Principal RF & DSP Engineer
- **Organization:** [Signal Research Lab](https://github.com/signalresearchlab-dotcom)
- **License:** MIT License (`Copyright (c) 2026 Shahnawaz Khurram — Signal Research Lab`)

## Consulting, Custom R&D & Collaboration

![Signal Research Lab — Consulting & Collaboration](https://raw.githubusercontent.com/signalresearchlab-dotcom/transponder-elint-rf-fingerprinting/main/SIGNAL_RESEARCH_LAB_SERVICES.png)
