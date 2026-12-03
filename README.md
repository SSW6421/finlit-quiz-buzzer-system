# Quiz Buzzer System — FinLit Expo 2026

A plug-and-play, **three-team hardware quiz buzzer system** engineered for reliable first-press lockout detection and fast stage setup at **FinLit Expo 2026** (organised by the Central Bank of Sri Lanka at the Arts Theatre, University of Peradeniya).

<p align="center">
  <img src="media/1.jpg" alt="Complete three-team quiz buzzer kit with controller, three team pads, and RJ45 cables" width="820" />
</p>

- **Category:** Electronics & Hardware Systems (`Digital Logic · Product Design`)
- **Project Type:** Event-Based Team Hardware Project
- **Deployment:** Live Quiz Competition — FinLit Expo 2026, Arts Theatre, University of Peradeniya
- **Team:** Sithum Vitharana (Sithum Sathsara), Olitha Induwara
- **Portfolio Showcase:** https://ssw6421.github.io/sithum-vitharana-portfolio/

---

## Overview

Live stage competitions demand zero-configuration reliability: no wireless interference, no software pairing delays, and unambiguous winner indication when multiple teams press nearly simultaneously.

This system pairs a compact central quizmaster controller with three independent team pads wired over standard Ethernet patch cables, needing only cable plug-in and power before a round begins.

---

## System Architecture & Logic Flow

### 1. First-Press Hardware Lockout Logic
The controller relies on **hardware-level latching** rather than polling delays or wireless packets:
1. **Ready:** All three team inputs are armed.
2. **First Press:** The earliest valid button press is latched immediately in hardware.
3. **Lock & Indicate:** Audible buzzer sounder and visual team indication activate for the winning team while locking out the remaining inputs.
4. **Reset:** The quizmaster clears the round via the dedicated central reset button (`media/2.jpg`).

### 2. Wired Connectivity Over RJ45
Standard **Ethernet patch cables** link each team station to clearly labelled **RJ45 ports** on the central unit (`media/3.jpg`, `media/4.jpg`). Cables carry raw switch and LED indication signals directly—eliminating network configuration, latency jitter, or battery/Bluetooth failures while letting teams sit comfortably apart with locking, easily replaceable cables.

### 3. Laser-Cut Enclosures
Custom laser-cut acrylic/enclosure housings keep the central controller and three pushbutton pods durable, lightweight, and easy to transport onto a stage.

---

## Key Features

| Feature | Implementation |
|---|---|
| **Team Capacity** | Three independent team buzzer pads (`3` inputs) |
| **Arbitration** | Deterministic hardware-based first-press detection and lockout |
| **Feedback** | Integrated audible sounder + visual team indication |
| **Round Control** | Dedicated physical quizmaster reset button on controller |
| **Interconnect** | Plug-and-play **RJ45** ports carrying direct signals over standard patch cables |
| **Enclosure** | Custom laser-cut central unit & rugged team housings |

---

## Hardware & Live Event Gallery

| Complete Competition Kit (`1.jpg`) | Quizmaster Controller & Reset (`2.jpg`) |
|---|---|
| ![Complete kit](media/1.jpg) | ![Central controller and reset](media/2.jpg) |

| Three Team Pads & Cable Runs (`3.jpg`) | Labelled RJ45 Ports & Controller UI (`4.jpg`) |
|---|---|
| ![Team pads and cables](media/3.jpg) | ![RJ45 controller ports](media/4.jpg) |

| Live Quiz Competition at Arts Theatre (`5.jpg`) |
|---|
| ![Live event deployment](media/5.jpg) |

---

## Technologies

`Digital Electronics` · `Hardware Latching & Lockout Logic` · `RJ45 Interconnect` · `Laser Cutting` · `Hardware Prototyping` · `Product Design`
