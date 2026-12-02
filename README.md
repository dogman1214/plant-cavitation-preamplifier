# Plant Cavitation Preamplifier & Acoustic Sensing Pipeline

> Open-Hardware 20–150 kHz Ultrasonic Signal Conditioning and High-Speed Data Acquisition System for Non-Invasive Early Detection of Plant Drought Stress.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Scientific & Engineering Specifications](#scientific--engineering-specifications)
- [Cost Analysis & Comparison](#cost-analysis--comparison)
- [Hardware Architecture & Circuit Design](#hardware-architecture--circuit-design)
- [Repository Structure](#repository-structure)
- [Getting Started & Hardware Assembly](#getting-started--hardware-assembly)
- [Firmware & Software Pipeline](#firmware--software-pipeline)
- [Calibration & Testing Protocol](#calibration--testing-protocol)
- [License & Authors](#license--authors)

---

## Project Overview

Drought stress induces high hydraulic tension within plant xylem vessels, causing water column rupture and micro-air bubble formation known as **xylem cavitation or embolism**. Each cavitation event releases a transient acoustic burst in the **ultrasonic spectrum between 20 kHz and 150 kHz**.

Commercial acoustic emission (AE) preamplifiers and monitoring systems typically cost $3,000 or more, presenting a significant barrier for research projects. This repository provides an open-hardware, low-cost alternative consisting of a custom preamplifier printed circuit board (PCB) and high-throughput data acquisition system designed to:

1. Interface directly with high-impedance PVDF piezoelectric film sensors (**PolyK SDT1-028K**).
2. Filter out ambient laboratory noise (<20 kHz) and high-frequency RF interference (>150 kHz).
3. Amplify microvolt-level acoustic pulses with adjustable gain (10x to 100x).
4. Shift DC bias (+1.65 V) and clamp signals safely (0.0 V to 3.3 V) for direct sampling by a **Teensy 4.1** microcontroller.
5. Stream continuous raw binary data to a 128GB microSD card for post-processing in Python using SciPy and NumPy.

---

## Scientific & Engineering Specifications

| Parameter | Specification | Functional Description |
| :--- | :--- | :--- |
| **Frequency Bandwidth** | 20 kHz to 150 kHz | 2nd-order Sallen-Key active bandpass filter |
| **Input Sensor Interface** | PolyK SDT1-028K PVDF Film | Coaxial BNC connector with shielded lead |
| **Input Impedance** | 10 MΩ | Prevents loading high-Z PVDF piezoelectric sensor |
| **Preamplifier Core** | OPA2134 (Dual JFET Op-Amp) | Ultra-low noise (8 nV/√Hz), high input impedance |
| **Adjustable Gain** | 10x (20 dB) to 100x (40 dB) | Trimpot adjustable for dynamic range tuning |
| **DC Offset Bias** | +1.65 V | Precision voltage divider off 3.3V rail for 12-bit ADC |
| **Overvoltage Protection** | BAT54S Dual Schottky Diodes | Hard clamping at 0.0 V and 3.3 V for ADC safety |
| **Microcontroller** | Teensy 4.1 (ARM Cortex-M7) | 12-bit ADC sampling continuously at 100 kHz |
| **Storage Stream** | SDIO Native Interface (`SdFat`) | Direct binary logging to 128GB microSD (~17.3 GB/day) |
| **Target Budget** | $321.55 total project cost | Hardware PCB component cost: $15 to $35 |

---

## Cost Analysis & Comparison

| Component / System | Commercial Equivalent | Open-Hardware Custom PCB | Cost Savings |
| :--- | :--- | :--- | :--- |
| **Acoustic Preamplifier** | $3,000+ (MISTRAS / Physical Acoustics) | $15 – $35 (Custom OPA2134 PCB) | ~99% Reduction |
| **Sensor & Data Logger** | $1,500+ (Dedicated AE Data Logger) | $35.00 (Teensy 4.1) | ~97% Reduction |
| **Total System Cost** | $4,500+ | $321.55 (Including tote, foam, sensors, PCB) | ~93% Reduction |

---

## Hardware Architecture & Circuit Design

```text
[ Plant Leaf Lamina ]
        |
        | (Xylem cavitation snap under hydraulic tension; 20-150 kHz acoustic wave)
        v
[ PolyK SDT1-028K Piezo Sensor ]
        |
        | (PVDF film converts physical vibration to microvolt-level AC electrical signal)
        v
[ Coaxial Cable & BNC Male Plug ]
        |
        | (Outer braided shield blocks ambient 60 Hz EMI hum)
        v
[ BNC Female Jack on Custom PCB ]
        |
        +---> 10 MΩ Input Resistor & OPA2134 High-Z JFET Buffer Stage
        |
        +---> 20 kHz to 150 kHz 2nd-Order Sallen-Key Active Bandpass Filter
        |
        +---> Variable Gain Stage (10x to 100x via Trimpot)
        |
        +---> +1.65V DC Bias Offset (Centers AC waveform for 0V-3.3V ADC range)
        |
        +---> BAT54S Dual Schottky Clamping Diodes (Protection at 0.0V and 3.3V)
        v
[ Teensy 4.1 Microcontroller (Pin A0) ]
        |
        | (Continuous 100 kHz 12-bit ADC sampling into RAM ring buffer)
        v
[ 128GB microSD Card (SDIO Interface) ]
        |
        | (High-throughput raw binary data streaming via SdFat)
        v
[ Offline Python Processing Pipeline ]
        | (Spike detection, FFT spectral analysis, soil moisture correlation plotting)
```

### Circuit Design Highlights

1. **High-Z Input Buffer:** The 10 MΩ input resistor matched with the JFET-input OPA2134 prevents signal attenuation caused by sensor loading.
2. **Active Filtering:** The Sallen-Key 2nd-order high-pass filter ($f_c = 20\text{ kHz}$) suppresses mechanical vibrations, HVAC noise, and 60 Hz mains hum. The low-pass filter ($f_c = 150\text{ kHz}$) prevents high-frequency alias noise.
3. **ADC Protection:** The BAT54S Schottky diodes prevent negative transients below 0.0 V and overvoltage spikes above 3.3 V from reaching the Teensy 4.1 ADC pin.

---

## Repository Structure

```text
plant-cavitation-preamp/
├── README.md                          <-- Master technical documentation and specification
├── LICENSE                            <-- CERN Open Hardware License v2 (Permissive) / MIT
├── hardware/
│   ├── preamp_schematic.kicad_sch     <-- Native KiCad schematic file (OPA2134 + Bandpass + Clamping)
│   ├── bom.csv                        <-- Complete Bill of Materials (components, footprints, cost)
│   └── docs/
│       ├── bnc_wiring_guide.md        <-- BNC female jack pinout and coaxial shield grounding
│       └── pcb_layout_guidelines.md   <-- Ground plane shielding and decoupling capacitor layout
├── firmware/
│   └── teensy_logger/
│       ├── teensy_logger.ino          <-- Teensy 4.1 C++ high-speed ADC sampling sketch
│       └── RingBufferSD.h             <-- Direct SDIO binary RAM buffer stream implementation
├── software/
│   ├── dsp_pipeline.py                <-- Python SciPy: 20-150 kHz Butterworth filter and peak detector
│   ├── binary_log_parser.py           <-- Unpacks raw binary SD log files into NumPy arrays
│   └── plot_stress_correlation.py     <-- Multi-axis plot: Acoustic spikes vs Soil Moisture vs Weight
└── docs/
    ├── hsu_nielsen_calibration.md     <-- Step-by-step 0.3mm pencil-lead break calibration protocol
    └── plant_drought_protocol.md      <-- Isolation chamber setup and 3-5 day plant dehydration protocol
```

---

## Getting Started & Hardware Assembly

### 1. BNC Connector & Coaxial Shielding
- Mount the **Female BNC Jack** onto the PCB or enclosure panel.
- Connect the center pin to the 10 MΩ input resistor leading to the OPA2134 non-inverting pin.
- Connect the outer metal barrel directly to **Circuit Ground (GND)** to maintain continuous coaxial shielding against ambient electromagnetic interference.

### 2. Acoustic Isolation Chamber Setup
- Assemble a dual-layer isolation chamber using an HDX tote lined with acoustic foam and viscoelastic dampening pads.
- Mount the PolyK SDT1-028K sensor to the plant leaf lamina using acoustic coupling gel and medical tape.

---

## Firmware & Software Pipeline

### 1. Firmware Installation
Upload `firmware/teensy_logger/teensy_logger.ino` to the Teensy 4.1 board using the Arduino IDE with the Teensyduino add-on.

### 2. Data Processing Commands
Extract and process the binary log files recorded on the microSD card:

```bash
python software/binary_log_parser.py --input LOG0001.BIN --output data.csv
python software/dsp_pipeline.py --input data.csv --lowcut 20000 --highcut 150000
python software/plot_stress_correlation.py --acoustic data.csv --moisture soil.csv --weight weight.csv
```

---

## Calibration & Testing Protocol

The system calibration uses the standard **Hsu-Nielsen pencil-lead break test**:

1. Attach the sensor to a reference plant leaf inside the acoustic enclosure.
2. Break a 0.3 mm 2H pencil lead at a 30-degree angle approximately 1 cm from the sensor contact area.
3. Adjust the PCB gain potentiometer until the lead-break acoustic transient produces a clean **1.5 V to 2.5 V peak-to-peak** output signal on the Teensy 4.1 without clipping at 0.0 V or 3.3 V.

---

## License & Authors

- **Authors:** Raghav Sharma and Connor Hsieh
- **License:** Open Hardware licensed under CERN-OHL-P v2 / MIT License.
