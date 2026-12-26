<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/navsafe-logo-dark.svg">
    <img src="docs/navsafe-logo-light.svg" alt="NAVSAFE" width="420">
  </picture>
</p>

<p align="center"><b>Automatic braking for the vehicle you already own.</b><br>
Entry for the Road Safety Hackathon 2027, CoERS, IIT Madras</p>

![Simulated street scene: a car approaching a child who has stepped onto the road](docs/hero.jpg)

<sub>Frame from our simulated concept film. It is not a road test.</sub>

| | |
|---|---|
| **Theme** | 2. Protecting Two-Wheeler Riders and Pedestrians |
| **Stage** | Working prototype on a scaled four-wheel chassis, TRL 4 by our own assessment |
| **Not done yet** | Fitting to a real vehicle, road approval, customers |
| **Patent** | Indian application 202641053255, published 19 June 2026, not yet granted. Applicant: PSG Institute of Technology and Applied Research |
| **Team** | PSG Institute of Technology and Applied Research, Coimbatore |

## Contents

1. [Theme and problem](#theme-and-problem)
2. [Solution overview](#solution-overview)
3. [How it works](#how-it-works)
4. [Setup and run](#setup-and-run)
5. [Data or components](#data-or-components)
6. [Results](#results)
7. [Demo and pitch links](#demo-and-pitch-links)
8. [Team](#team)

## Theme and problem

Road crashes killed **1,84,769 people** in India in 2025. That is 506 people a day. About **68% of them were on a two-wheeler or on foot** [1].

A typical driver needs about 1.5 seconds to react. At 40 km/h the vehicle covers almost 17 metres in that time, before the brakes do anything. Automatic emergency braking (AEB) closes that gap, but in India it comes from the factory, on new vehicles. Only 8.3% of new cars sold in the first half of 2025 had any driver-assist feature [2]. The draft rules for cars also cover new vehicles only, so the ones already on the road stay without it.

**Who we protect:** pedestrians and two-wheeler riders in the path of a car or van.
**Where:** town and city roads at 20 to 50 km/h, especially junctions, bus stops, and school and campus approaches.

## Solution overview

NavSafe AEB is a retrofit kit. It watches the road ahead, warns the driver, and brakes if the driver does not respond.

- **It brakes, and it is a retrofit.** Factory systems brake but come only with a new vehicle. Alarm-only kits fit any vehicle but leave the braking to the driver.
- **One core, different brake modules.** Sensing and decisions stay the same in every vehicle. Only the brake module changes. Cars and vans come first, then trucks and buses. Two-wheelers get a warning only at first, because sudden braking can throw the rider.
- **LiDAR and camera together.** LiDAR measures distance by day or night. The camera says what the object is.
- **Works offline.** No part of the braking decision needs a network.

![See-through car showing where the LiDAR, camera, computer and brake parts would sit](docs/kit.jpg)

<sub>Production design for a car. This version has not been built.</sub>

### What the time saved is worth

A person steps out 18 metres ahead of a car doing 40 km/h on a dry road:

| | Driver alone | With NavSafe |
|---|---|---|
| Time before braking starts | 1.5 s | 0.3 s (design target) |
| Distance before braking starts | 16.7 m | 3.3 m |
| Braking distance at 7 m/s² | 8.8 m | 8.8 m |
| **Total distance to stop** | **25.5 m** | **12.1 m** |
| Result at 18 m | Hits at about 37 km/h | Stops about 6 m short |

This is a calculation, not a test result. You can check it with `v²/(2a)` and `v × t`, where `v` is 11.1 m/s and `a` is 7 m/s².

## How it works

```mermaid
flowchart LR
    L[LiDAR<br/>distance] --> P
    C[Camera<br/>what it is] --> P
    W[Wheel speed and IMU<br/>own motion] --> P
    P[Raspberry Pi 5 and AI HAT+<br/>match, track, time to collision] -->|warn| B[Light and buzzer]
    P -->|brake| M[Raspberry Pi Pico<br/>independent brake controller]
    M --> D[Motor drivers<br/>brake all four wheels]
    P -. heartbeat .-> M
    H[Driver] ==>|override at any time| M
```

1. **Sense.** The LiDAR measures the distance to everything around the vehicle, about 10 times a second.
2. **Recognise.** The AI accelerator labels each object in the camera image as a person, a vehicle or another obstacle.
3. **Match.** The main computer joins each object to its distance and closing speed.
4. **Decide.** It compares the time to collision with the distance needed to stop, then chooses cruise, warn or brake. The safety margin is wider when the object is a person.
5. **Act.** The Pico brakes all four wheels. It is a separate controller, and it is designed to brake by itself if the main computer is silent for 100 ms.

> **Which version is this?** The first prototype, shown in February 2026, used an ultrasonic sensor and completed the detect, warn and brake sequence. The design described here replaces that sensor with LiDAR and a camera.

## Setup and run

> **To be added by the team:** the source code, firmware and wiring diagram are not in this repository yet. The steps below are the order of work. The exact commands will be written here together with the code.

1. **Wire the parts** listed under [Data or components](#data-or-components). Fit the kill switch and fuse first.
2. **Flash the Raspberry Pi Pico** with the motor and brake firmware.
3. **Install the software** on the Raspberry Pi 5.
4. **Bench check with the wheels off the ground.** Confirm that the kill switch cuts power, the buzzer sounds, and the wheels stop when the Raspberry Pi 5 is unplugged.
5. **Floor run.** Place a box ahead on a clear, dry floor. The buzzer should sound first, and then the vehicle should stop before the box.

**Safety:** run it only on closed premises. Do not fit this prototype to a road vehicle. Never test with a person as the target.

## Data or components

Prices are from Indian stores on 7 October 2026. They include GST and leave out shipping.

| Part | Job | Cost (₹) |
|---|---|---:|
| Raspberry Pi 5, 4 GB, with active cooler | Main computer | 13,927 |
| Raspberry Pi AI HAT+, 26 TOPS | Object recognition | 9,950 |
| SLAMTEC RPLIDAR C1, 360°, 12 m | Distance and closing speed | 6,749 |
| Two 5 MP fisheye cameras, 200°, with cables | Vision | 5,982 |
| Raspberry Pi Pico H | Motor control and fail-safe brake | 469 |
| Three TB6612FNG motor drivers (one spare) | Drive and brake the wheels | 462 |
| Wheel speed sensors and MPU-6050 | Own speed and deceleration | 314 |
| Four-wheel chassis with motors | Test vehicle | 569 |
| Batteries, charger, power supply, storage, wiring and mounts | Power and assembly | 13,057 |
| **Total** | | **51,479** |

This is the cost of one scaled prototype. The planned price of a kit for a real vehicle is ₹55,000 to ₹65,000 installed.

**Models and datasets:** to be added by the team, with the name, source and licence of each one.

## Results

**Shown so far:** the February 2026 prototype detected an obstacle, warned and braked in controlled conditions.

| The chassis | The sensor and warning display |
|---|---|
| ![February 2026 prototype chassis with controller and wiring](docs/prototype-feb-2026.jpg) | ![Ultrasonic sensor held above the lit warning display](docs/warning-feb-2026.jpg) |

**Measured runs:** to be added. Each test is ten runs, and failed runs stay in the table.

| Test | Speed (m/s) | Stopped in time (of 10) | Average gap left (cm) | Notes |
|---|---|---|---|---|
| Static box ahead | | | | |
| Moving target crossing | | | | |
| Slower target ahead | | | | |
| Thin pole | | | | |
| Dark-coloured object | | | | |
| Static box, dark room | | | | |
| Main computer unplugged while driving | | | | |
| Clear path, counting false brakes | | | | |

**Targets for the first real vehicle**

| What we measure | How | Target |
|---|---|---|
| Collisions avoided at 10 to 20 km/h | 10 runs per speed at a soft target, closed course | At least 9 of 10 |
| Impact speed at 30 km/h | Speed logger, with and without the kit | Avoided, or cut by at least half |
| Reaction time | Sensor frame to brake command | Within 150 ms |
| False braking | Normal driving on closed premises | None in 100 km |
| Night performance | The same runs after dark | Reported separately, with failures |

**Evidence that the method works**, from other people's systems and not ours: cars with pedestrian AEB had 27% fewer pedestrian crashes in a US study, and the same study found no benefit on unlit roads at night [3]. That gap is why we use LiDAR, which supplies its own light. AEB also cut rear-end crashes by 52% in 2021 to 2023 US models [4].

**Known limits:** tested on a scaled vehicle only. Not tested in rain, in fog, on public roads or on a full-size vehicle.

## Demo and pitch links

- Demo video of the working prototype, up to 2 minutes: to be added
- Pitch deck: to be added

## Team

| Member | Department | Role |
|---|---|---|
| Bhavesh B N | Computer Science and Engineering | Lead. AI, software and system design |
| Adarsh Vinayak U S | Mechanical Engineering | Brake actuation, vehicle integration and testing |

**Faculty mentors, PSG Institute of Technology and Applied Research**

- Dr. Karthigha M, Assistant Professor (Selection Grade), Computer Science and Engineering
- Dr. J. Nagarjun, Associate Professor, Mechanical Engineering

The project grew from an idea first presented by senior students at the PSG iTech Ideathon.

## Roadmap

| When | What must be true before we go on |
|---|---|
| Quarter 1 | Warning, braking and driver override pass on the bench. Design frozen |
| Quarter 2 | Fitted to one real vehicle. Repeated stops at a soft target |
| Quarter 3 | At least 9 of 10 crashes avoided at 10 to 20 km/h, by day and night |
| Quarter 4 | Two supervised pilots on private premises, with a published report |

An add-on that acts on a vehicle's brakes needs an approval route agreed with ARAI or ICAT before any use on public roads.

## Sources

1. Road Accidents in India 2025, MoRTH, reported by [Autocar Professional](https://www.autocarpro.in/news/road-accidents-in-india-rise-33-percent-to-504-lakh-in-2025-fatalities-increase-43-percent-to-185-lakh-136594).
2. [JATO Dynamics, first half of 2025](https://www.jato.com/resources/news-and-insights/adas-adoption-in-india-reaches-8.3-in-h1-2025).
3. [Pedestrian crash avoidance study, IIHS, 2022](https://www.iihs.org/news/detail/pedestrian-crash-avoidance-systems-cut-crashes--but-not-in-the-dark).
4. [PARTS and MITRE, 2025](https://mitre.org/news-insights/news-release/parts-announces-new-data), a study of 98 million US vehicles.

## Credits and rights

The two pictures are from our own simulated film. The film uses vehicle models by [BHP3D](https://sketchfab.com/BHP3D) (CC BY 4.0, modified), street vehicles by Open Source Robotics Foundation (CC BY 3.0, recoloured), people from Microsoft Rocketbox (MIT) and surfaces from Poly Haven (CC0).

No open-source licence has been chosen for this repository yet. The method is the subject of the patent application named above.
#   N a v S a f e  
 