# High-Speed LiDAR Object Tracking

A LiDAR-based race timing system for falcon racing. It tracks falcons over a 400-meter course in an outdoor desert environment. The system has to detect targets of about **10 cm × 10 cm** (a falcon in flight) and time each run accurately from start to finish.

![PCB layout](PCB_1.png)

*Top-side PCB layout of the controller board. It has a Raspberry Pi header and connectors for the LiDAR, the X/Y motors (MOTX, MOTY) and the Hall sensor.*

---

## Project Brief

These are the instructions used for the project:

> We are refining our Falcon race timing system for accuracy in the desert, specifically for tracking falcons over a 400-meter course. This system must detect objects (falcons) around 10 cm × 10 cm in the outdoor desert environment.

### Key Specifications

#### LiDAR Sensors

| Parameter  | Value        |
|------------|--------------|
| Range      | Up to 20 m   |
| Aperture   | 180°         |
| Frequency  | 100 Hz       |
| Resolution | 0.32°        |
| Power      | 3 W          |

#### Connectivity

- A visual display timer.
- Device connectivity for real-time tracking.
- A battery life of at least **4 hours**.

#### Signal Synchronization

- A **transmitter at the endpoint** and a **receiver at the start**, so that start and finish events share one time reference.

#### Operational Environment

- The design must withstand outdoor desert conditions (dust, sun and sand).
- Races are **not** run in wind or high temperatures, so the hardware does not need to operate under those conditions.

---

## Repository Contents

```
.
├── 3D Design/
│   ├── Case Design.STL                        # Standard enclosure
│   ├── Case Design for Adverse Weather.STL    # Sealed enclosure variant for harsher conditions
│   └── Lidar_Mounted.step                     # Full assembly with the LiDAR mounted
├── Gerber_files/                              # PCB fabrication files (EasyEDA export)
│   ├── Gerber_TopLayer.GTL / Gerber_BottomLayer.GBL
│   ├── Gerber_Top/BottomSilkscreenLayer.GTO/.GBO
│   ├── Gerber_Top/BottomSolderMaskLayer.GTS/.GBS
│   ├── Gerber_TopPasteMaskLayer.GTP
│   ├── Gerber_BoardOutlineLayer.GKO
│   ├── Gerber_DocumentLayer.GDL
│   └── Drill_*.DRL                            # Plated, non-plated and via drill files
└── PCB_1.png                                  # PCB layout render
```

## Hardware

### PCB

The `Gerber_files/` folder holds a complete fabrication set exported from EasyEDA. The units are millimetres. To order boards, zip the folder and upload it to any PCB manufacturer, such as JLCPCB or PCBWay.

The board includes:
- A Raspberry Pi GPIO header for the main controller.
- A **LIDAR** connector for the sensor.
- **MOTX / MOTY** motor connectors and a **HALL** sensor input for positioning.
- Voltage regulation (12 V input) and power, USB and HDMI access on the board edge.

### Enclosure and Mount

The `3D Design/` folder contains the mechanical parts:
- **Case Design.STL**: the standard enclosure, ready to 3D print.
- **Case Design for Adverse Weather.STL**: an enclosure variant with extra protection against dust and sand.
- **Lidar_Mounted.step**: a STEP assembly of the LiDAR in its mount. You can open it in FreeCAD, Fusion 360, SolidWorks or a similar CAD tool.

## How Timing Works

1. A LiDAR unit at the **start line** detects the falcon crossing its 180° scan plane and records the start time.
2. A LiDAR unit at the **finish line**, 400 m away, detects the falcon crossing and sends the event to the start-line receiver.
3. The transmitter–receiver link keeps both ends on a shared time reference, so the elapsed time is accurate.
4. The result appears on the visual display timer and is available to connected devices in real time.

At 100 Hz with 0.32° angular resolution, the sensor samples every 10 ms. At 20 m range, adjacent beams are about 11 cm apart (20 m × 0.32° ≈ 0.11 m). This spacing matches the size of a 10 cm target.
