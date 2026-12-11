# pulseradar

A handheld radar, like the heartbeat sensor in Call of Duty, that shows nearby people as dots on a round screen, indoors and outdoors.

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

## Status

Early stage. There is no code, hardware or data yet, so there are no results.

- **Done:** the plan, the choice of parts, and what the device can and can't be expected to do (below).
- **Not done yet:** the prototype, the accuracy tests, the motion compensation and the vital signs. The [roadmap](#roadmap) shows the order.

## The question

The heartbeat sensor in the game shows where people are, not their heart rate. A cheap 24 GHz radar can do the same in real life. The HLK-LD2450 reports the position and speed of up to three moving people, out to about 6 m ([ESPHome documentation](https://esphome.io/components/sensor/ld2450/)).

The hard part is holding it in your hand. The radar's own tracking assumes it stands still. When your hand moves, the whole room seems to move. Radar researchers know this problem: Mostafanezhad et al. (2008) showed that heartbeat can still be extracted from a moving handheld radar if the antenna's own motion is known and compensated. Here the board's built-in motion sensor (IMU) provides that motion.

Contactless breathing and heart rate are a well-studied radar application (Li et al., 2013; Gu, 2016), but they need the device and the person to be still and close. They come later, with a radar board that gives raw data.

This project asks:

1. How accurate are the radar's positions in a handheld device, indoors and outdoors?
2. Through which materials does it see (doors, wooden fences, glass, fabric), and how far?
3. How much do the motion sensor and a Kalman filter recover when the device moves while scanning?
4. Later, with the TI board: how close do breathing and heart rate get to a chest strap, and at which distances?

### What it can and can't see

- **Through:** thin, non-metal materials such as doors, wooden fences, plastic, glass and clothing.
- **Not through:** brick, concrete or metal. No handheld hobby radar sees through those.
- **Only moving people:** the LD2450 tracks moving targets, so someone standing perfectly still may drop out.

## How it works

All parts below are planned (dashed); none is built yet.

```mermaid
flowchart LR
  subgraph Hardware
    radar["HLK-LD2450 radar"]
    board["ESP32-S3 round screen<br/>(IMU, charger)"]
    battery["LiPo battery"]
  end
  subgraph Processing
    parser["Radar target parser"]
    motion["IMU motion compensation"]
    kalman["Kalman filter per person"]
  end
  subgraph Output
    display["Dots on the round screen"]
    tests["Accuracy and materials tests"]
  end
  subgraph Later
    ti_board["TI IWR6843AOPEVM<br/>point cloud"]
    vitals["Breathing and heart rate"]
  end
  battery --> board
  radar -->|serial| parser
  parser -->|targets| motion
  board -->|gyro, accelerometer| motion
  motion -->|compensated positions| kalman
  kalman -->|tracks| display
  kalman -->|logs| tests
  ti_board -.->|point cloud| kalman
  ti_board -.->|chest motion| vitals
  class radar,board,battery,parser,motion,kalman,display,tests,ti_board,vitals planned
  classDef planned fill:#f1f3f5,stroke:#868e96,color:#343a40,stroke-dasharray:4 4
```

1. **Radar.** The LD2450 sends each person's x/y position and speed to the board over a serial link.
2. **Motion compensation.** The gyroscope's change in heading since the last radar frame rotates each point back, so the map stays fixed to the surroundings rather than to your hand. A "hold still to scan" mode is the fallback, as in the game.
3. **Tracking.** A Kalman filter per person smooths the positions and bridges short gaps.
4. **Display.** A radar-style map on the round screen: you in the centre, distance as rings, direction as angle.
5. **Later.** Texas Instruments' IWR6843AOPEVM radar board gives the full point cloud over USB, for tracking and ML of its own and for breathing and heart rate. A chest strap or smartwatch serves as the reference.

## Hardware

Planned parts:

- Waveshare ESP32-S3-Touch-LCD-1.28: a round 240×240 touch screen, a 6-axis motion sensor (QMI8658) and a LiPo charger on one board
- HLK-LD2450 24 GHz radar module
- LiPo battery (3.7 V), a 5 V boost converter for the radar, and an on/off switch
- 3D-printed case
- Later: TI IWR6843AOPEVM radar board, and a chest strap or smartwatch as the heart-rate reference

## Privacy

It only ever gets tested on people who have agreed to it, and it is never pointed at neighbours.

## Roadmap

- [ ] **M1 Prototype:** board, radar and battery in a printed case, people shown as dots
- [ ] **M2 Accuracy and materials:** position error against taped marks, indoors and outdoors, and which materials it sees through
- [ ] **M3 Motion compensation:** motion sensor and Kalman filter while the device moves, compared with hold-still mode
- [ ] **M4 TI board and vital signs:** point cloud, own tracking, and breathing and heart rate against a chest strap
- [ ] **M5 Write-up:** method, results and a demo video in this README

## Repository layout

```
pulseradar/
├── README.md        this file
├── LICENSE          MIT licence
├── .gitignore       keeps the virtual environment, caches and local data out of Git
└── .gitattributes   line-ending settings
```

The ESP32 firmware will go in a `firmware/` folder, and the Python analysis code at the top level.

## Getting started

There is no code yet, so there is nothing to install or run. Steps for flashing the firmware and running the analysis will be added here with the first code.

## Data

There is no data yet. All data will be recorded for this project: radar logs and test measurements. No third-party datasets are used.

Logs stay out of Git in a local `.data/` folder, which `.gitignore` excludes.

## References

- Gu, C. (2016). Short-range noncontact sensors for healthcare and other emerging applications: A review. *Sensors*, 16(8), 1169. https://doi.org/10.3390/s16081169
- Li, C., Lubecke, V. M., Boric-Lubecke, O., & Lin, J. (2013). A review on recent advances in Doppler radar sensors for noncontact healthcare monitoring. *IEEE Transactions on Microwave Theory and Techniques*, 61(5), 2046–2060. https://doi.org/10.1109/TMTT.2013.2256924
- Mostafanezhad, I., Boric-Lubecke, O., Lubecke, V., & Host-Madsen, A. (2008). Cancellation of unwanted motion in a handheld Doppler radar used for non-contact life sign monitoring. *IEEE MTT-S International Microwave Symposium Digest*. https://www.aminer.cn/pub/56d856f1dabfae2eee2fe74d

## Licence

MIT. See [LICENSE](LICENSE).

Author: [AA-ron2](https://github.com/AA-ron2)
