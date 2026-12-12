# 📌 About Forbes Automotive

Forbes Automotive exists because the automotive enthusiast community has always been about **passion, learning, sharing, and creativity**. Whether you’re into Volkswagens, Fords, Vauxhalls, or anything in between, we’re here because we *love cars*. It might be to learn, to engage with others or to be that 0.01s faster than the last guy, but we all do it because we love it.

---

## Main Products

Shop: https://forbes-automotive.com - each board is sold ready-built, and the code and files are all here.

| Product | What it does | Install / update |
|---|---|---|
| [OpenHaldex-C6](https://github.com/Forbes-Automotive/OpenHaldex-C6) | Open-source Haldex AWD controller for VW, Audi, SEAT and Škoda Gen1 to Gen5 (and more), set up from your phone. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [can2gauge](https://github.com/Forbes-Automotive/can2gauge) | 52 mm round digital gauge with a 2.1" touch screen. Reads the car over Bluetooth OBD, CAN, K-line or 0-5 V inputs. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [Can2Cluster](https://github.com/Forbes-Automotive/can2cluster) | Turns CAN messages into the signals older clusters expect: RPM, speed, EML/EPC lights and coolant gauge. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [SpeedPulser](https://github.com/Forbes-Automotive/speedPulser) | Drives an OEM analogue speedometer from gearbox hall-sensor or Can2Cluster pulses. No speedo cable needed. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [SpeedPulser Pro](https://github.com/Forbes-Automotive/speedPulserPro) | The bigger SpeedPulser: speed from a hall sensor, Can2Cluster, the CAN bus or GPS. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [CAN2RPM](https://github.com/Forbes-Automotive/CAN2RPM) | Reads engine RPM from the CAN bus and outputs a coil-type signal for MK1/MK2 analogue rev counters. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [MFSW Controller](https://github.com/Forbes-Automotive/MQBSteeringWheelController) | Fit an MQB or PQ steering wheel to another car: reads the wheel's LIN bus and sends the buttons on in the form the car expects. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [AirLift V2 Controller](https://github.com/Forbes-Automotive/AirLift-V2-Controller) | Sits inline with AirLift V2 air management to add extras such as automatic air up/down from the key fob. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [adc2can](https://github.com/Forbes-Automotive/adc2can) | Puts up to eight 0-5 V sensors (oil/fuel pressure, boost, AFR, EGT, temperatures) on CAN, for can2gauge and more. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [usb2ip](https://github.com/Forbes-Automotive/usb2ip) | Wireless USB/IP bridge and live-gauge dashboard for an aftermarket ECU (Ignitron), on an ESP32-S3. | [Firmware updater](https://forbes-automotive.com/pages/module-software-updater) |
| [FISCuntrolCAN](https://github.com/Forbes-Automotive/FISCuntrolCAN) | Turns the VW/Audi FIS display into a live data screen, from the chassis CAN bus and K-line. | See the repo |
| [ME7 oil pressure](https://github.com/Forbes-Automotive/me7_oilpressure) | ME7 ECU patcher: an oil pressure sensor on the rear-O2 input, sent out on CAN. | See the repo |

## Tools

Free Windows tools for working on the cars and modules above.

| Tool | What it does | Download |
|---|---|---|
| [HaldexTool](https://github.com/Forbes-Automotive/HaldexTool) | Windows app for reading back and probing Haldex and other AWD controllers (VAG Gen1 to Gen5, Volvo, Saab 9-3 XWD, Ford Kuga, Land Rover FL2/Evoque, Magna) through an OpenHaldex-C6 over USB or Wi-Fi. | See the repo |
| [VDS-USB](https://github.com/Forbes-Automotive/VDS-USB) | KW1281 diagnostics for older VW/Audi modules from a cheap USB K-line cable: faults, live data, coding, adaptation and memory dumps. Also Mk4 cluster patches (needle sweep, CAN clock) and comfort/door module settings. | [Latest release](https://github.com/Forbes-Automotive/VDS-USB/releases/latest) |

---

## 🚗 How It Started

From the moment I passed my test, I’ve been modifying Volkswagens — from audio upgrades to electric windows, then endlessly chasing the next project. But quality aftermarket parts often came with a high price tag. Instead of waiting or overpaying, I started building my own.

That DIY mindset grew into creating solutions and parts that are **affordable, functional, and genuinely enjoyable**, the same parts I would want to put on my own cars.

---

## 🤝 Community & Open Source

Forbes Automotive isn’t just an online store. — it’s a community.

Back in the forum days, enthusiasts shared knowledge freely, helped each other out, and pushed projects forward together. That spirit still matters to us.

- We actively support community discussion and collaboration  
- We run a Discord server for support, development, and general chat  
  👉 https://forbes-automotive.com/discord  
- Our projects are **open source**, including firmware, PCBs, enclosures, and tooling

Everything is available to inspect, learn from, and improve. Buy one direct from us or get the code and files yourselves, as long as you have fun and get stuck in along the way!

---

## 💻 GitHub — Where the Work Lives

All of our development happens openly on GitHub:

👉 https://github.com/Forbes-Automotive

The product repos have moved here from github.com/adamforbes92 - old links redirect automatically.

You’ll find:
- Firmware and binaries
- Arduino / PlatformIO projects
- Documentation and install notes
- Ongoing improvements and bug fixes

Repositories are kept up to date so you don’t have to chase missing dependencies.

---

## ⚠️ A Real-World Note

Most of this work is developed and maintained by a **small team**, so bugs can and do happen.  
Issues, pull requests, and constructive feedback are always welcome — just bear in mind that fixes may not be instant.

Every vehicle setup is different, and understanding your own build will always help get the best results.

---

## ❤️ Join the Journey

We’re here to build useful tools, share knowledge, and keep the car enthusiast scene moving forward, together, as cheesy as that sounds!
This is essentially just a rewrite of what's already on our site for you to read: https://forbes-automotive.com/pages/about-us

