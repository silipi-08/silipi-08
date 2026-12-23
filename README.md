<p align="center">
  <img src="assets/mascot.gif" width="440" alt="Voxel ginger cat and grey wolf sitting side by side in Turkish flag capes">
</p>

<h1 align="center">Kerem Yılmaz Gözütok</h1>

<p align="center">
  <b>Electrical and electronics engineering student</b> in Ankara. I design PCBs for electric vehicles.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Altium%20Designer-A5915F?style=flat-square" alt="Altium Designer">
  <img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32">
  <img src="https://img.shields.io/badge/STM32CubeIDE-1B5E8C?style=flat-square" alt="STM32CubeIDE">
  <img src="https://img.shields.io/badge/Arduino-00797D?style=flat-square&logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/C%20%2F%20C%2B%2B-00599C?style=flat-square" alt="C and C++">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/MATLAB%20%2F%20Simulink-B65A1E?style=flat-square" alt="MATLAB and Simulink">
  <img src="https://img.shields.io/badge/Machine%20learning-5B3F8C?style=flat-square" alt="Machine learning">
  <img src="https://img.shields.io/badge/LTspice-8A1C1C?style=flat-square" alt="LTspice">
  <img src="https://img.shields.io/badge/Keysight%20ADS-3A3A3A?style=flat-square" alt="Keysight ADS">
  <img src="https://img.shields.io/badge/CST%20Studio-2F5D9B?style=flat-square" alt="CST Studio">
  <img src="https://img.shields.io/badge/CAN%20bus-2D6A4F?style=flat-square" alt="CAN bus">
  <img src="https://img.shields.io/badge/Premiere%20Pro-4B2A7B?style=flat-square" alt="Premiere Pro">
  <img src="https://img.shields.io/badge/FL%20Studio-B3541E?style=flat-square" alt="FL Studio">
</p>

Final-year student at Ankara Yıldırım Beyazıt University, graduating in 2027. I led hardware design for a student team that reached the finals of the TEKNOFEST 2025 International Efficiency Challenge with its Hidromobil car.

[LinkedIn](https://www.linkedin.com/in/kerem-yilmaz-gozutok/)

## Hidromobil and Robotaksi

Boards I designed in Altium Designer for two TEKNOFEST vehicle projects. The schematics and layouts are not public.

**Hidromobil**, a hydrogen-powered car:

- **Battery management system**: monitors and protects the traction battery
- **Motor driver**: drives the brushless hub motors
- **On-board charger**: charges the traction battery from inside the vehicle
- **Vehicle control unit**: coordinates the other units

**Robotaksi**, an autonomous car:

- **Vehicle control unit**: reads the sensors and drives the actuators. The project ended before the board was finished.

## Finding an object with two ultrasonic sensors

My [graduation project](https://github.com/silipi-08/dual-ultrasonic-localization), done as a team of two. Two servo-mounted HC-SR04 sensors locate a cylinder on a table, and an overhead camera locates a flat disc put in its place. We compared five ways of doing it in MATLAB.

<img src="assets/localization-error.svg" width="720" alt="Mean position error in cm. Classical radar 4.86, image CNN 10.67, radar and camera fusion 10.78, radar neural network 11.84, uncalibrated classical camera 27.09">

With about 86 training samples, plain triangulation had the lowest position error. The learned models estimated the diameter better than triangulation, but no better than always guessing the most common size in the test set. The classical camera was not calibrated, which explains most of its error.

## Coursework

- **[Adaptive cruise control for an electric vehicle](https://github.com/silipi-08/adaptive-cruise-control)**: nonlinear vehicle model linearised around 100 km/h, with a PI speed loop inside a distance-keeping loop. In a 200 s Simulink scenario the car follows a lead vehicle that brakes from 90 to 60 km/h.
- **[PID tuning with particle swarm optimization](https://github.com/silipi-08/pso-pid-tuning)**: a swarm searches for PID gains in a Simulink model. The best result is only 0.4% better than no control, because the plant is too slow for the 5 rad/s reference.
- **[Digital halftoning](https://github.com/silipi-08/digital-halftoning)** (group project of three): circular dots and 8×8 Bayer dithering in MATLAB.
- **[Ultrasonic transducer driver board](https://github.com/silipi-08/ultrasonic-array-driver-board)**: nine-channel 40 kHz board in Altium Designer. The circuit was given with the assignment; I drew the schematic and layout. It has not been manufactured or tested.

## Software

- **[TemizSes](https://github.com/silipi-08/temizses)**: real-time microphone noise removal for Windows, written in Rust. It runs DeepFilterNet3 on the CPU as an Equalizer APO plugin, so it needs no GPU and no virtual audio cable.
- **[Hoot](https://github.com/silipi-08/hoot/tree/hoot)**: my Windows fork of [Coucou](https://github.com/Louis-CFM/coucou), a small desktop companion that shows what coding agents are doing.

## Power systems

In summer 2026 I interned at TEİAŞ, Türkiye's transmission operator, and at YEDAŞ, a regional distribution company. At YEDAŞ I analysed about 155,000 outage records from 2025, covering five provinces.

---

*Elektrik-elektronik mühendisliği son sınıf öğrencisiyim. Elektrikli araçlar için kart tasarlıyorum; PCB tasarımı, güç elektroniği ve gömülü sistemlerle ilgileniyorum.*
