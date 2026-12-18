# Foundation Monitoring System — Senior Design (Ground Control, E2.02)

Senior design project at Texas State University (Ingram School of Engineering, January–December 2026), sponsored by **Stable Options LLC**. We built a wireless system that detects small movements in a home's slab foundation, with a design target of **1 mm accuracy**, and warns the homeowner before permanent damage occurs. Moderate foundation repairs average about $5,000, and major repairs can exceed $100,000.

**Faculty Choice Award, Electrical Engineering (Senior Design Day, Fall 2026).** Ingram School of Engineering faculty vote for the projects they consider the best in each category.

<img src="docs/faculty-choice-award.jpg" alt="Team E2.02 Ground Control holding their Faculty Choice awards with Dr. Barrett Bryant (Dean, College of Science and Engineering)" width="640">

*Left to right: Marcos Navarro, Anthony Cook, Dr. Barrett Bryant (Dean, College of Science and Engineering), Sofia Burgos, Townes Brown-Tomas. Photo: Ingram School of Engineering, Texas State University.*

> [!IMPORTANT]
> **This project is covered by an NDA and intellectual-property agreement with the sponsor.** How the system works (its sensing method, sensor selection, firmware, processing algorithms, schematics, PCB designs, CAD files and test data) belongs to the sponsor and cannot be published. That is why this repository has no code or design files.
>
> This README describes only what was presented publicly at the design reviews and on Senior Design Day, and my role on the team. Results are given at the level the team was permitted to disclose. Where the final design review listed a figure as "unable to disclose," it is left out here too.

## The system

- **Sensor nodes:** wireless nodes on a custom PCB with a microcontroller. They poll several sensing channels and tag every reading with validity flags instead of dropping bad samples.
- **Hub:** a Raspberry Pi hub receives packaged telemetry over MQTT, checks it with checksums, and logs it.
- **Processing:** sensor-specific filtering, data-quality screening and displacement estimation relative to a baseline. A machine-learning classifier detects movement.
- **User interface:** a Home Assistant dashboard with color-coded nodes, displacement gauges and threshold alerts.

## Team

| Member | Role |
|---|---|
| Marcos Navarro | Project manager (Design II); hardware and data acquisition |
| **Townes Brown-Tomas** | **Test environment and data processing** |
| Sofia Burgos | Hardware |
| Anthony Cook | UI and data processing; project manager (Design I) |

Faculty advisor: Mark Welker. The project continued the work of a previous team (E2.03, As Above, So Below).

## My work

### Test environment: a ground-truth movement platform

Testing a system meant to catch tiny foundation movements needs a known movement to compare against. I designed and built that reference:

- **Platform:** a vertical lead screw driven by a stepper motor on a regulated 12 V supply, moving a sensor platform by controlled amounts.
- **Control and logging:**
  - I wrote the stepper controller firmware (ESP32-C6). PC test scripts send it commands over USB serial.
  - The controller publishes real-time position reports over MQTT to the Raspberry Pi hub, so reference position and sensor data land in the same log.
  - An auto-cycle mode repeats a configurable profile for unattended long-duration tests.
- **Test profiles:** a stationary baseline, stepped moves in both directions with holds between them, a slow continuous sweep, and a return to home.
- **Verification:**
  - Each requirement was checked against the controller log: baseline hold, stepped motion, continuous sweep and return to home.
  - Carriage stopping positions were compared visually against reference marks.
- **Motor noise:** I traced noise in the sensor readings to the stepper motor's operation and reduced it by 59% and 78%, so the platform's own electrical noise doesn't contaminate the measurements it is meant to validate.
- **Rig redesign:** the first platform was too large and heavy for the full sensor suite. I redesigned the modules into one unified platform with the units spaced further apart, closer to a real installation, without rebuilding the whole rig.
- **Prototype hardware:** designed in Fusion 360 and 3D-printed the prototype units used to validate the concept.

### Data processing: filtering and evaluation

- **Python pipeline:** I built it end to end. It:
  - cleans the CSV measurements from the sensor nodes
  - screens spikes and invalid readings before smoothing
  - applies filters tuned to each sensor's behavior
  - pairs filtered readings to estimate displacement relative to a baseline
- **Evaluation:** filters were scored separately on stationary holds (variation) and on platform movement (response), so a filter that smooths away real movement shows up as a failure.
- **Results** (presented as relative values at the final design review):

| Metric | Result |
|---|---:|
| Median step amplitude retained after filtering | 99.91% |
| Held-out position RMSE | 1.62% |

- **Analysis tool:** I built a Streamlit workbench to analyze the multi-day test logs. A generalized version is public as [sensor-analysis-dashboard](https://github.com/townesbrownt/sensor-analysis-dashboard): drift, raw vs filtered, reference tracking with calibration/evaluation splits, and publication figure export.

## Team results (final design review)

- **Reliability:**
  - A 117-hour continuous run logged about 92.9 million sensor reads.
  - 99.98% of telemetry packets were accepted, with a 100% checksum pass rate and no broker dropouts.
  - Credit: Marcos Navarro, data acquisition.
- **Requirements:**
  - Met: the 1 mm precision target (with qualifications noted at the review), the UI alert system and the test environment.
  - Not met: the machine-learning sensor-fusion requirement.

## About the missing files

The code and design files referred to above (test-platform firmware and scripts, filtering pipeline, hardware designs and data) exist but stay private under the sponsor's NDA/IP agreement. I'm happy to talk through my work at the level shown here, and in more depth where the agreement allows.

## Skills

Test fixture design (lead screw and stepper), ESP32 firmware and MQTT telemetry, noise troubleshooting, Python data processing and filtering (pandas, NumPy), experiment design with held-out evaluation, Streamlit, Fusion 360 and 3D printing, team engineering with a sponsor.
