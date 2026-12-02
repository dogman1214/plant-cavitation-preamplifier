# Low-Noise Ultrasonic Preamplifier (20–150 kHz)

An open-hardware active signal conditioning module designed for amplifying and filtering high-impedance ultrasonic acoustic emission (UAE) signals (20 kHz to 150 kHz) from piezoelectric transducers.

---

## Technical Overview

High-frequency acoustic emission sensors (such as PVDF film transducers) produce microvolt-level AC signals with very high output impedance. Standard microcontroller analog-to-digital converters (ADCs) cannot directly sample these signals due to noise floor limitations, impedance mismatching, and DC voltage constraints.

This preamplifier circuit provides:
1. High Input Impedance Buffer (10 MΩ) using an OPA2134 JFET operational amplifier to prevent sensor signal loading.
2. Active 2nd-Order Bandpass Filter passing 20 kHz to 150 kHz while attenuating low-frequency ambient mechanical noise and high-frequency RF interference.
3. Adjustable Gain Stage providing 10x (20 dB) to 100x (40 dB) amplification tuned via an on-board potentiometer.
4. Precision +1.65 V DC Bias to center the AC acoustic waveform for single-supply 0V to 3.3V ADC sampling.
5. Overvoltage Protection via BAT54S dual Schottky clamping diodes to safeguard downstream ADC inputs.

---

## Electrical Specifications

| Parameter | Specification | Notes |
| :--- | :--- | :--- |
| Core Op-Amp | OPA2134 Dual JFET | Low noise (8 nV/√Hz @ 1 kHz), high input impedance |
| Bandpass Range | 20 kHz – 150 kHz | Active 2nd-order Sallen-Key topology |
| Input Impedance | 10 MΩ | Matched for PVDF / Piezo transducers |
| Input Connector | Female BNC Jack | Coaxial shield connected directly to Circuit GND |
| Gain Range | 10x (20 dB) to 100x (40 dB) | On-board potentiometer adjustable |
| Supply Voltage | 3.3 V DC | Single-supply operation |
| DC Output Offset | +1.65 V | Centered for 0V–3.3V ADC sampling range |
| Output Protection | Dual Schottky (BAT54S) | Hard voltage clamping at 0.0V and 3.3V |
| Estimated Build Cost | $15 – $35 USD | PCB fabrication and components |

---

## Cost Comparison

| Implementation | Estimated Cost | Notes |
| :--- | :--- | :--- |
| Commercial Ultrasonic Preamplifier | $3,000+ USD | Standard lab acoustic emission systems |
| Custom PCB Module (This Design) | $15 – $35 USD | ~99% cost reduction |

---

## Hardware Interface & Pinout

### Input Interface (J1)
- BNC Female Jack: Signal pin connects to non-inverting input through 10 MΩ resistor. Coaxial shield connects directly to Circuit Ground (GND).

### Output Header (J2)
- VCC: 3.3 V Power Input
- GND: Circuit Ground
- OUT: Conditioned Analog Signal Output (0 V to 3.3 V range, centered at +1.65 V)

---

## Calibration Protocol (Hsu-Nielsen Lead Break Test)

1. Connect a 3.3 V power supply and ground to the header pins.
2. Attach a high-impedance piezoelectric sensor to the BNC input.
3. Perform a 0.3 mm 2H pencil-lead break test near the sensor contact area.
4. Adjust the gain potentiometer until peak acoustic signals produce 1.5 V to 2.5 V peak-to-peak output pulses on an oscilloscope or ADC monitor without clipping at 0 V or 3.3 V.

---

## Repository Structure

```text
preamp-hardware/
├── README.md                          <-- Hardware technical documentation
├── LICENSE                            <-- CERN-OHL-P v2 / MIT Open Hardware License
└── hardware/
    ├── preamp_schematic.kicad_sch     <-- KiCad schematic file
    └── bom.csv                        <-- Bill of Materials
```

---

## License

Released under the CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P v2) / MIT License.
