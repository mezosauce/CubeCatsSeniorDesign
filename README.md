# HABSat-1 On-Board Computer (OBC) Subsystem

**Senior Design Final Project Report & Repository Documentation**  
_Department of Electrical Engineering and Computer Science_  
_College of Engineering and Applied Science, University of Cincinnati_  
_In Partnership with the UC CubeCats Student Satellite Organization_

---

## Table of Contents

1. [Team names including the advisor, and a project abstract of at most 400 ASCII characters](#1-team-names-including-the-advisor-and-a-project-abstract-of-at-most-400-ascii-characters)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget, meaning expenses to date or a statement that there have been none, plus the value and source of donated items](#9-budget-meaning-expenses-to-date-or-a-statement-that-there-have-been-none-plus-the-value-and-source-of-donated-items)
10. [Appendix, with references, repository links, meeting notes, and evidence of 45 hours of effort per member](#10-appendix-with-references-repository-links-meeting-notes-and-evidence-of-45-hours-of-effort-per-member)

---

## 1. Team names including the advisor, and a project abstract of at most 400 ASCII characters

### Team Members

| Member Name            | Major / Department        | Email Address                                       | Primary Senior Design Role  |
| :--------------------- | :------------------------ | :-------------------------------------------------- | :-------------------------- |
| **Matthew Goldsberry** | Computer Science (BS/MS)  | [goldsbme@mail.uc.edu](mailto:goldsbme@mail.uc.edu) | OBC Team Lead (Coordinator) |
| **Caden O'Leary**      | Computer Science          | [olearycb@mail.uc.edu](mailto:olearycb@mail.uc.edu) | OBC Documentation Owner     |
| **Elmoataz Abdellah**  | Computer Science          | [abdellea@mail.uc.edu](mailto:abdellea@mail.uc.edu) | OBC QA / Test Owner         |
| **Seunghun Lee**       | Computer Science (BS/MS)  | [lee7su@mail.uc.edu](mailto:lee7su@mail.uc.edu)     | OBC Developer / Architect   |
| **Kristen Griessman**  | Cybersecurity Engineering | [griesska@mail.uc.edu](mailto:griesska@mail.uc.edu) | OBC Security Owner          |

### Faculty Advisor

- **Dr. William Hawkins III**, Assistant Professor, Department of Computer Science, University of Cincinnati  
  Email: [hawkinwh@ucmail.uc.edu](mailto:hawkinwh@ucmail.uc.edu)

---

### Project Abstract

> In partnership with the UC CubeCats, we are developing On-Board Computer (OBC) flight software for HABSat-1, a 3U CubeSat monitoring Lake Erie harmful algal blooms. Built on FreeRTOS and NASA F', it pairs an EnduroSat OBC Type I with an RP2350 coprocessor, orchestrating CAN/UART/SPI buses, ASCON-128 crypto, autonomous pass scheduling, onboard CI image processing, and MRAM-backed fault recovery.

---

## 2. Project Description

### 2.1 Mission Background & Objectives

The HABSat-1 mission is a nanosatellite project conceived and engineered by the University of Cincinnati CubeCats student satellite organization. Harmful Algal Blooms (HABs) in freshwater bodies, particularly Lake Erie, present grave ecological hazards, contaminate municipal drinking water reservoirs, produce potent cyanotoxins, and damage regional economies. Existing orbital remote sensing platforms often lack the required revisit rates, narrow spectral channels, or spatial resolution needed for localized, timely bloom detection.

HABSat-1 addresses these operational challenges by deploying a 3U CubeSat equipped with a custom optical payload: a drone-rated multispectral imager (capturing narrowband spectral lines at 620 nm, 650 nm, 680 nm, and 708 nm with a 10 nm FWHM bandwidth) and a context truth imager. Operating from Low Earth Orbit (LEO), HABSat-1 achieves a Ground Sampling Distance (GSD) of less than 90 meters per pixel, delivering high-resolution imagery and georeferenced data products to environmental researchers and water quality managers.

### 2.2 On-Board Computer (OBC) Flight Software Scope

This senior design project encompasses the end-to-end design, implementation, and verification of the initial prototype flight software for the HABSat-1 On-Board Computer (OBC) subsystem. The flight software acts as the central intelligence of the spacecraft, governing command execution, subsystem coordination, and data routing across all flight modes.

The primary software responsibilities include:

1. **Command and Data Handling (CDH):** Ingesting, decrypting, authenticating, validating, queuing, and dispatching telecommands uplinked from the University of Cincinnati Ground Station, and transmitting deterministic positive acknowledgments (ACKs) or error-coded rejections (NACKs).
2. **Autonomous Mission & Pass Sequencing:** Operating a deterministic 10-mode Finite State Machine (Pre-Launch, Initialization, Checkout, Standby, Imaging, Downlink, Repeater, Low-Power, Safe, and Emergency modes) and executing autonomous orbital imaging pass sequences derived from Two-Line Element (TLE) ephemeris propagation.
3. **Subsystem Orchestration & Health Telemetry:** Polling and analyzing health and operational telemetry from all spacecraft subsystems (Attitude Determination and Control System [ADCS], Electrical Power Subsystem [EPS], Imager Adapter, Data Processor, Data Storage, UHF Telemetry Radio, and S-Band Downlink Radio) on a fixed 60-second cycle, while responding to asynchronous fault alerts in under 100 milliseconds.
4. **On-Board Science Processing & Storage Management:** Commanding onboard Chlorophyll Index (CI) computation and lossless image compression on a dedicated secondary coprocessor, georeferencing image frames with ECEF coordinates and LVLH orientation vectors, managing dual-tier storage (SPI MRAM and SPI NAND Flash), and ensuring verified handshake image retention until explicit ground confirmation.
5. **Fault Detection, Isolation, and Recovery (FDIR):** Supervising multi-tier hardware watchdog timers, handling bus contention and node failures over CAN and SPI, maintaining radiation-tolerant state persistence in MRAM, and providing fail-safe transitions to thermally benign, power-positive Safe Modes.

### 2.3 Software & Hardware Architecture Overview

The avionics architecture utilizes an asymmetric dual-processor computing platform:

- **Main Computer:** An EnduroSat OBC Type I space-qualified PC/104 board equipped with an ARM Cortex-M4F microcontroller (STM32F407VG) running FreeRTOS and the open-source NASA F' (F Prime) component framework.
- **Data Processor (DP):** An auxiliary RP2350 coprocessor (dual Cortex-M33 / Hazard3 cores with 520 KB SRAM) dedicated to high-bandwidth image ingestion, Chlorophyll Index calculations, and direct SPI streaming to the S-Band transmitter.
- **Internal Buses:** Fixed 12-byte CAN 2.0B frames connect the Main Computer with the ADCS, Power Computer, Imager Adapter, and Data Processor; high-speed UART connects optical payloads to the Data Processor; SPI links both processors to mass memory and high-rate radios; and discrete GPIO pins control post-deployment burn-wire mechanisms.

> For the complete standalone project charter and team background, see [Project-Description.md](Project-Description.md).

---

## 3. User Stories and Design Diagrams

### 3.1 Stakeholder Classification

| Stakeholder                       | Category  | Operational Interest & Role                                                                                                                                                        |
| :-------------------------------- | :-------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Satellite Operator**            | Primary   | UC CubeCats operations personnel commanding the satellite via the Ground Station, monitoring real-time telemetry, managing pass schedules, and verifying telecommand execution.    |
| **Environmental Data Researcher** | Secondary | Scientists and limnologists utilizing calibrated, georeferenced multispectral imagery and Cyanobacteria Index maps to track bloom proliferation across Lake Erie.                  |
| **Future Club Members**           | Secondary | Incoming student engineers inheriting the flight software codebase, NASA F' framework architecture, SITL testing environments, and documentation for subsequent CubeCats missions. |
| **Amateur Radio Operator**        | Hidden    | Licensed amateur operators worldwide receiving public UHF housekeeping beacons and utilizing the onboard digital repeater (digipeater) in accordance with FCC regulations.         |

### 3.2 User Stories

- **US-01 (Primary — Satellite Operator):**  
  _As a satellite operator,_ I want to send authorized commands to HABSat-1 and receive confirmation that the commands were processed, _so that_ I can control spacecraft operations and verify that the satellite received my instructions.
- **US-02 (Secondary — Environmental Data Researcher):**  
  _As an environmental data researcher,_ I want HABSat-1 to collect multispectral images with their corresponding observation time and mission data, _so that_ I can use the collected data to analyze harmful algae blooms in the Great Lakes.
- **US-03 (Secondary — Future Club Members):**  
  _As a future CubeCats member working on the next satellite mission,_ I want to be able to learn from the HABSat-1 flight software documentation and development decisions, _so that_ I can understand how the previous mission was designed and use that knowledge when developing the next satellite.
- **US-04 (Hidden — Amateur Radio Operator):**  
  _As a licensed amateur radio operator communicating with HABSat-1,_ I want to understand and follow the satellite's communication requirements and procedures, _so that_ I can communicate with the satellite in accordance with the mission's operating procedures and applicable amateur radio regulations.

### 3.3 Core Use Case (`UC-01`: Send and Process Spacecraft Command)

- **Primary Actor:** Satellite Operator
- **Secondary Actors:** Ground Station, HABSat-1 On-Board Computer (OBC), Satellite Subsystem
- **Preconditions:**
  1. HABSat-1 OBC is powered on and flight software is running nominally.
  2. Ground Station has established a reliable RF communication link with HABSat-1.
  3. Satellite Operator is authorized and possesses valid cryptographic keys.
  4. Command opcode and parameters are supported by flight software.
  5. Command is valid for the spacecraft's current operational mode.
- **Main Success Flow:**
  1. _Operator:_ Transmits an authorized telecommand from the Ground Station.
  2. _Ground Station:_ Encrypts (ASCON-AEAD128), frames, and transmits the command over UHF.
  3. _OBC:_ Ingests the RF frame over the UART radio interface.
  4. _OBC:_ Decrypts payload, verifies 128-bit MAC tag, validates sequence counter, and checks mode legality.
  5. _OBC:_ Routes the validated command to the target subsystem across the internal CAN/SPI bus.
  6. _Target Subsystem:_ Executes the command and returns an execution status code.
  7. _OBC:_ Persists command outcome to non-volatile SPI MRAM/Flash.
  8. _OBC:_ Transmits an encrypted positive execution confirmation (ACK) to the Ground Station.
  9. _Ground Station:_ Ingests ACK and displays success on the operator console.
- **Alternate Flow (A1: Scheduled Command):** If the command contains a future epoch timestamp, the OBC validates syntax, stores it in the 16-slot scheduled task queue, issues a scheduling confirmation, waits until the target epoch, and executes the command autonomously.
- **Exception Flow (E1: Invalid/Unauthorized Command):** If decryption fails, MAC tag is corrupted, parameters exceed bounds, or the command is unauthorized in the active mode, the OBC discards the frame, increments a security counter, and queues an error-coded rejection (NACK) without propagating the instruction to subsystems.

### 3.4 Acceptance Criteria

- **AC-01.1 (Successful Command):** Given the OBC is running, the RF link is established, and the operator sends a valid command for the current mode, when received, then the OBC shall validate, dispatch to the target subsystem, and downlink a positive ACK status.
- **AC-01.2 (Invalid Command):** Given an incoming command is malformed, out-of-bounds, unauthenticated, or invalid in the current mode, when validated, then the OBC shall reject the command, block subsystem dispatch, log the fault, and downlink a NACK with an error reason code.
- **AC-01.3 (Scheduled Command):** Given a valid command with a future epoch timestamp, when the scheduled epoch is reached, then the OBC shall autonomously execute the command and record execution telemetry.

> For the complete standalone user stories, use cases, and acceptance criteria specifications, see [User_Stories.md](User_Stories.md).

---

### 3.5 Core Engineering Specifications (One-Click Links)

The complete baseline engineering specifications governing the HABSat-1 On-Board Computer flight software are linked directly below:

- [Requirements Document (v1.0)](Requirements_Document.md) — Comprehensive L0 to L4 requirements baseline, modal verb requirements, stakeholder goals, domain glossary, and constraint mappings.
- [Technical Specification Document (v1.0)](Technical_Specification.md) — Complete D0/D1/D2 avionics architecture, bus protocol frames (CAN, UART, SPI, GPIO), ASCON-AEAD128 encryption schemas, telecommand dictionary (`0x00`–`0x16`), and 80 component edge cases (`EC-01`–`EC-80`).
- [Test Plan Document (v1.0)](Test_Plan.md) — Complete verification and validation strategy, test pyramid architecture, measurable success thresholds, and 182 test cases (`TC-001`–`TC-310`).

---

### 3.6 System Engineering Conventions & Requirement Classification

The HABSat-1 project defines its technical requirements according to established aerospace engineering standards and formal conventions:

- **Aerospace Modal Verbs:**
  - **`"... shall ..."` (Mandatory Requirement):** Indicates an inviolable condition that must be satisfied by the system. Failure to satisfy a `"shall"` requirement constitutes a project failure.
  - **`"... should ..."` (Recommended Requirement):** Indicates a strongly recommended capability or operational goal. Failure to satisfy a `"should"` requirement does not constitute system failure.
- **MoSCoW Prioritization Opt-Out:** The project has formally opted out of the MoSCoW prioritization model in favor of CubeCats modal-verb hierarchy (`"shall"` / `"should"`), ensuring alignment with aerospace industry Preliminary Design Review (PDR) standards.
- **Permanent Stable Identifier & Withdrawal Policy:** Every requirement carries a unique, permanent identifier (`No.` and `L#-XXX-###`). IDs are permanent and immutable: when draft requirements `No. 177` through `184` (`L3-OBC-177` to `L3-OBC-184`) were retired during the transition to the dedicated Data Processor architecture, their numbers were permanently retired rather than renumbering subsequent requirements.
- **Requirement Hierarchy Levels:**
  - **L0 (Mission Objectives):** Overarching scientific and educational goals of the HABSat-1 mission.
  - **L1 (Mission Requirements):** Functional mission expectations derived from primary and secondary stakeholders.
  - **L2 (System Requirements):** Total spacecraft system capabilities required to meet mission goals.
  - **L3 (Subsystem Requirements):** Specific functional and non-functional performance boundaries allocated to the OBC subsystem.
  - **L4 (Component Requirements):** Low-level hardware, software, and firmware implementation constraints on avionics nodes and RTOS tasks.
- **Verification Methods:**
  - **Analysis:** Mathematical modeling, simulations, or derived calculations predicting compliance.
  - **Demonstration:** Realized physical product demonstrating observable qualitative behavior.
  - **Inspection:** Visual examination of physical hardware, dimensions, or configuration artifacts.
  - **Test:** Empirical measurement and quantitative verification under controlled inputs and operational test rigs.

---

### 3.7 Subsystem Avionics Architecture & Brief Purpose for Each Component

The HABSat-1 avionics architecture orchestrates eleven interacting subsystem components:

1. **Main Computer (OBC):** Hosted on the EnduroSat OBC Type I space-qualified PC/104 board equipped with an ARM Cortex-M4F microcontroller (STM32F407VG). Acts as the primary flight computer executing FreeRTOS and NASA F' components for the deterministic 10-mode Finite State Machine, telecommand decryption/validation, 60-second telemetry polling, 16-pass imaging sequencer, and multi-tier watchdog supervision.
2. **Data Processor (DP):** Dedicated RP2350 coprocessor (dual Cortex-M33 / Hazard3 cores with 520 KB SRAM) that ingests raw multispectral frames from the Imager Adapter over UART, computes the Chlorophyll Index (CI), executes lossless compression, writes processed data to mass storage, and streams imagery directly to the S-Band radio.
3. **Data Storage (DS):** Dual-tier non-volatile memory over SPI comprising radiation-tolerant SPI MRAM (for 30-second state persistence, boot counters, inhibit timers, parameter tables) and high-density SPI NAND Flash (for CRC32-verified multispectral images and FIFO telemetry logs).
4. **ADCS Computer & Stack:** Dedicated attitude controller interfacing with attitude sensors (sun sensors, magnetometer, gyroscopes over I2C), actuators (reaction wheels and magnetorquers), and GPS receiver (SPI + 1PPS). Propagates orbits from forwarded TLEs, executes closed-loop target tracking, and provides georeferencing attitude data.
5. **Power Computer (EPS) & Stack:** Manages solar array MPPT charging, monitors battery State of Charge (SoC), switches subsystem power rails with staggered 50 ms delays, monitors Main Computer watchdog heartbeats, and maintains backup failover UART beaconing to the UHF radio.
6. **Optical Payloads & Imager Adapter:** Operates the Multispectral Imager (620 nm, 650 nm, 680 nm, 708 nm narrowband) and Truth Imager (RGB context) via Camera Link; streams raw frames over high-speed UART to the Data Processor.
7. **Secondary Payload:** Candidate experimental external payload (e.g., MyRadar) interfaced via a dynamically gated, power-sheddable UART line.
8. **Telemetry / Command Radio (UHF) & Antenna:** Half-duplex transceiver operating at 435–438 MHz for encrypted Ground Station telecommands, 49-second unencrypted housekeeping beacons, engineering telemetry downlinks, backup image thumbnails, and amateur radio digipeating.
9. **Main Downlink Radio (S-Band) & Antenna:** High-data-rate transmitter (2.4 GHz) fed directly by the Data Processor over SPI DMA (42 MHz) for downlinking full multispectral and CI image datasets.
10. **Deployment Mechanisms:** Discrete GPIO-driven burn-wire release circuits with hardware PWM current clamping (<= 2.5 A), 100 ms microswitch debouncing, and mandatory 30-minute post-dispenser inhibit timers.
11. **Ground Station (GS):** Earth terminal running NASA F' Ground Data System (GDS), SQLite telemetry database (`habsat_gds.db`), and React TypeScript operator dashboard for telecommanding and pass monitoring.

---

### 3.8 System Design Diagrams (D0, D1, D2)

The flight software and system architecture were formalized and validated across three progressive design deliverables:

- [D0 High-Level Design Architecture (PDF)](Design_Diagrams/D0_High_Level_Design.pdf) — Block diagrams, data/power lines, protocol lines, and Architecture Decision Records (ADRs 001–004).
- [D1 Detailed Design Specification (PDF)](Design_Diagrams/D1_Detailed_Design.pdf) — Embedded non-relational data model, Pass Execution Sequencer algorithm, Build-vs-Reuse decisions, CAN/UART/SPI/GPIO API contracts, and NASA F' framework structure.
- [D2 Component Edge Cases & Interface Specification (PDF)](Design_Diagrams/D2_Detailed_Design.pdf) — Subsystem cardinality models, Ground Station telecommand dictionary (`0x00`–`0x16`), 80 component edge cases (`EC-01`–`EC-80`), and FDIR recovery logic.
- [System Design Diagrams Source (Draw.io)](Design_Diagrams/design_diagrams.drawio) — Complete editable vector source models.

---

### 3.9 Requirements Traceability Matrix

The Traceability Matrix maps every project requirement (`L0` mission objectives through `L4` component requirements and `CON-01` to `CON-10` constraints) to its implementing design component (D0/D1/D2) and corresponding test case (`TC-###`), verifying that there are **no orphan requirements and no orphan test cases**.

| Req ID                   | Description                                                                                                                                                                                      | Design Component (D0/D1/D2)                                                                                                                                                                    | Status      | Test Case       |
| :----------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- | :-------------- |
| L0-PRJ-001               | Science Objective: Demonstrate collection of multispectral images of HAB dynamics on Lake Erie from LEO.                                                                                         | D0: Multispectral Imager, Truth Imager, Imager Adapter, Main Computer, Data Processor                                                                                                          | Designed    | TC-001          |
| L0-PRJ-002               | Technology Objective: Demonstrate low-cost, drone-rated multispectral imager for remote sensing from space.                                                                                      | D0: Payload Stack (Multispectral Imager, Imager Adapter), Avionics Stack                                                                                                                       | Designed    | TC-002          |
| L0-PRJ-004               | External Stakeholder Requirements: Comply with all external stakeholder requirements.                                                                                                            | D0/D1/D2: Complete HABSat-1 Avionics, Comms, and Payload Architecture                                                                                                                          | Designed    | TC-004          |
| L1-SCI-008               | Multispectral Imaging Data: Cover 620 nm, 650 nm, 680 nm, and 708 nm wavelengths with 10 nm FWHM bandwidth.                                                                                      | D0: Multispectral Imager, Imager Adapter; D1: `CMD_IMG_TRIGGER_BURST` (`0x31`); D2: `MultiImg_FilterHoming` (`EC-57`)                                                                          | Designed    | TC-008          |
| L1-SCI-009               | Imaging Ground Resolution: Multispectral images shall have a GSD <= 90 meters per pixel.                                                                                                         | D0: Main Computer, ADCS Computer; D1: Pass Execution Sequencer Pre-Pass Check                                                                                                                  | Designed    | TC-009          |
| L1-SCI-010               | Imaging Georeference: Each multispectral image shall have a coordinate reference locating its geographical center.                                                                               | D0: Main Computer, ADCS Computer, GPS Receiver; D1: Image Georeference Metadata Header                                                                                                         | Designed    | TC-010          |
| L1-SCI-012               | Mission Length: Collect multispectral imagery of Lake Erie over at least one year.                                                                                                               | D0: Avionics & Power Stack; D1: EnduroSat OBC Type I & FreeRTOS Static Architecture                                                                                                            | Designed    | TC-012          |
| L1-MIS-015               | Flight Element: Use a single prototype CubeSat to collect and downlink all multispectral imagery from orbit.                                                                                     | D0: HABSat-1 Integrated Spacecraft Architecture                                                                                                                                                | Designed    | TC-015          |
| L1-PRJ-018               | Amateur Radio Support: Support amateur radio community via repeater/beacon operations.                                                                                                           | D0: Main Computer, Telemetry/Command Radio (UHF); D1: `RADIO_BEACON_TX` (`0xA1`), `RADIO_DIGIPEAT_STAGING` (`0xA3`)                                                                            | Designed    | TC-018          |
| L1-PRJ-019               | Communication Regulation Compliance: Comply with all US FCC regulations for radio frequencies.                                                                                                   | D0: Telemetry/Command Radio, Main Downlink Radio; D1/D2: 45-min RF Inhibit & `Enter RF Inhibit` (`0x07`)                                                                                       | Designed    | TC-019          |
| L1-PRJ-020               | Remote Sensing Regulation Compliance: Comply with all US NOAA remote sensing regulations.                                                                                                        | D0: Main Computer, Payload Stack; D1/D2: ASCON-AEAD128 Downlink Encryption & GSD Check                                                                                                         | Designed    | TC-020          |
| L1-PRJ-021               | Export Control Compliance: Comply with all US EAR and ITAR export control and research security regulations.                                                                                     | D1/D2: Public-Domain ASCON-AEAD128 Cipher & Write-Protected NVM Key Storage                                                                                                                    | Designed    | TC-021          |
| L2-SYS-026               | Form Factor: The CubeSat shall have a 3U form-factor.                                                                                                                                            | D0: Structures & Avionics PC/104 Stack                                                                                                                                                         | Designed    | TC-026          |
| L2-SYS-027               | Total Mass: The CubeSat shall have a mass <= 6000 grams.                                                                                                                                         | D0: Spacecraft Mass Budget & Avionics Stack                                                                                                                                                    | Designed    | TC-027          |
| L2-SYS-038               | Imaging Pointing: Actively point the multispectral imager to capture targeted area during an imaging pass.                                                                                       | D0: Main Computer, ADCS Computer, Attitude Actuators; D1: `CMD_ADCS_SET_MODE` (`0x02`)                                                                                                         | Designed    | TC-038          |
| L2-SYS-040               | Attitude Determination: Determine orientation in LVLH frame during capture of each image.                                                                                                        | D0: ADCS Computer, Attitude Sensors; D2: `ACDS_MatrixGuard` (`EC-01`), `SunSensor_Filter` (`EC-05`)                                                                                            | Designed    | TC-040          |
| L2-SYS-041               | Position Determination: Determine position in ECEF frame during capture of each image.                                                                                                           | D0: ADCS Computer, GPS Receiver, GPS Antenna; D2: `ACDS_NavFallback` (`EC-04`), `GPS_BoundsCheck` (`EC-13`)                                                                                    | Designed    | TC-041          |
| L2-SYS-042               | Image Data Storage: Store at least 7 multispectral images onboard at a given time.                                                                                                               | D0: Data Storage (SPI NAND Flash); D1: `DS_CHECK_IMAGE_INDEX` (`0x0200`); D2: `Storage_SpaceManager` (`EC-69`)                                                                                 | Designed    | TC-042          |
| L2-SYS-043               | Telemetry Collection: Collect health/status information of onboard systems for later downlink.                                                                                                   | D0: Main Computer, Data Storage; D1: F' `Svc::TlmChan`, `DS_WRITE_LOG` (`0x0100`)                                                                                                              | Designed    | TC-043          |
| L2-SYS-044               | System Lifetime: Designed to operate for at least 2 years.                                                                                                                                       | D1: EnduroSat OBC Type I, SPI MRAM, Wear-Leveled NAND Flash                                                                                                                                    | Designed    | TC-044          |
| L2-SYS-046               | Energy Balance: Maintain a positive orbit-average energy balance in all nominal operational modes.                                                                                               | D0: Power Computer, Solar Panels, Battery Charging; D1: `CMD_PWR_RAIL_ON/OFF` (`0x21`/`0x22`); D2: `MPPT_ControlLoop` (`EC-26`)                                                                | Designed    | TC-046          |
| L2-SYS-048               | Safe Mode: Include a Safe Mode keeping the satellite power positive, thermally benign, and commandable.                                                                                          | D0: Main Computer, Power Computer; D2: `Power_SoCSupervisor` (`EC-21`), Safe Mode FSM                                                                                                          | Designed    | TC-048          |
| L2-SYS-049               | Commandability: Respond to and execute all valid ground station commands received.                                                                                                               | D0: Main Computer, Telemetry/Command Radio (UHF); D1: F' `Svc::CmdDispatcher`; D2: GS Command API (`0x00`–`0x16`)                                                                              | Designed    | TC-049          |
| L2-SYS-050               | Internal Temperature: All internal elements operational over -40 deg C to 60 deg C.                                                                                                              | D1: EnduroSat OBC Type I Hardware; D2: `Charge_ThermalCutoff` (`EC-25`), `Downlink_ThermalControl` (`EC-37`), `TruthImager_ThermalProtect` (`EC-56`)                                           | Designed    | TC-050          |
| L2-SYS-053               | Testing Interfaces: Include communication and power interfaces facilitating external testing when integrated.                                                                                    | D1: EnduroSat JP2/JP14 Umbilical Serial & SWD Programming Header                                                                                                                               | Designed    | TC-053          |
| L2-SYS-059               | Radiation Survivability: Mitigate radiation effects encountered in mission orbit.                                                                                                                | D1: Shielding, SPI MRAM, Golden Image Bootloader; D2: `MainComp_BootLoader` (`EC-67`), `Storage_BadBlockManage` (`EC-71`)                                                                      | Designed    | TC-059          |
| L2-SYS-060               | Heartbeat: Transmit a periodic beacon containing basic health telemetry when not actively downlinking.                                                                                           | D0: Main Computer, Telemetry/Command Radio, UHF Antenna; D1: `RADIO_BEACON_TX` (`0xA1`)                                                                                                        | Designed    | TC-060          |
| L2-SYS-061               | Downlink Capacity: Capable of downlinking at least 7 multispectral images per day.                                                                                                               | D0: Data Processor, Main Downlink Radio (S-Band) (`ADR-002`); D1: `CMD_DP_TRIGGER_DOWNLINK` (`0x12`)                                                                                           | Designed    | TC-061          |
| L2-MIS-071               | Deployment Wait Time: Do not deploy any deployables until >= 30 minutes have elapsed from dispenser exit.                                                                                        | D0: Main Computer, Deployment Mechanisms; D1: `DS_READ_FLAGS` (`0x0010`); D2: `Deploy_SafetyTimer` (`EC-78`)                                                                                   | Designed    | TC-071          |
| L2-MIS-072               | Transmission Wait Time: Do not transmit any signals until >= 45 minutes have elapsed from dispenser exit.                                                                                        | D0: Main Computer, UHF & S-Band Radios; D1: `DS_READ_FLAGS` (`0x0010`), Post-Deployment Timer                                                                                                  | Designed    | TC-072          |
| L2-MIS-073               | Independent Startup: Independently perform all startup activities (init, detumbling, deployables) within 1 week.                                                                                 | D0: Main Computer, ADCS, EPS, Deployment Mechanisms; D1: Initialization & Detumble FSM (`0x02`, `0x41`, `0x54`)                                                                                | Designed    | TC-073          |
| L2-MIS-074               | Imaging Criteria: Attempt to image a target when the entire feature can be imaged at GSD < 90 m/pixel.                                                                                           | D0: Main Computer, ADCS Computer; D1: Pass Execution Sequencer Pre-Pass Check                                                                                                                  | Designed    | TC-074          |
| L2-MIS-075               | Image Downlink: Downlink multispectral images from storage upon command by Ground Station.                                                                                                       | D0: Main Computer, Data Processor, Main Downlink Radio; D2: `Send Specified Images` (`0x11`), `Send Image via UHF` (`0x13`)                                                                    | Designed    | TC-075          |
| L2-MIS-078               | Transmission Shutdown: Disable and reenable transmissions from any onboard transmitter via ground command.                                                                                       | D0: Main Computer, UHF & S-Band Radios; D2: `Enter RF Inhibit` (`0x07`), `Exit RF Inhibit` (`0x08`)                                                                                            | Designed    | TC-078          |
| L2-MIS-079               | Command Encryption: All non-amateur radio commands to the CubeSat shall be encrypted.                                                                                                            | D0: Main Computer, UHF Radio; D1/D2: ASCON-AEAD128 Cipher & `Radio_SecurityHandler` (`EC-35`)                                                                                                  | Designed    | TC-079          |
| L2-MIS-080               | Amateur Repeater: Act as an amateur radio repeater when in nominal mode and not imaging/downlinking.                                                                                             | D0: Main Computer, UHF Radio; D1: `RADIO_DIGIPEAT_STAGING` (`0xA3`); D2: `Repeat Message` (`0x02`), `Radio_Arbiter` (`EC-34`)                                                                  | Designed    | TC-080          |
| L2-MIS-081               | Semi-Autonomous Operation: Autonomously execute nominal mission sequence without real-time ground contact.                                                                                       | D0: Main Computer; D1: Pass Execution Sequencer & 10-Mode FSM                                                                                                                                  | Designed    | TC-081          |
| L2-MIS-082               | Command ACK & Rejection Reporting: Transmit execution confirmation or rejection status with error reason for every telecommand.                                                                  | D0: Main Computer, UHF Radio; D1: `RADIO_SEND_DOWNLINK` (`0xA2`); D2: `DL-12` Command ACK                                                                                                      | Designed    | TC-082          |
| L2-MIS-083               | Time-Tagged Scheduled Command Execution: Receive, queue, and autonomously execute time-tagged telecommands at future epoch timestamps.                                                           | D0: Main Computer; D1: Static Schedule Queue (`N <= 16`) & Epoch Timer Dispatcher                                                                                                              | Designed    | TC-083          |
| L2-MIS-084               | Verified Handshake Image Purging: Retain captured image files in NVM until explicit purge command from Ground Station.                                                                           | D0: Main Computer, Data Storage, Imager Adapter; D1: `CMD_IMG_PURGE_BUFFER` (`0x33`); D2: `Purge Stored Image` (`0x14`)                                                                        | Designed    | TC-084          |
| L3-OBC-129               | Command Decryption: Decrypt encrypted telecommand packets received from Comms Subsystem prior to validation.                                                                                     | D0: Main Computer, Telemetry/Command Radio (UHF); D2: `Radio_SecurityHandler` (`EC-35`), ASCON-AEAD128                                                                                         | Designed    | TC-129          |
| L3-OBC-130               | Command Authentication: Verify cryptographic authenticity of all non-amateur telecommand packets.                                                                                                | D0: Main Computer, Telemetry/Command Radio (UHF); D2: `Radio_SecurityHandler` (`EC-35`)                                                                                                        | Designed    | TC-130          |
| L3-OBC-131               | Command Validation: Validate packet structure, parameter bounds, and operational mode compatibility before execution.                                                                            | D0: Main Computer; D1: F' `Svc::CmdDispatcher`; D2: `Radio_BufferManager` (`EC-33`), `SecPayload_ScriptParser` (`EC-63`)                                                                       | Designed    | TC-131          |
| L3-OBC-132               | Command Status Reporting: Transmit execution confirmation or rejection status code to Ground Station for every telecommand.                                                                      | D0: Main Computer, Telemetry/Command Radio; D1: `RADIO_SEND_DOWNLINK` (`0xA2`); D2: `DL-12` ACK                                                                                                | Designed    | TC-132          |
| L3-OBC-133               | Primary Image Downlink Operation: Retrieve, package, and stream specified image data to S-Band radio upon GS command.                                                                            | D0: Main Computer, Data Processor, Main Downlink Radio (`ADR-002`); D1: `CMD_DP_TRIGGER_DOWNLINK` (`0x12`); D2: `Downlink_StreamManager` (`EC-38`), `Downlink_BlockRequester` (`EC-39`)        | Designed    | TC-133          |
| L3-OBC-134               | Backup Image Downlink Operation: Route compressed image previews or metadata packets to UHF radio upon GS command.                                                                               | D0: Main Computer, Telemetry/Command Radio; D1: `RADIO_SEND_DOWNLINK` (`0xA2`); D2: `Send Image via UHF` (`0x13`), `DL-06`                                                                     | Designed    | TC-134          |
| L3-OBC-135               | Telemetry Downlink Operation: Transmit most recent full system telemetry data to Comms Subsystem upon GS command.                                                                                | D0: Main Computer, Telemetry/Command Radio; D1: `RADIO_SEND_DOWNLINK` (`0xA2`), `Svc::TlmChan`; D2: `Transmit Telemetry` (`0x01`), `Radio_TxController` (`EC-36`)                              | Designed    | TC-135          |
| L3-OBC-136               | Error Log Downlink Operation: Transmit recorded historical fault and error logs to Comms Subsystem upon GS command.                                                                              | D0: Main Computer, Data Storage, Telemetry/Command Radio; D1: `DS_WRITE_LOG` (`0x0100`); D2: `Send Errors` (`0x0B`), `DL-11`                                                                   | Designed    | TC-136          |
| L3-OBC-137               | Subsystem Mode Configuration: Configure operational state of all onboard subsystems according to active operational mode.                                                                        | D0: Main Computer, FreeRTOS Scheduling; D1: `CMD_ADCS_SET_MODE` (`0x02`), `CMD_PWR_RAIL_ON/OFF` (`0x21`/`0x22`)                                                                                | Designed    | TC-137          |
| L3-OBC-138               | Subsystem Monitoring: Collect and analyze subsystem telemetry data from all onboard subsystems every 60 seconds.                                                                                 | D0: Main Computer; D1: `CMD_ADCS_GET_STATUS` (`0x01`), `CMD_PWR_GET_VITALS` (`0x20`), `CMD_IMG_GET_STATUS` (`0x32`); D2: `Power_Parser` (`EC-23`), `GPS_HardwareMonitor` (`EC-16`)             | In progress | TC-138          |
| L3-OBC-139               | Asynchronous Subsystem Fault Handling: Process asynchronous fault alerts from onboard subsystems immediately upon receipt.                                                                       | D0: Main Computer; D1: Async CAN Alert Handlers (`0x44`, `0x51`, `0x63`); D2: `Power_SoCSupervisor` (`EC-21`)                                                                                  | Designed    | TC-139          |
| L3-OBC-140               | Heartbeat Operation: Construct heartbeat packet and send to Comms Subsystem immediately after telemetry collection.                                                                              | D0: Main Computer, Telemetry/Command Radio, UHF Antenna; D1: `RADIO_BEACON_TX` (`0xA1`)                                                                                                        | Designed    | TC-140          |
| L3-OBC-141               | System Timekeeping: Maintain a system clock and spacecraft epoch time.                                                                                                                           | D0: Main Computer; D1: RTC & Monotonic Tick Counter; D2: `GPS_TimeKeeper` (`EC-14`), `Deploy_SafetyTimer` (`EC-78`)                                                                            | Designed    | TC-141          |
| L3-OBC-142               | Primary GPS Time Synchronization: Synchronize spacecraft epoch time using GPS time readings from ADCS Subsystem.                                                                                 | D0: Main Computer, ADCS Computer, GPS Receiver; D2: `GPS_TimeKeeper` (`EC-14`)                                                                                                                 | Designed    | TC-142          |
| L3-OBC-143               | Fallback Ground Time Synchronization: Synchronize spacecraft epoch time using Ground Station telecommands when GPS unavailable.                                                                  | D0: Main Computer, Telemetry/Command Radio; D2: `Sync Time` (`0x16`)                                                                                                                           | Designed    | TC-143          |
| L3-OBC-144               | Data Storage: Provide at least 8 GB (baseline target) of onboard data storage.                                                                                                                   | D0: Data Storage (SPI NAND Flash); D2: `Storage_SpaceManager` (`EC-69`)                                                                                                                        | Designed    | TC-144          |
| L3-OBC-145               | State Non-Volatile Storage: Provide radiation-tolerant NVM (MRAM) for critical system states, mission phase flags, and inhibit timers.                                                           | D0: Data Storage (SPI MRAM); D1: `DS_READ_FLAGS` / `DS_WRITE_FLAG` (`0x0010`); D2: Peer Review Action #3 (MRAM Block)                                                                          | Designed    | TC-145          |
| L3-OBC-146               | Storage Management: Store, compress, decompress, and delete data in storage.                                                                                                                     | D0: Main Computer, Data Processor, Data Storage; D1: SPI Storage Driver; D2: `Storage_SpaceManager` (`EC-69`), `Storage_FileLockArbiter` (`EC-70`), `Storage_BadBlockManage` (`EC-71`)         | In progress | TC-146          |
| L3-OBC-147               | Verified Image Storage Purging: Retain captured image files in NVM until explicit Ground Station command is received.                                                                            | D0: Main Computer, Data Storage, Imager Adapter; D1: `CMD_IMG_PURGE_BUFFER` (`0x33`); D2: `Purge Stored Image` (`0x14`)                                                                        | Designed    | TC-147          |
| L3-OBC-148               | Data Storage Telemetry: Collect and analyze status and health information from onboard data storage devices.                                                                                     | D0: Main Computer, Data Storage; D2: `Storage_SpaceManager` (`EC-69`), `Storage_BusRecovery` (`EC-72`)                                                                                         | In progress | TC-148          |
| L3-OBC-149               | Main Computer Telemetry: Collect and analyze Main Computer status and health information.                                                                                                        | D0: Main Computer; D2: `MainComp_MemManager` (`EC-65`), `MainComp_Watchdog` (`EC-66`), `MainComp_CANSupervisor` (`EC-68`)                                                                      | Designed    | TC-149          |
| L3-OBC-150               | Data Processor Telemetry: Collect and analyze health and processing status telemetry from the Data Processor.                                                                                    | D0: Main Computer, Data Processor; D1: `MSG_DP_ACK` (`0x70`), `MSG_DP_DOWNLINK_STATUS` (`0x73`); D2: `Processor_DSPMonitor` (`EC-76`)                                                          | In progress | TC-150          |
| L3-OBC-151               | TLE Forwarding: Forward TLEs, target coordinates, and flags to ADCS Subsystem upon receipt from Ground Station.                                                                                  | D0: Main Computer, ADCS Computer; D1: `CMD_ADCS_LOAD_TLE` (`0x03`), `CMD_ADCS_SET_TARGET_LAT/LON/ALT` (`0x04`–`0x06`); D2: `Uplink Orbit TLE Set` (`0x12`), `Send Target Coordinates` (`0x15`) | Designed    | TC-151          |
| L3-OBC-152               | Image Constraint Verification: Verify all imaging constraints are met prior to imaging a target.                                                                                                 | D0: Main Computer; D1: Pass Execution Sequencer Pre-Pass Check                                                                                                                                 | Designed    | TC-152          |
| L3-OBC-153               | Attitude Mode Commanding: Command ADCS Subsystem to transition between operational attitude modes based on schedule.                                                                             | D0: Main Computer, ADCS Computer, Attitude Actuators; D1: `CMD_ADCS_SET_MODE` (`0x02`); D2: `SBand_PointPredictor` (`EC-46`)                                                                   | Designed    | TC-153          |
| L3-OBC-154               | Imaging Execution: Command Payload Subsystem imagers to capture multispectral images.                                                                                                            | D0: Main Computer, Imager Adapter, Truth Imager, Multispectral Imager; D1: `CMD_IMG_TRIGGER_BURST` (`0x31`); D2: `TruthImager_StateSequencer` (`EC-54`)                                        | Designed    | TC-154          |
| L3-OBC-155               | Amateur Repeater Operation: Send received amateur radio transmission back to Comms Subsystem link to be rebroadcasted.                                                                           | D0: Main Computer, Telemetry/Command Radio, UHF Antenna; D1: `RADIO_DIGIPEAT_STAGING` (`0xA3`); D2: `Repeat Message` (`0x02`), `Radio_Arbiter` (`EC-34`)                                       | Designed    | TC-155          |
| L3-OBC-156               | OBC Reset Handling: Reset itself and all other systems to pre-launch state when onboard deployment switches are cycled.                                                                          | D0: Main Computer, Data Storage; D1: `DS_WRITE_FLAG` (`0x0010`), Pre-Launch Reset Handler                                                                                                      | Designed    | TC-156          |
| L3-OBC-157               | OBC Standby Power Consumption: Do not exceed 0.45 W (baseline target) during Standby Mode.                                                                                                       | D0: Main Computer, Power Computer; D1: EnduroSat OBC Type I (104–123 mA) & `CMD_PWR_RAIL_OFF` (`0x22`)                                                                                         | Designed    | TC-157          |
| L3-OBC-158               | OBC Peak Power Consumption: Do not exceed 2.50 W (baseline target) during active image processing.                                                                                               | D0: Main Computer, Data Processor, Power Computer; D1: EnduroSat OBC Type I + RP2350 Power Budget                                                                                              | Designed    | TC-158          |
| L3-OBC-159               | Software Fault Recovery: Detect and recover from onboard software exceptions, task hangs, and memory corruption events.                                                                          | D0: Main Computer; D1: `F' Svc::Health` Watchdog Wrapper; D2: `MainComp_MemManager` (`EC-65`), `MainComp_Watchdog` (`EC-66`), `MainComp_BootLoader` (`EC-67`)                                  | Designed    | TC-159          |
| L3-OBC-160               | Communication Bus Fault Recovery: Detect and isolate communication faults on internal data buses without compromising unaffected subsystems.                                                     | D0: Main Computer, Power Computer; D2: `MainComp_CANSupervisor` (`EC-68`), `Storage_BusRecovery` (`EC-72`), Peer Review Action #4 (UART Watchdog)                                              | Designed    | TC-160          |
| L3-OBC-161               | Safe Mode Transition: Transition spacecraft to Safe Mode autonomously upon unrecoverable faults or low-battery alerts, or upon GS command.                                                       | D0: Main Computer, Power Computer; D1: `MSG_PWR_LOW_BATTERY_ALERT` (`0x51`); D2: `Power_SoCSupervisor` (`EC-21`)                                                                               | Designed    | TC-161          |
| L3-OBC-162               | Safe Mode Exit: Transition spacecraft out of Safe Mode back to nominal modes only upon authenticated GS command.                                                                                 | D0: Main Computer, Telemetry/Command Radio; D2: `Exit Safe Mode` (`0x03`)                                                                                                                      | Designed    | TC-162          |
| L3-OBC-163               | OBC Radiation Shielding: Include radiation shielding for Main Computer, Data Processor, and Data Storage components.                                                                             | D0: Avionics Stack Enclosure & EnduroSat OBC Type I Hardware                                                                                                                                   | Designed    | TC-163          |
| L3-OBC-164               | OBC Mass Limit: Do not exceed 250 grams (baseline target) in mass.                                                                                                                               | D0: Avionics Stack Mass Allocation                                                                                                                                                             | Designed    | TC-164          |
| L3-OBC-165               | OBC Volume: Fit within 95 mm x 95 mm x 25 mm PC/104 envelope.                                                                                                                                    | D0/D1: EnduroSat OBC Type I PC/104 Mechanical Form Factor                                                                                                                                      | Designed    | TC-165          |
| L3-OBC-166               | Radiation-Resistant Reboot: Overwrite flight software from radiation-resistant memory device during reboot.                                                                                      | D0: Main Computer, Data Storage; D2: `MainComp_BootLoader` (`EC-67`)                                                                                                                           | Designed    | TC-166          |
| L3-OBC-167               | On-Board Chlorophyll Index Processing: Include dedicated Data Processor executing Chlorophyll Index conversion on captured imagery.                                                              | D0: Data Processor (`ADR-001`), Data Storage; D1: `CMD_DP_START_PROCESSING` (`0x10`); D2: `Processor_MathGuard` (`EC-73`), `Processor_DynamicScheduler` (`EC-74`)                              | In progress | TC-167          |
| L3-OBC-168               | Schedule Telecommand Execution: Store time-tagged telecommands in schedule queue and execute at specified spacecraft epoch.                                                                      | D0: Main Computer; D1: Static Schedule Queue (`N <= 16`)                                                                                                                                       | Designed    | TC-168          |
| L3-OBC-169               | Post-Deployment Inhibit Enforcement: Enforce minimum 30-min deployable wait timer and 45-min RF transmission wait timer.                                                                         | D0: Main Computer, Data Storage, Deployment Mechanisms; D1: `DS_READ_FLAGS` (`0x0010`); D2: `Deploy_SafetyTimer` (`EC-78`)                                                                     | Designed    | TC-169          |
| L3-OBC-170               | Autonomous Startup Sequencing: Autonomously coordinate deployable release and initial detumbling within 1 week of dispenser exit.                                                                | D0: Main Computer, ADCS, EPS, Deployment Mechanisms; D1: `PIN_DEP_*`, `CMD_ADCS_SET_MODE` (`0x01`), `MSG_ADCS_DETUMBLE_COMPLETE` (`0x41`), `MSG_PWR_DEPLOY_CONFIRM` (`0x54`)                   | Designed    | TC-170          |
| L3-OBC-171               | Commanded RF Transmission Inhibit: Disable and reenable all onboard RF transmissions upon valid GS shutdown command.                                                                             | D0: Main Computer, UHF & S-Band Radios; D2: `Enter RF Inhibit` (`0x07`), `Exit RF Inhibit` (`0x08`)                                                                                            | Designed    | TC-171          |
| L3-OBC-172               | Integrated Ground Diagnostic Interface: Provide external umbilical interface accessible when integrated for flashing and diagnostics.                                                            | D1: EnduroSat OBC Type I JP2/JP14 Umbilical Interface                                                                                                                                          | Designed    | TC-172          |
| L3-OBC-173               | Image Georeference Metadata Tagging: Associate synchronized ECEF position and LVLH attitude estimates with each captured image set.                                                              | D0: Main Computer, ADCS Computer; D1: Image Georeference Sidecar Header                                                                                                                        | Designed    | TC-173          |
| L3-OBC-174               | Thermal Control Actuation: Enforce subsystem thermal operating inhibits based on collected temperature telemetry.                                                                                | D0: Main Computer, EPS, Payload, Comms; D2: `Charge_ThermalCutoff` (`EC-25`), `Downlink_ThermalControl` (`EC-37`), `TruthImager_ThermalProtect` (`EC-56`)                                      | Designed    | TC-174          |
| L3-OBC-175               | On-Orbit Parameter Reconfiguration: Support updating configurable operational thresholds, timeouts, and coefficients via telecommand.                                                            | D0: Main Computer, Data Storage (MRAM); D1: Non-Volatile Parameter Table                                                                                                                       | Planned     | TC-175          |
| L3-OBC-176               | On-Orbit Flight Software Reprogrammability: Support receiving, verifying, and installing updated flight software images on orbit.                                                                | D0: Main Computer, Data Storage; D1: Bootloader & Staging Partition (Task 002)                                                                                                                 | Planned     | TC-176          |
| L3-OBC-177 to L3-OBC-184 | [WITHDRAWN] Draft requirements 177–184 retired during D1/D2 decomposition without renumbering.                                                                                                   | Withdrawn (IDs permanently retired)                                                                                                                                                            | Designed    | N/A (Withdrawn) |
| L4-OBC-185               | Telecommand Decryption: Decrypt encrypted telecommand frames prior to command parsing.                                                                                                           | D0: Main Computer, Telemetry/Command Radio; D2: `Radio_SecurityHandler` (`EC-35`), ASCON-AEAD128 (Task 024)                                                                                    | In progress | TC-185          |
| L4-OBC-186               | Telecommand Authentication: Verify cryptographic authentication tag of each non-amateur telecommand frame prior to execution.                                                                    | D0: Main Computer, Telemetry/Command Radio; D2: `Radio_SecurityHandler` (`EC-35`), ASCON-AEAD128 (Task 024)                                                                                    | In progress | TC-186          |
| L4-OBC-187               | Telecommand Replay Protection: Reject non-amateur telecommand frames with duplicate or out-of-window sequence counter.                                                                           | D0: Main Computer; D2: `Radio_SecurityHandler` (`EC-35`) Replay Window Counter                                                                                                                 | Designed    | TC-187          |
| L4-OBC-188               | Cryptographic Key Isolation: Store cryptographic keys in write-protected NVM inaccessible to unauthenticated interfaces.                                                                         | D0: Main Computer, Data Storage (MRAM/OTP Flash); D2: Protected Key Sector                                                                                                                     | Designed    | TC-188          |
| L4-OBC-189               | Unauthenticated Frame Rejection: Discard frames failing decryption/authentication and increment security rejection counter.                                                                      | D0: Main Computer; D2: `Radio_SecurityHandler` (`EC-35`)                                                                                                                                       | Designed    | TC-189          |
| L4-OBC-190               | Command Syntax Validation: Validate packet length, structure, and checksum of each received telecommand frame.                                                                                   | D0: Main Computer; D1: F' `Svc::CmdDispatcher`; D2: `Radio_BufferManager` (`EC-33`)                                                                                                            | Designed    | TC-190          |
| L4-OBC-191               | Command Parameter Bounds Checking: Verify all command arguments fall within defined operational boundary limits prior to dispatch.                                                               | D0: Main Computer; D2: Command Parameter Validator (`EC-11`, `EC-59`, `EC-63`)                                                                                                                 | Designed    | TC-191          |
| L4-OBC-192               | Command Mode Authorization: Reject telecommands not authorized for execution in the active spacecraft operational mode.                                                                          | D0: Main Computer; D1: Operational Mode State Machine Guard                                                                                                                                    | Designed    | TC-192          |
| L4-OBC-193               | Critical Command Safeguard: Require secondary confirmation check prior to executing reboot (`0x06`), power cycle (`0x05`), RF inhibit (`0x07`), Emergency Mode (`0x09`), or data purge (`0x14`). | D0: Main Computer; D2: Two-Step Confirmation State Machine (`0x05`, `0x06`, `0x07`, `0x09`, `0x14`)                                                                                            | Designed    | TC-193          |
| L4-OBC-194               | Command Execution Acknowledgment: Generate and queue positive ACK packet for every telecommand that passes validation and executes.                                                              | D0: Main Computer, UHF Radio; D1: `RADIO_SEND_DOWNLINK` (`0xA2`); D2: `DL-12` Command ACK                                                                                                      | Designed    | TC-194          |
| L4-OBC-195               | Command Rejection Reporting: Generate and queue negative NACK packet with error reason code for every rejected telecommand.                                                                      | D0: Main Computer, UHF Radio; D1: `RADIO_SEND_DOWNLINK` (`0xA2`); D2: E1 Exception Flow                                                                                                        | Designed    | TC-195          |
| L4-OBC-196               | Command Outcome Logging: Record execution or rejection status of every received telecommand in non-volatile log storage.                                                                         | D0: Main Computer, Data Storage; D1: `DS_WRITE_LOG` (`0x0100`)                                                                                                                                 | Designed    | TC-196          |
| L4-OBC-197               | Scheduled Command Queueing: Store valid telecommands tagged with future execution time in fixed-capacity schedule queue.                                                                         | D0: Main Computer; D1: Static Schedule Queue (`N <= 16`)                                                                                                                                       | Designed    | TC-197          |
| L4-OBC-198               | Scheduled Command Dispatch: Autonomously dispatch queued time-tagged telecommands when spacecraft epoch clock reaches target time.                                                               | D0: Main Computer; D1: FreeRTOS Epoch Timer Dispatcher                                                                                                                                         | Designed    | TC-198          |
| L4-OBC-199               | Downlink Frame Segmentation: Segment image and telemetry files into sequential transfer frames with sequence numbers and CRCs.                                                                   | D0: Main Computer, Data Processor; D1: File Chunking Module (Task 020); D2: `Downlink_StreamManager` (`EC-38`)                                                                                 | In progress | TC-199          |
| L4-OBC-200               | High-Rate Downlink Flow Control: Regulate data transfer to high-rate S-Band transmitter based on buffer status feedback.                                                                         | D0: Data Processor, Main Downlink Radio (`ADR-002`); D1: `MSG_DP_DOWNLINK_STATUS` (`0x73`); D2: `Downlink_StreamManager` (`EC-38`)                                                             | Designed    | TC-200          |
| L4-OBC-201               | Low-Rate Image Preview Routing: Route compressed image previews and metadata packets to UHF telemetry transceiver upon command.                                                                  | D0: Main Computer, Telemetry/Command Radio; D1: `RADIO_SEND_DOWNLINK` (`0xA2`); D2: `Send Image via UHF` (`0x13`), `DL-06`                                                                     | Designed    | TC-201          |
| L4-OBC-202               | On-Demand Telemetry Packaging: Compile current subsystem health, historical logs, and fault flags into transfer frames upon request.                                                             | D0: Main Computer, Data Storage; D1: F' `Svc::TlmChan`, `RADIO_SEND_DOWNLINK` (`0xA2`); D2: `Transmit Telemetry` (`0x01`), `Send Errors` (`0x0B`)                                              | Designed    | TC-202          |
| L4-OBC-203               | Housekeeping Beacon Assembly: Assemble unencrypted beacon containing time, mode, battery mV/SoC, temperatures, boot count, and fault flags.                                                      | D0: Main Computer; D1: `RADIO_BEACON_TX` (`0xA1`) Packet Builder                                                                                                                               | Designed    | TC-203          |
| L4-OBC-204               | Housekeeping Beacon Cadence: Dispatch housekeeping beacon packet at a fixed 49-second interval when RF enabled and no downlink active.                                                           | D0: Main Computer, Telemetry/Command Radio; D1: `RADIO_BEACON_TX` (`0xA1`) 49-s Timer                                                                                                          | Designed    | TC-204          |
| L4-OBC-205               | Beacon Low-Power Suppression: Automatically suspend housekeeping beacon when in Low-Power Mode or RF Inhibit active.                                                                             | D0: Main Computer; D1: Mode State Machine & `Enter Low-Power Mode` (`0x04`) / `Enter RF Inhibit` (`0x07`)                                                                                      | Designed    | TC-205          |
| L4-OBC-206               | Uplink Reception Priority: Prioritize incoming telecommand reception over outgoing beacon or repeater TX on half-duplex UHF channel.                                                             | D0: Main Computer, Telemetry/Command Radio; D2: `Radio_Arbiter` (`EC-34`)                                                                                                                      | Designed    | TC-206          |
| L4-OBC-207               | Amateur Repeater Buffering: Stage valid incoming amateur repeater packets in dedicated circular ring buffer of >= 64 kilobits.                                                                   | D0: Main Computer; D1: `RADIO_DIGIPEAT_STAGING` (`0xA3`) 64-kb Static Ring Buffer                                                                                                              | Designed    | TC-207          |
| L4-OBC-208               | Amateur Repeater Rate Limiting: Enforce maximum transmission duty cycle on rebroadcast amateur radio repeater packets.                                                                           | D0: Main Computer, Telemetry/Command Radio; D1: Repeater Duty-Cycle Limiter                                                                                                                    | Designed    | TC-208          |
| L4-OBC-209               | Operational Mode State Machine: Execute deterministic FSM across Pre-Launch, Initialization, Checkout, Standby, Imaging, Downlink, Repeater, Low-Power, Safe, and Emergency modes.               | D0: Main Computer; D1: 10-Mode Finite State Machine                                                                                                                                            | Designed    | TC-209          |
| L4-OBC-210               | Subsystem Power Rail Commanding: Command Power Subsystem to enable or disable individual subsystem rails according to active mode.                                                               | D0: Main Computer, Power Computer; D1: `CMD_PWR_RAIL_ON` (`0x21`), `CMD_PWR_RAIL_OFF` (`0x22`), `MSG_PWR_ACK` (`0x50`)                                                                         | Designed    | TC-210          |
| L4-OBC-211               | Graceful Subsystem Shutdown: Issue shutdown notification and verify pending data writes before removing subsystem power rails.                                                                   | D0: Main Computer, Data Storage, Subsystems; D1: `DS_CHECK_IMAGE_INDEX` (`0x0200`); D2: `SecPayload_ShutdownHandler` (`EC-64`)                                                                 | Designed    | TC-211          |
| L4-OBC-212               | Non-Volatile State Persistence: Record active mode, mission phase flags, boot counter, and cumulative inhibit timers in MRAM every 30 s.                                                         | D0: Main Computer, Data Storage (MRAM); D1: `DS_WRITE_FLAG` (`0x0010`); D2: Peer Review Action #3                                                                                              | Designed    | TC-212          |
| L4-OBC-213               | Post-Deployment Inhibit Timers: Enforce 30-min cumulative uptime delay before deployables and 45-min delay before RF transmissions.                                                              | D0: Main Computer, Data Storage; D1: `DS_READ_FLAGS` (`0x0010`); D2: `Deploy_SafetyTimer` (`EC-78`)                                                                                            | Designed    | TC-213          |
| L4-OBC-214               | Deployable Actuation Current Limiting: Limit release mechanism actuation current to <= 2.5 A during deployable release sequences.                                                                | D0: Main Computer, Deployment Mechanisms; D1: `PIN_DEP_*`; D2: `Deploy_CurrentLimiter` (`EC-77`)                                                                                               | Designed    | TC-214          |
| L4-OBC-215               | Deployable Feedback Debouncing: Filter deployable status switch signals over 100 ms debounce window and retry up to 2 times.                                                                     | D0: Main Computer, Deployment Mechanisms; D2: `Deploy_Debouncer` (`EC-79`), `UHF_DeployVerifier` (`EC-43`)                                                                                     | Designed    | TC-215          |
| L4-OBC-216               | Pre-Launch Reset Switch Handling: Zero persisted post-deployment timers and clear mission phase flags in NVM when switches cycle.                                                                | D0: Main Computer, Data Storage; D1: `DS_WRITE_FLAG` (`0x0010`)                                                                                                                                | Designed    | TC-216          |
| L4-OBC-217               | Monotonic Clock Maintenance: Maintain continuous monotonic tick counter and Real-Time Clock with drift rate <= 20 ppm.                                                                           | D0: Main Computer (EnduroSat OBC Type I RTC); D2: `GPS_TimeKeeper` (`EC-14`)                                                                                                                   | Designed    | TC-217          |
| L4-OBC-218               | Primary GPS Time Synchronization: Discipline spacecraft epoch clock using GPS time messages and 1PPS pulses from ADCS.                                                                           | D0: Main Computer, ADCS Computer, GPS Receiver; D2: `GPS_TimeKeeper` (`EC-14`)                                                                                                                 | Designed    | TC-218          |
| L4-OBC-219               | Fallback Ground Time Synchronization: Update spacecraft epoch clock upon valid `Sync Time` (`0x16`) telecommand when GPS unavailable.                                                            | D0: Main Computer, Telemetry/Command Radio; D2: `Sync Time` (`0x16`)                                                                                                                           | Designed    | TC-219          |
| L4-OBC-220               | Subsystem Telemetry Polling Scheduler: Poll health and status telemetry from Power, ADCS, Comms, Thermal, and Payload every 60 s.                                                                | D0: Main Computer; D1: `CMD_ADCS_GET_STATUS` (`0x01`), `CMD_PWR_GET_VITALS` (`0x20`), `CMD_IMG_GET_STATUS` (`0x32`) (Tasks 008, 012)                                                           | In progress | TC-220          |
| L4-OBC-221               | Telemetry Threshold Evaluation: Compare collected telemetry against mode bounds and assert fault flag when exceeded.                                                                             | D0: Main Computer; D1: Telemetry Fault Evaluator (Tasks 010, 014)                                                                                                                              | In progress | TC-221          |
| L4-OBC-222               | Asynchronous Fault Alert Handling: Preempt background tasks to process critical asynchronous fault alerts within 100 ms.                                                                         | D0: Main Computer; D1: FreeRTOS High-Priority ISR/Task (`0x44`, `0x51`, `0x63`)                                                                                                                | Designed    | TC-222          |
| L4-OBC-223               | Lossless Image Compression: Compress captured multispectral and truth image files losslessly prior to downlink packaging.                                                                        | D0: Data Processor; D2: `Processor_DynamicScheduler` (`EC-74`)                                                                                                                                 | In progress | TC-223          |
| L4-OBC-224               | Stored File Integrity Verification: Compute and store a CRC value for every file written to NVM mass storage and verify upon readback.                                                           | D0: Main Computer, Data Processor, Data Storage; D1: SPI File CRC32 Verifier                                                                                                                   | Designed    | TC-224          |
| L4-OBC-225               | Ground-Verified Image Deletion: Delete stored image files and clear camera buffers only upon authenticated `Purge Stored Image` (`0x14`) command.                                                | D0: Main Computer, Data Storage, Imager Adapter; D1: `CMD_IMG_PURGE_BUFFER` (`0x33`); D2: `Purge Stored Image` (`0x14`), Design Rationale #6                                                   | Designed    | TC-225          |
| L4-OBC-226               | Storage Capacity Telemetry: Measure and report available free capacity on NVM mass storage every 60 seconds.                                                                                     | D0: Main Computer, Data Storage; D2: `Storage_SpaceManager` (`EC-69`) (Task 021)                                                                                                               | In progress | TC-226          |
| L4-OBC-227               | Flash Bad-Block Remapping: Automatically remap write operations away from defective NVM blocks and increment bad-block counter.                                                                  | D0: Data Storage; D2: `Storage_BadBlockManage` (`EC-71`)                                                                                                                                       | Designed    | TC-227          |
| L4-OBC-228               | Storage Wear-Leveling Telemetry: Distribute writes across NVM blocks and report wear-leveling status in storage telemetry.                                                                       | D0: Data Storage; D1: Circular Buffer & Wear-Leveling Manager (Task 019)                                                                                                                       | In progress | TC-228          |
| L4-OBC-229               | High Storage Utilization Warning: Assert storage warning telemetry flag when NVM mass storage exceeds 85% capacity.                                                                              | D0: Main Computer, Data Storage; D2: `Storage_SpaceManager` (`EC-69`)                                                                                                                          | Designed    | TC-229          |
| L4-OBC-230               | Telemetry Log FIFO Rollover: Overwrite oldest unflagged telemetry logs in FIFO order at 99% capacity while preserving science images.                                                            | D0: Main Computer, Data Storage; D2: `Storage_SpaceManager` (`EC-69`)                                                                                                                          | Designed    | TC-230          |
| L4-OBC-231               | Processor Temperature Telemetry: Sample and report internal temperatures of Main Computer and Data Processor every 60 seconds.                                                                   | D0: Main Computer, Data Processor; D1: Internal Thermal ADC Readout (Task 004, Task 021)                                                                                                       | Designed    | TC-231          |
| L4-OBC-232               | Processor Voltage and Current Telemetry: Sample and report supply voltages and current draw of Main Computer and Data Processor every 60 s.                                                      | D0: Main Computer, Data Processor, Power Computer; D1: `MSG_PWR_VITALS_DATA` (`0x53`)                                                                                                          | Designed    | TC-232          |
| L4-OBC-233               | Processor Resource Utilization Telemetry: Record and report CPU load, RAM utilization, uptime, and reboot counters every 60 seconds.                                                             | D0: Main Computer, Data Processor; D1: F' `Svc::Health` & `MainComp_MemManager` (`EC-65`)                                                                                                      | Designed    | TC-233          |
| L4-OBC-234               | Ephemeris Target Forwarding: Forward updated TLEs (`0x12`) or target coordinates (`0x15`) to ADCS and request updated pass schedule (`0x07`).                                                    | D0: Main Computer, ADCS Computer; D1: `CMD_ADCS_LOAD_TLE` (`0x03`), `CMD_ADCS_SET_TARGET_LAT/LON/ALT` (`0x04`–`0x06`), `CMD_ADCS_REQ_SCHEDULE` (`0x07`) (Task 011)                             | Designed    | TC-234          |
| L4-OBC-235               | Upcoming Pass Schedule Queue: Maintain fixed-capacity queue of up to 16 upcoming target imaging passes received from ADCS (`0x43`).                                                              | D0: Main Computer; D1: Pass Execution Sequencer `PassRecord[16]` Static Queue                                                                                                                  | Designed    | TC-235          |
| L4-OBC-236               | Pass Schedule Conflict Resolution: Discard duplicate pass entries and resolve overlapping windows by higher priority or max elevation.                                                           | D0: Main Computer; D1: Pass Execution Sequencer Edge Case Handlers (Duplicate & Tie/Overlap Resolution)                                                                                        | Designed    | TC-236          |
| L4-OBC-237               | Pre-Pass Constraint Verification: Verify battery SoC >= 20%, target GSD < 90 m/pixel, and zero active critical faults prior to pass.                                                             | D0: Main Computer, Power Computer, ADCS; D1: Pass Execution Sequencer Pre-Check                                                                                                                | Designed    | TC-237          |
| L4-OBC-238               | Pre-Pass Target Preparation: Enable Payload power rail (`0x21`), command ADCS target tracking (`0x02`), and start sensor warmup (`0x30`) at lead time.                                           | D0: Main Computer, EPS, ADCS, Imager Adapter; D1: Pass Execution Sequencer Lead Phase                                                                                                          | Designed    | TC-238          |
| L4-OBC-239               | Synchronized Capture Triggering: Trigger capture (`0x31`) only after receiving both `MSG_ADCS_TARGET_ACQUIRED` (`0x42`) and `MSG_IMG_WARMUP_READY` (`0x61`).                                     | D0: Main Computer, ADCS, Imager Adapter; D1: Pass Execution Sequencer Capture Gate                                                                                                             | Designed    | TC-239          |
| L4-OBC-240               | Post-Pass Standby Return: Power down Payload rail (`0x22`) and command ADCS to Standby/Minimal Drag (`0x03`) upon `MSG_IMG_CAPTURE_COMPLETE` (`0x62`).                                           | D0: Main Computer, EPS, ADCS, Imager Adapter; D1: Pass Execution Sequencer Teardown Phase                                                                                                      | Designed    | TC-240          |
| L4-OBC-241               | Imaging Pass Fault Abort: Abort pass, cut Payload rail (`0x22`), and stop tracking (`0x08`) on warmup timeout, imager fault (`0x63`), lock timeout (`0x44`), or low battery (`0x51`).            | D0: Main Computer, EPS, ADCS, Imager Adapter; D1: Pass Execution Sequencer Abort Handler                                                                                                       | Designed    | TC-241          |
| L4-OBC-242               | Ground Pass Preemption: Immediately preempt active imaging pass if incoming Ground Station telecommand session is detected.                                                                      | D0: Main Computer, Telemetry/Command Radio, ADCS, EPS; D1: `RADIO_CARRIER_DETECT` Preemption Handler                                                                                           | Designed    | TC-242          |
| L4-OBC-243               | Monotonic Pass Timeout Evaluation: Evaluate all in-pass phase timeouts using monotonic tick counter rather than wall-clock subtraction.                                                          | D0: Main Computer; D1: Pass Execution Sequencer Monotonic Clock Guard                                                                                                                          | Designed    | TC-243          |
| L4-OBC-244               | Cyanobacteria Index Computation: Command Data Processor (`0x10`) to ingest raw multispectral frames and compute Cyanobacteria Index map.                                                         | D0: Main Computer, Data Processor (`ADR-001`); D1: `CMD_DP_START_PROCESSING` (`0x10`), `MSG_DP_PROCESSING_DONE` (`0x72`) (Task 003)                                                            | In progress | TC-244          |
| L4-OBC-245               | Raw Frame Transfer Retry: Verify checksum of each raw image block transferred from Payload and retry corrupted blocks up to 3 times.                                                             | D0: Imager Adapter, Data Processor; D2: `Processor_FrameVerifier` (`EC-75`)                                                                                                                    | Designed    | TC-245          |
| L4-OBC-246               | Image Processing Arithmetic Guard: Detect divide-by-zero or overflow during CI computation and fall back to storing raw uncompressed image.                                                      | D0: Data Processor; D2: `Processor_MathGuard` (`EC-73`)                                                                                                                                        | Designed    | TC-246          |
| L4-OBC-247               | Preemptive Priority Task Scheduling: Execute tasks using preemptive priority-based FreeRTOS scheduling.                                                                                          | D0: Main Computer; D1: FreeRTOS Kernel Configuration                                                                                                                                           | Designed    | TC-247          |
| L4-OBC-248               | Static Memory Allocation: Allocate all tasks, queues, and buffers statically at initialization with zero dynamic heap allocation in flight.                                                      | D0: Main Computer; D1: NASA F' Static Ports & Buffers (Task 001), Design Rationale #5                                                                                                          | In progress | TC-248          |
| L4-OBC-249               | Memory Utilization Protection: Suspend lowest-priority background tasks if runtime RAM utilization exceeds 95% of available memory.                                                              | D0: Main Computer; D2: `MainComp_MemManager` (`EC-65`)                                                                                                                                         | Designed    | TC-249          |
| L4-OBC-250               | Hardware Watchdog Reset: Strobe independent hardware watchdog timer during nominal execution that resets processor if execution hangs.                                                           | D0: Main Computer; D1: `F' Svc::Health` Wrapper & Triple Watchdog Architecture; D2: `MainComp_Watchdog` (`EC-66`)                                                                              | Designed    | TC-250          |
| L4-OBC-251               | Golden Image Boot Recovery: Verify primary flight image CRC at boot and boot from write-protected fallback image after 3 failed boots.                                                           | D0: Main Computer; D2: `MainComp_BootLoader` (`EC-67`)                                                                                                                                         | Designed    | TC-251          |
| L4-OBC-252               | Internal Bus Fault Recovery: Retry failed internal bus transactions up to 3 times and automatically reset local bus controller on bus-off/timeout.                                               | D0: Main Computer; D2: `MainComp_CANSupervisor` (`EC-68`), `ACDS_BusParser` (`EC-03`), `Power_Parser` (`EC-23`), Peer Review Action #4                                                         | Designed    | TC-252          |
| L4-OBC-253               | Concurrent Storage Access Serialization: Serialize concurrent NVM read/write requests via mutex locking and buffer logs in RAM if busy/faulted.                                                  | D0: Main Computer, Data Processor, Data Storage; D2: `Storage_FileLockArbiter` (`EC-70`), `Storage_BusRecovery` (`EC-72`)                                                                      | Designed    | TC-253          |
| L4-OBC-254               | Autonomous Safe Mode Entry: Autonomously transition to Safe Mode and shed non-essential loads on unrecoverable fault, bus failure, or low battery.                                               | D0: Main Computer, Power Computer; D2: `Power_SoCSupervisor` (`EC-21`)                                                                                                                         | Designed    | TC-254          |
| L4-OBC-255               | Authenticated Safe Mode Exit: Clear latched Safe Mode fault flags and return to nominal modes only upon valid Ground Station `Exit Safe Mode` (`0x03`).                                          | D0: Main Computer, Telemetry/Command Radio; D2: `Exit Safe Mode` (`0x03`)                                                                                                                      | Designed    | TC-255          |
| L4-OBC-256               | Off-Target Hardware-Mocked Unit Testing: Pass automated off-target unit/integration tests with simulated hardware and >= 80% statement coverage.                                                 | D1: GTest / F' STest SITL Harness (Task 009)                                                                                                                                                   | In progress | TC-256          |
| L4-OBC-257               | Thermal Setpoint Regulation: Evaluate component temperature telemetry every 60 s and command heater rails or thermal operational inhibits.                                                       | D0: Main Computer, EPS, Payload, Comms; D2: `Charge_ThermalCutoff` (`EC-25`), `Downlink_ThermalControl` (`EC-37`), `TruthImager_ThermalProtect` (`EC-56`)                                      | Designed    | TC-257          |
| L4-OBC-258               | Power Subsystem Watchdog Heartbeat: Transmit periodic communication heartbeat to Power Subsystem within watchdog timeout window.                                                                 | D0: Main Computer, Power Computer; D1: Watchdog Petting Sequence (Task 015)                                                                                                                    | In progress | TC-258          |
| L4-OBC-259               | Onboard Auxiliary Sensor Readout: Sample EnduroSat board-level accelerometer and magnetometer during telemetry collection.                                                                       | D0: Main Computer (EnduroSat OBC Type I Integrated Sensors)                                                                                                                                    | Planned     | TC-259          |
| L4-OBC-260               | Image Georeference Sidecar Generation: Query synchronized ECEF position and LVLH attitude from ADCS upon capture completion and record in metadata header.                                       | D0: Main Computer, ADCS Computer, Data Storage; D1: Georeference Metadata Tagging                                                                                                              | Designed    | TC-260          |
| L4-OBC-261               | Data Processor Power Gating: Keep Data Processor power rail disabled during Standby Mode, enabling only during image processing and S-Band downlink.                                             | D0: Main Computer, Power Computer, Data Processor; D1: `CMD_PWR_RAIL_ON/OFF` (`0x21`/`0x22`, Rail `0x01`)                                                                                      | Designed    | TC-261          |
| L4-OBC-262               | Data Processor Execution Timeout: Enforce maximum execution timer on Data Processor operations, aborting (`0x11`) and cutting power (`0x22`) on timeout.                                         | D0: Main Computer, Data Processor, Power Computer; D1: `CMD_DP_ABORT` (`0x11`), `CMD_PWR_RAIL_OFF` (`0x22`)                                                                                    | Designed    | TC-262          |
| L4-OBC-263               | Faulted Bus Node Isolation: Sequentially command Power Subsystem to disable non-essential subsystem rails if shared bus stays locked after 3 resets.                                             | D0: Main Computer, Power Computer; D1: `CMD_PWR_RAIL_OFF` (`0x22`); D2: `MainComp_CANSupervisor` (`EC-68`), Task 016                                                                           | Designed    | TC-263          |
| L4-OBC-264               | Non-Volatile Parameter Table Management: Store configurable thresholds, timeouts, and calibration coefficients in MRAM parameter table updatable via telecommand.                                | D0: Main Computer, Data Storage (MRAM); D1: MRAM Parameter Store                                                                                                                               | Planned     | TC-264          |
| L4-OBC-265               | Chunked Software Image Staging: Receive segmented flight software update binaries over telecommand link, assemble in staging NVM, and report missing indices.                                    | D0: Main Computer, Data Storage, Telemetry/Command Radio; D1: Software Staging Module (Task 002)                                                                                               | Planned     | TC-265          |
| L4-OBC-266               | Staged Software Signature Verification: Verify cryptographic signature and CRC of staged software image prior to install and roll back after 24 h if unconfirmed.                                | D0: Main Computer, Data Storage; D1: Bootloader Signature Verifier (Task 002); D2: `MainComp_BootLoader` (`EC-67`)                                                                             | Planned     | TC-266          |
| L4-OBC-267               | Umbilical Diagnostic Command Interface: Provide external wired serial diagnostic interface supporting real-time telemetry, command injection, and pre-launch verification.                       | D0: Main Computer; D1: EnduroSat JP2/JP14 Diagnostic UART Interface                                                                                                                            | Designed    | TC-267          |
| L4-OBC-268               | Umbilical Flight Software Flashing: Expose hardware programming lines through external umbilical to allow reflashing Main Computer and Data Processor when integrated.                           | D0: Main Computer, Data Processor; D1: External SWD / JTAG Umbilical Lines                                                                                                                     | Designed    | TC-268          |
| CON-01                   | Economic Constraint 1: Limited to already-purchased club hardware (EnduroSat OBC Type I) and budget.                                                                                             | D0/D1: EnduroSat OBC Type I Hardware Selection                                                                                                                                                 | Designed    | TC-301          |
| CON-02                   | Economic Constraint 2: Use open-source tooling (NASA F', FreeRTOS, GCC, Python, SQLite) and no proprietary software.                                                                             | D1: Build-vs-Reuse Table & Open-Source Technology Stack                                                                                                                                        | Designed    | TC-302          |
| CON-03                   | Professional Constraint 1: Undergo Preliminary Design Review (PDR) by aerospace industry professionals.                                                                                          | D0/D1/D2: Complete Design Baseline, ADRs 001–004, FMEA Risk Matrix, and Traceability Matrix                                                                                                    | In progress | TC-303          |
| CON-04                   | Professional Constraint 2: Actions and work reflect public opinion of University of Cincinnati and CubeCats.                                                                                     | D1/D2: Validated UHF Beacon (`L4-OBC-203`) & Rate-Limited Amateur Digipeater (`L4-OBC-207`–`208`)                                                                                              | Designed    | TC-304          |
| CON-05                   | Professional Constraint 3: Follow established aerospace software engineering practices (requirements, Git PRs, testing, docs, verification).                                                     | D1/D2: Stable L0–L4 IDs, Git PR Policy, GTest/F' SITL Suite (`L4-OBC-256`)                                                                                                                     | In progress | TC-305          |
| CON-06                   | Legal Constraint 1: Comply with all US regulations relating to export control (ITAR/EAR) and research security (`L1-PRJ-021`).                                                                   | D1/D2: Public-Domain ASCON-AEAD128 Cipher & Write-Protected NVM Key Isolation (`L4-OBC-188`)                                                                                                   | Designed    | TC-306          |
| CON-07                   | Legal Constraint 2: Comply with all US regulations for utilization of radio frequencies (FCC) and remote sensing (NOAA) (`L1-PRJ-019`, `L1-PRJ-020`).                                            | D1/D2: Post-Deployment Inhibit Timers (`L4-OBC-213`), `Enter RF Inhibit` (`0x07`, `L3-OBC-171`), GSD Check (`L4-OBC-237`)                                                                      | Designed    | TC-307          |
| CON-08                   | Security Constraint 1: Encrypt downlink payload data and non-amateur commands (`L2-MIS-079`, `L3-OBC-129`, `L4-OBC-185`).                                                                        | D1/D2: ASCON-AEAD128 Encryption on Commands (`0x00`–`0x01`, `0x03`–`0x16`) and Downlinks (`DL-05`, `DL-06`, `DL-10`, `DL-11`)                                                                  | In progress | TC-308          |
| CON-09                   | Security Constraint 2: Require additional validation for critical spacecraft commands before execution (`L4-OBC-193`).                                                                           | D1/D2: Critical Command Two-Step Confirmation Guard (`L4-OBC-193`) & Ground-Verified Image Purge (`L4-OBC-225`)                                                                                | Designed    | TC-309          |
| CON-10                   | Security Constraint 3: Isolate faults within individual subsystems so one failure cannot compromise the OBC (`L3-OBC-160`, `L4-OBC-263`).                                                        | D0: `ADR-004` EPS-to-Radio Failover; D1/D2: CAN 3x Reset (`L4-OBC-252`), EPS Node Isolation (`L4-OBC-263`), Dynamic UART Gating                                                                | Designed    | TC-310          |

---

## 4. Project Tasks and Timeline

### 4.1 Team Assignment Summary

| Team Member            | Subsystem / Domain Focus                                                      | Total Tasks Assigned |
| :--------------------- | :---------------------------------------------------------------------------- | :------------------: |
| **Caden O'Leary**      | Power Subsystem, Watchdog Petting, Ground Station Packet Decoding             |          6           |
| **Elmoataz Abdellah**  | ADCS Subsystem, Comms & Security (ASCON), SITL Environment, Ground Station DB |          8           |
| **Matthew Goldsberry** | Main Computer Queues, Data Processor CI Algorithms, IPC & Latency Validation  |          5           |
| **Seunghun Lee**       | Reprogrammability, Imager Adapter, Data Storage & Wear-Leveling               |          6           |
| **Kristen Griessman**  | Ground Station API Schemas, End-to-End Pipeline Validation                    |          2           |
| **Total Tasks**        | **Master Task Allocation**                                                    |     **27 Tasks**     |

### 4.2 Master Task Table

| Task ID      | Description                                                                                                                      | Subsystem / Component           | Assignee           | Status  |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------- | :------------------------------ | :----------------- | :-----: |
| **Task 001** | Design static memory buffer allocation scheme for `pyld_data` and `imgr_data` queues on Main Computer.                           | Main Computer                   | Matthew Goldsberry | Pending |
| **Task 002** | Integrate On-Orbit Flight Software Reprogrammability if Main Computer operations corrupt.                                        | Main Computer / Bootloader      | Seunghun Lee       | Pending |
| **Task 003** | Develop core `active_task` chlorophyll index computation algorithm for Data Processor module.                                    | Data Processor                  | Matthew Goldsberry | Pending |
| **Task 004** | Document API contract and error handling responses for passing `health_status` from Data Processor to Main Computer.             | Data Processor / Main Computer  | Matthew Goldsberry | Pending |
| **Task 005** | Validate inter-component CAN bus communication latency between Data Processor and Main Computer.                                 | Main Computer / Data Processor  | Matthew Goldsberry | Pending |
| **Task 006** | Research I2C mutex locks needed for ADCS Computer to prevent bus collisions during attitude sensor reads.                        | ADCS Subsystem                  | Elmoataz Abdellah  | Pending |
| **Task 007** | Specify exact 12-byte packet structure for sending `adcs_data` (including `pos_x`, `pos_y`, `pos_z`) from ADCS to Main Computer. | ADCS / Main Computer            | Elmoataz Abdellah  | Pending |
| **Task 008** | Simulate development environment setting to run isolated unit tests on Main Computer communication with subsystems.              | Test / SITL Environment         | Elmoataz Abdellah  | Pending |
| **Task 009** | Develop F Prime `Svc::TlmChan` configuration to channelize `vel_x`, `vel_y`, and `vel_z` attributes in ADCS Computer.            | ADCS Subsystem / F Prime        | Elmoataz Abdellah  | Pending |
| **Task 010** | Refine fault handling logic for ADCS Computer to correctly flag sensor dropouts without triggering full system reset.            | ADCS Subsystem / FDIR           | Elmoataz Abdellah  | Pending |
| **Task 011** | Test command ingestion pipeline routing `goal_pos_y` and `goal_pos_z` targets from Main Computer to ADCS Computer.               | ADCS / Main Computer            | Elmoataz Abdellah  | Pending |
| **Task 012** | Investigate SPI polling rate required for Main Computer to accurately read Power Computer `charge_percentage` and `voltage`.     | Power Subsystem / Main Computer | Caden O'Leary      | Pending |
| **Task 013** | Design `time_to_empty` estimation algorithm to run iteratively on Power Computer.                                                | Power Subsystem                 | Caden O'Leary      | Pending |
| **Task 014** | Document state transitions and recovery steps for `faults` attribute within Power Computer module.                               | Power Subsystem / FDIR          | Caden O'Leary      | Pending |
| **Task 015** | Develop hardware watchdog petting sequence between Power Computer and Main Computer `health_status` buffer.                      | Power Subsystem / Watchdog      | Caden O'Leary      | Pending |
| **Task 016** | Validate power subsystem fault isolation logic, ensuring Power Computer properly updates `time_stamp` during voltage spikes.     | Power Subsystem / FDIR          | Caden O'Leary      | Pending |
| **Task 017** | Research maximum SPI bus throughput for writing `truth_imgr_data` from Imager Adapter to Main Computer.                          | Imager Adapter                  | Seunghun Lee       | Pending |
| **Task 018** | Specify byte alignment and frame dimensions for `multi_imgr_data` frames outputted by Imager Adapter.                            | Imager Adapter                  | Seunghun Lee       | Pending |
| **Task 019** | Design circular buffer mechanism to accurately track `packets_processed` inside Data Storage module.                             | Data Storage                    | Seunghun Lee       | Pending |
| **Task 020** | Develop file chunking and `active_mode` flagging logic for Data Storage component to prepare files for downlink.                 | Data Storage / Downlink         | Seunghun Lee       | Pending |
| **Task 021** | Test `temp` and `health_status` reporting mechanisms of Data Storage unit under simulated high-I/O read/write loads.             | Data Storage                    | Seunghun Lee       | Pending |
| **Task 022** | Obtain required SQLite ORM libraries and setup ground station database to receive `pwr_data` telemetry from Main Computer.       | Ground Station                  | Elmoataz Abdellah  | Pending |
| **Task 023** | Specify JSON schemas for Ground Station API matching `adcs_data` and `imgr_data` structures buffered on Main Computer.           | Ground Station                  | Kristen Griessman  | Pending |
| **Task 024** | Ensure security through Encryption, Decryption, and Authentication of packets by Main Computer to/from Ground Station.           | Comms Security (ASCON-128)      | Elmoataz Abdellah  | Pending |
| **Task 025** | Refine Ground Station packet decoding logic to handle fragmented `pyld_data` transmissions stored in Data Storage module.        | Ground Station                  | Caden O'Leary      | Pending |
| **Task 026** | Validate end-to-end data pipeline from Main Computer buffer to Ground Station database during simulated pass execution.          | End-to-End Mission Pipeline     | Kristen Griessman  | Pending |
| **Task 027** | Test inter-process communication serialization between Main Computer and Data Processor modules under max telemetry load.        | Main Computer / Data Processor  | Matthew Goldsberry | Pending |

### 4.3 Milestone Schedule & Project Timeline

- **September 2026 (Phase 1 — Project Inception & Team Contract):** Team contract finalized, preliminary constraints established, and project scope defined with UC CubeCats and Faculty Advisor Dr. Hawkins.
- **October 2026 (Phase 2 — System Architecture & Design D0/D1/D2):** High-level avionics architecture (D0), pass sequencing state machines (D1), and component edge case tables (D2) developed and peer-reviewed.
- **November 2026 (Phase 3 — Requirements Baseline, Test Plan & Midterm Review):** Requirements Document (v1.0), unified Technical Specification, Test Plan with 182 test cases, and Presentation Deck presented to Faculty Advisor.
- **December 2026 (Phase 4 — Preliminary Design Review [PDR]):** Formal PDR submission, SITL environment stand-up, and CI/CD test automation framework deployment.
- **January – February 2027 (Phase 5 — Flight Software Core Implementation):** Implementation of FreeRTOS tasks, NASA F' components (`Svc::CmdDispatcher`, `Svc::TlmChan`), ASCON-AEAD128 encryption drivers, and CAN/SPI HAL drivers.
- **March 2027 (Phase 6 — Subsystem Integration & Critical Design Review [CDR]):** Integration of RP2350 Data Processor, Cyanobacteria Index math pipeline, non-volatile MRAM/Flash storage manager, and Ground Station SQLite/React console.
- **April 2027 (Phase 7 — Hardware-in-the-Loop [HITL] Verification & Final Delivery):** End-to-end mission pass validation on physical EnduroSat OBC Type I flight board, thermal-vacuum trial verification, final report defense, and delivery to UC CubeCats.

---

## 5. ABET Concerns Essay

### 5.1 Overview

The design and implementation of satellite flight software operating in the space environment requires careful consideration of real-world constraints spanning economic, professional, legal, cybersecurity, societal, and public safety domains. As part of ABET engineering accreditation, this essay analyzes the major constraints governing the HABSat-1 On-Board Computer project.

### 5.2 Economic Constraints (`CON-01`)

Due to the financial boundaries of student-run collegiate space organizations, the senior design team operated under a strict capital expenditure limit. Rather than procuring expensive commercial radiation-hardened flight computers (such as BAE RAD750 architectures exceeding tens of thousands of dollars), the project leveraged hardware already owned and provided by the UC CubeCats organization. Specifically, the software was designed for the space-qualified EnduroSat OBC Type I (STM32F407VG) board paired with an ultra-low-cost secondary RP2350 microcontroller. This strategy kept net hardware expenses at $0.00 while providing full flight heritage and space environmental qualification.

### 5.3 Professional Engineering Standards & Tooling (`CON-02`, `CON-03`, `CON-05`)

To ensure long-term reproducibility and maintainability across academic cohorts, the project ruled out commercial, proprietary toolchains (such as Keil MDK Pro, VxWorks, or proprietary RTOS engines) in favor of vetted open-source technologies: FreeRTOS (MIT License), NASA F Prime (Apache 2.0), GNU ARM Embedded Toolchains, CMake, GoogleTest, and Python 3. Furthermore, flight software development strictly followed aerospace engineering standards:

- **Traceable Requirements:** A hierarchical requirement structure (`L0`–`L4`) with permanent stable identifiers and verification methodologies (Analysis, Demonstration, Inspection, Test).
- **Version Control & Quality Assurance:** Git-based branch protection requiring automated CI unit test execution (minimum 80% statement coverage target) and peer code reviews before merging into the production branch.
- **Preliminary Design Review (PDR):** Review by aerospace industry professionals and faculty advisors to validate system feasibility and fault tolerance prior to on-orbit deployment.

### 5.4 Legal, Regulatory, and Export Control Compliance (`CON-06`, `CON-07`)

Operating an orbital spacecraft requires compliance with federal and international regulatory frameworks:

- **Export Regulations (ITAR & EAR):** Software development must avoid the unauthorized dissemination of defense-restricted technical data. Cryptographic primitives utilize the publicly vetted NIST lightweight standard (ASCON-AEAD128, CC0 public domain), and flight cryptographic keys are isolated in write-protected hardware memory and strictly excluded from public version control repositories (`CON-06`).
- **FCC Spectrum Utilization:** CubeSat radio transmissions are legally constrained to authorized amateur satellite frequency bands. Federal regulations mandate a minimum 45-minute RF silence hold post-dispenser ejection before the spacecraft can initiate radio transmissions (`CON-07`, `L2-MIS-072`). In addition, the flight software includes a ground-commanded emergency RF inhibit kill-switch (`0x07`) to immediately cease emissions if interference is detected.
- **NOAA Remote Sensing Regulations:** Commercial and academic orbital earth observation requires adherence to remote sensing licensing agreements. The OBC flight software actively verifies spacecraft orbital ephemeris to ensure imaging passes occur only over authorized geographical coordinates (Lake Erie basin) and adhere to resolution restrictions (`CON-07`, `L1-PRJ-020`).

### 5.5 Security & Cryptography Concerns (`CON-08`, `CON-09`)

Unauthenticated or unencrypted command uplinks expose the satellite to hostile signal interception, replay attacks, or unauthorized ground command injection. To protect spacecraft integrity:

- **Authenticated Encryption:** All non-amateur telecommands require ASCON-AEAD128 encryption with 128-bit MAC tags and 32-bit monotonic replay counters (`CON-08`). Commands with invalid tags or duplicate counters are discarded immediately.
- **Two-Step Critical Command Validation:** Destructive or high-risk operations—such as processor reboot (`0x06`), subsystem power cycling (`0x05`), RF inhibit (`0x07`), Emergency Mode entry (`0x09`), and non-volatile image purging (`0x14`)—require an explicit two-step confirmation token (`CON-09`) to prevent catastrophic accidental execution.

### 5.6 Environmental, Health, and Societal Impact

Harmful Algal Blooms in Lake Erie pose severe risks to public drinking water safety (as demonstrated during the 2014 Toledo water crisis, which left over 400,000 residents without potable water) and cause substantial ecological damage to aquatic life. By delivering affordable, high-resolution remote sensing data and automated Chlorophyll Index mapping directly to researchers, HABSat-1 provides an early-warning monitoring system that directly benefits public health, environmental conservation, and municipal water management.

### 5.7 Fault Isolation and Operational Safety (`CON-10`)

In space systems, hardware faults and radiation-induced Single-Event Upsets (SEUs) are inevitable. To ensure mission survival:

- **Bus Node Isolation:** The flight software employs isolated CAN 2.0B interfaces with independent hardware transceivers, preventing a single failed sensor from locking the central communications bus.
- **Hardware Watchdogs & MRAM Persistence:** Independent hardware watchdog timers on both the Main Computer and Power Computer monitor system health. If an execution hang occurs, the system deterministically resets and reconstructs mission state from radiation-tolerant SPI MRAM without ground intervention.
- **Deployable Safety:** Deployment mechanisms enforce a strict 30-minute post-ejection inhibit timer (`L2-MIS-071`), hardware PWM current clamping (capped at 2.5 A), and debounced microswitch feedback to prevent battery depletion or structural damage during initial orbital release.

---

## 6. PPT Slideshow

### 6.1 Presentations

The slide presentations, run sheet, and advisor feedback records documenting our mid-project design defense are archived directly within the repository:

- [Draft Presentation Deck (PowerPoint .pptx)](Presentation/Draft_Deck.pptx)
- [Draft Presentation Deck (PDF)](Presentation/Draft_Deck.pdf)
- [Final OnBoardCats Presentation Deck (PDF)](Presentation/OnBoardCats_Presentation_Final.pdf)
- [Presentation Run Sheet & Speaker Schedule](Presentation/Run_Sheet.md)
- [Advisor Feedback Log & Changes](Presentation/Advisor_Feedback.md)

### 6.2 Presentation Run Sheet Summary

|  Slide #  | Content / Topic                     | Designated Speaker | Planned Duration | Rehearsal Duration | Hand-off Line                                             |
| :-------: | :---------------------------------- | :----------------- | :--------------: | :----------------: | :-------------------------------------------------------- |
|   **1**   | Title & Project Introduction        | Matthew Goldsberry |      15 sec      |       12 sec       | _"Now let's fully introduce our team."_                   |
|   **2**   | Team Introductions & Roles          | Full Team          |      15 sec      |       12 sec       | _"Now a general overview of our project."_                |
|   **3**   | Mission Background & Abstract       | Caden O'Leary      |      45 sec      |       50 sec       | _"Let's take a look at our user stories."_                |
|   **4**   | Stakeholders & User Stories         | Caden O'Leary      |      45 sec      |       40 sec       | _"Next Matt will discuss our design diagram."_            |
|   **5**   | D0 Architecture & Subsystem Buses   | Matthew Goldsberry |   1 min 15 sec   |    1 min 30 sec    | _"Now onto Seunghun with our project constraints."_       |
|   **6**   | Project Constraints & Trade Studies | Seunghun Lee       |   1 min 15 sec   |    1 min 10 sec    | _"Let's take a look at our project progress."_            |
|   **7**   | Current Progress & Software Stack   | Elmoataz Abdellah  |      45 sec      |       42 sec       | _"Next up is our expected accomplishments."_              |
|   **8**   | Expected Accomplishments & Testing  | Elmoataz Abdellah  |      45 sec      |       47 sec       | _"Kristen will now discuss our division of work."_        |
|   **9**   | Division of Work & Task Allocation  | Kristen Griessman  |      45 sec      |       40 sec       | _"Finally, let's take a look at our expected demo."_      |
|  **10**   | Planned Demonstration & Q&A         | Kristen Griessman  |      45 sec      |       38 sec       | _"Now does anyone have any questions about our project?"_ |
| **Total** | **Full Deck Presentation**          | **5 Speakers**     | **7 min 30 sec** |  **7 min 21 sec**  | —                                                         |

---

## 7. Self-Assessment Essays

### 7.1 Elmoataz Abdellah — Self-Assessment Essay

Since the beginning of this semester, we have advanced such a long way through the Cube Cats club progress towards the HabSAT-1 mission and the development is seeming even more promising. I know that there is still a very steep deep learning I’m going to go through. But for myself, I have expanded my hardware knowledge exponentially this semester way more than any other semester. Documenting skills are still up to date and I gained a lot of confidence in their professionalism and most importantly, usefulness for the entire team.

I’m very proud of my ability to effectively deep research into a subject for a personalized and thorough decision for the project. This skill is only being barely tested this semester but for the next upcoming months, this skill will definitely be put to the test. The preperation documenations should help a lot with that. There are a lot of concerns regarding the development of the OBC, but I was informed that these concerns have been accounted for by the combination of OS and Framework choice we’ve made. My current plan now is to do some deep personal research into F-Prime running on FreeRTOS.

Heading into Spring 2027, I will be taking care of the quality assurance of our final product. This will require me to always stay on task with the development process and be attentive to the risk choices and their possible overhead that comes with. QA subteam design direction towards success is to be attentive and audit critical algorithm choices.

### 7.2 Matthew Goldsberry — Self-Assessment Essay

This semester I served as the OBC Team Lead for HABSat-1. My main job was coordinating both our Senior Design group and the broader CubeCats OBC team so we stayed on track for course deliverables and the overall mission timeline. On the technical side, I shared ownership of the HABSat-1 system architecture and the club-level documentation, including the operational modes and the `L2` to `L4` requirements. Within senior design, I contributed to our deliverables and took the lead on the requirements and the command API contracts.

My biggest area of growth was learning how to design flight software for hard real-time, resource-constrained systems and how to lead a team through a large-scale software project. On LEOPARDSat-1, two of the common grievances were the monolithic state machine growing hard to maintain and hardware-only testing slowing down development. Carrying those lessons over from the previous project helped guide our processes and designs away from the problems we ran into with LEOPARDSat-1. I also got a lot of time to work on my systems engineering capabilities, documenting the requirements for components across the entirety of the HABSat-1 project.

The decision I am most proud of is moving the image processing to a dedicated Data Processor. Before the split, high-bandwidth payload work risked saturating the Main Computer chip, which also runs the command handling and health monitoring. Isolating that load helps protect the most critical flight functions and gives a clear division of responsibilities.

Something I would do differently is place a stronger emphasis on getting open questions answered sooner. While some of these were out of our control because of blockers from other teams, pending questions left a lot of specific decisions in limbo for a large part of the semester, and some are still to be determined, which made it difficult to fully flesh out designs.

Heading into Spring 2027, the part I am still least certain about is the power draw of the Data Processor under peak load. Our requirements set a 2.50 W baseline target for the whole OBC during active image processing (`L3-OBC-158`), but the final number is still TBD and we have not yet measured the Data Processor running the Chlorophyll Index calculation or loading images into the downlink on real hardware. Because of that, my first priorities are tied to the Data Processor, the static buffer scheme for the `pyld_data` and `imgr_data` queues (Task 001), the Chlorophyll Index algorithm (Task 003), the health API and CAN latency validation (Tasks 004 and 005), and IPC load testing (Task 027). Beyond my own tasks, my goal as lead is to carry the team from design into working prototypes with at least 80% off-target unit test coverage, so future CubeCats members inherit a codebase that is easy to learn.

### 7.3 Caden O'Leary — Self-Assessment Essay

This semester pushed me well outside my comfort zone.
Coming into senior design with co-op experience in industrial automation, web dashboards, REST APIs, and SQL databases, I have not worked with anything in the aerospace industry.
Serving as OBC Documentation Owner forced me to learn how to structure `L0`–`L4` requirements with immutable IDs, write testable aerospace `"shall"`/`"should"` specifications, maintain consistent D0/D1/D2 Draw.io architecture diagrams, and reason about static memory allocation, bus contention, and Fault Detection, Isolation, and Recovery (FDIR).
Recording minutes across nearly every team and advisor meeting also sharpened my ability to distill technical debates into concrete action items and keep a five-person engineering team aligned across 14 weeks.

Looking back, the technical decision I am most proud of is our choice to adopt **FreeRTOS and the NASA F' (F Prime) framework** over a legacy monolithic state machine.
Learning from CubeCats' previous LEOPARDSat-1 mission, where a monolithic state machine created a steep onboarding curve and maintenance bottleneck, moving to preemptive priority-based scheduling and F''s static, component-driven ports gives HABSat-1 deterministic fault preemption and a clean structure future club members can inherit.
The one decision I would make differently is **starting hands-on STM32, FreeRTOS, and F' bring-up earlier in the Fall** rather than deferring all coding to Spring 2027.
Even a small proof-of-concept blinking/CAN-loopback prototype on an STM32 development board would have surface-tested our timing and memory assumptions much earlier.

Heading into Spring 2027, the least certain part of our design is the **Imager-to-Data-Processor high-speed UART transfer and buffer overflow handling during burst captures**.
While our D1/D2 specifications define a 3.0 Mbps DMA UART stream with 3x checksum retries and line-sync recovery between the Imager Adapter and the RP2350 Data Processor, we have not yet benchmarked burst frame rates against the RP2350's 520 KB SRAM buffer under simultaneous SPI flash writes or S-Band streaming.
As Dr. Hawkins noted during our November 19 review, ensuring that burst image ingestion cannot overflow buffers or silently drop frames will be one of our highest-priority risks to prototype and stress-test early in the Spring semester.

### 7.4 Seunghun Lee — Self-Assessment Essay

This semester, I worked as the OBC Developer / Architect for HABSat-1. My main responsibility was to review how the flight software communicates with the hardware, especially how image data reaches storage. During the D2 review, one of my tasks was to show the MRAM block and its bus connection in the storage diagram. At first, this seemed like a small correction. When I tried to follow the connection from the computer to the memory, I understood why it mattered. From this work, I learned to read a design diagram from the point of view of the person who will use it for implementation.

I also worked on the prototype schematic in KiCad and ran the electrical rules check. For the communication test, I used Docker to simulate the connection between the ground support equipment and the OBC. I sent a UART command and checked the container logs to confirm that the receiving side got it. This was the part I was most satisfied with because I could follow one command from one side to the other. Looking back, I would have started testing the storage path during the fall as well.

Going into Spring 2027, my main question is how much image data can build up while a write to storage is still in progress. I plan to measure the SPI write rate and compare it with the rate at which image frames arrive. With those measurements, I can decide how large the circular buffer needs to be and test what happens when it fills.

### 7.5 Kristen Griessman — Self-Assessment Essay

I initially joined this team to handle security for the satellite and have also assumed responsibility of the payload subsystem. My biggest contribution for this semester was to determine how the satellite would handle encrypting and decrypting radio signals between itself and the ground station.

I've learnt a lot about the project design phase. This is the biggest and most complex project I've worked on to date, it was a great experience learning how to design something with so many factors to consider.

My main regret from this past semester is that I wasn't able to devote more time to the project due to class load. I'm hoping that over Winter break I can contribute a lot more and that this coming Spring semester will allow for more time with the project as I will have fewer classes. I'm really looking forward to finally diving into the coding portion of this project now that the design phase is about wrapped up.

---

## 8. Professional Biographies

### 8.1 [Matthew Goldsberry](Bios/MatthewGoldsberry.md)

- **Degree / Major:** BS/MS Computer Science, University of Cincinnati (Expected May 2027)
- **Contact:** [goldsbme@mail.uc.edu](mailto:goldsbme@mail.uc.edu) | [LinkedIn](https://www.linkedin.com/in/matthew-goldsberry/) | [GitHub](https://github.com/MatthewGoldsberry) | [Portfolio](https://matthewgoldsberry.github.io/)
- **Biography:** Matthew builds software across the embedded, backend, and agentic stack, specializing in autonomous systems designed to run unattended. He serves as the On-Board Computer Team Lead for UC CubeCats, leading avionics and flight software development for HABSat-1. Previously, he developed embedded C sensor drivers and ground station telemetry ingestion systems for LEOPARDSat-1. His research in the CincyNLP laboratory focuses on steering multimodal large language models.
- **Co-op Work Experience:**
  - _Platform Services Intern, Tenet3 (May 2026 – Present):_ Designed and deployed agentic microservices on Temporal for enterprise SaaS infrastructure using Python and Pydantic AI.
  - _Advanced Capabilities Intern, Tenet3 (Apr 2025 – Apr 2026):_ Implemented high-performance data conversion parsers reducing file-size overhead from hours to seconds; maintained container orchestration tooling using Podman and GitLab CI/CD.
  - _Quality Engineering Intern, Tenet3 (Apr 2024 – Aug 2024):_ Automated end-to-end regression testing suites using Selenium and Python.
  - _Team Lead, Discovery Lab Global (Aug 2023 – Dec 2023):_ Led a team training reinforcement learning agents for Atari environments and presented research at the Ohio Defense & Aerospace Forum.
- **Technical Skills:** C/C++, Python, FreeRTOS, Embedded Systems, Linux, Docker, Podman, Temporal, Git, CI/CD.

### 8.2 [Caden O'Leary](Bios/CadenOLeary.md)

- **Degree / Major:** BS Computer Science, Minor in IT, Cyber Operations Certification, University of Cincinnati
- **Contact:** [olearycb@mail.uc.edu](mailto:olearycb@mail.uc.edu) | (937) 242-8875
- **Biography:** Caden specializes in real-time data acquisition, API architectures, databases, industrial automation, and process optimization. On HABSat-1, he serves as Documentation Owner, managing design specifications, system contracts, and the power/watchdog software interfaces.
- **Co-op Work Experience:**
  - _Software Engineering Co-op, Cincinnati Incorporated (Aug 2025 – Dec 2025; May 2026 – Aug 2026):_ Developed real-time industrial machine telemetry dashboards using React, Vite, and FastAPI; built local Retrieval-Augmented Generation (RAG) AI assistants for industrial press brakes; implemented smart-card SSO authentication.
  - _Software Developer Intern, Innovative Plastic Molders (May 2024 – Aug 2024; Jan 2025 – May 2025):_ Engineered custom data extraction software and RESTful APIs connecting injection molding machinery to centralized SQL databases, improving Overall Equipment Effectiveness (OEE) by 15%.
  - _Engineering Intern, The Superior Group (Aug 2023 – Dec 2023):_ Designed Power Query database systems to optimize feeder schedules, conducted voltage drop and thermal calculations, and verified NEC code compliance.
- **Technical Skills:** Python, C++, SQL, FastAPI, React, Vite, REST APIs, Industrial Automation, Cybersecurity.

### 8.3 [Elmoataz Abdellah](Bios/Elmoataz.md)

- **Degree / Major:** BS Computer Science, University of Cincinnati (5th Year Senior)
- **Contact:** [abdellea@mail.uc.edu](mailto:abdellea@mail.uc.edu) | [LinkedIn](https://www.linkedin.com/in/elmoataz-abdellah-468412233/) | [GitHub](https://github.com/mezosauce) | [Portfolio](https://mezofolio-git-main-elmoatazs-projects.vercel.app/)
- **Biography:** Elmoataz has strong interests in full-stack software development, DevOps CI/CD pipelines, machine learning, and data analytics. On the HABSat-1 mission, he leads QA and testing, Software-in-the-Loop (SITL) simulation harnesses, ASCON-128 cryptographic implementation, and the Ground Station SQLite database.
- **Co-op & Technical Experience:**
  - _Webmaster, IEEE MakeUC (Apr 2026 – Present):_ Designed and maintained front-end and back-end web infrastructure for the MakeUC international hackathon using React, SQL, Keystone, Prisma, and CircleCI; managed automated Discord integration bots.
  - _Communications Team Lead, UC CubeCats:_ Previously led the communications team for CubeCats, coordinating transceiver selection and antenna RF link modeling before transitioning into OBC and Ground Station integration.
- **Technical Skills:** React, SQL, TypeScript, Python, C++, Docker, CircleCI, ASCON Cryptography, SITL Simulation.

### 8.4 [Seunghun "Ethan" Lee](Bios/EthanLee.md)

- **Degree / Major:** BS/MS Computer Science (Accelerated Program), University of Cincinnati
- **Contact:** [lee7su@mail.uc.edu](mailto:lee7su@mail.uc.edu) | +1 (513) 223-2418 | [LinkedIn](https://linkedin.com/in/seunghunethanlee) | [GitHub](https://github.com/shsm0520)
- **Biography:** Ethan focuses on backend systems, Linux infrastructure, DevOps, network security, and systems-level embedded development. Within the HABSat-1 team, he acts as Software Architect, designing the dual-processor interface, SPI MRAM/Flash storage driver, and inflight reprogramming bootloader.
- **Co-op Work Experience:**
  - _Cross-Platform Mobile Developer, Gloton.co (Jun 2025 – Aug 2025):_ Developed commercial full-stack React Native mobile applications, implemented real-time low-latency audio pitch detection algorithms, and managed CI/CD pipelines.
  - _Research Assistant, University of Cincinnati (Jan 2025 – May 2025):_ Developed automated computer vision pipelines with Python and OpenCV and built REST APIs for research data ingestion.
  - _Network Security Specialist, POSCO FUTURE M (Nov 2022 – May 2024):_ Managed enterprise security infrastructure including next-generation firewalls, WAFs, and SIEM platforms; engineered an automated IP blocking system that slashed incident response time from 30 minutes to 10 seconds.
  - _Sergeant / Satellite Operations Specialist, Republic of Korea Army (Oct 2020 – Apr 2022):_ Operated tactical satellite communications stations and secure military intranets; engineered Visual Basic automation tools to enhance operational efficiency.
- **Technical Skills:** C/C++, Python, Linux, Network Security, FreeRTOS, OpenCV, Node.js, Satellite Comms, Git.

### 8.5 [Kristen Griessman](Bios/KristenGriessman.md)

- **Degree / Major:** BS Cybersecurity Engineering, University of Cincinnati
- **Contact:** [griesska@mail.uc.edu](mailto:griesska@mail.uc.edu) | [GitHub](https://github.com/KristenAG)
- **Biography:** Kristen is a Cybersecurity Engineering senior passionate about embedded systems security, firmware verification, and defensive software architectures. She serves as the Security Owner for the HABSat-1 OBC project, overseeing ASCON-AEAD128 cipher integration, replay defense counters, telecommand validation, and Ground Station API schemas.
- **Co-op Work Experience:**
  - _IT / Security Co-op, Danis Construction Company:_ Monitored enterprise endpoint security compliance, managed hardware decommission, administered Microsoft Intune and Configuration Manager policies, and wrote automated PowerShell maintenance scripts.
- **Technical Skills:** Embedded Security, PowerShell, C/C++, Haskell, Network Defense, Intune, API Schema Validation.

---

## 9. Budget, meaning expenses to date or a statement that there have been none, plus the value and source of donated items

### 9.1 Statement of Expenses to Date

**To date, there have been NO out-of-pocket expenses ($0.00) incurred directly by the Senior Design student team.**

All computational development tools, compilers, real-time operating system kernels, flight software frameworks, and software libraries utilized for this project are open-source and free of licensing costs, in full compliance with project constraint `CON-02`.

### 9.2 Donated Items, Club Hardware, and Facilities

In accordance with project constraint `CON-01`, the senior design project operates in close collaboration with the University of Cincinnati CubeCats student organization and the Department of Electrical Engineering and Computer Science. All hardware platforms, laboratory facilities, and test instruments were donated, loaned, or previously procured:

| Item / Resource Description                                                                                        | Source / Donor Organization              | Purpose / Subsystem Application                                        |      Estimated Commercial Value       |
| :----------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :--------------------------------------------------------------------- | :-----------------------------------: |
| **EnduroSat OBC Type I Board**<br>(STM32F407VG ARM Cortex-M4, PC/104 space-qualified flight computer)              | UC CubeCats Student Satellite Club       | Primary Main Flight Computer platform for HABSat-1                     |              ~$4,500.00               |
| **RP2350 Microcontroller Development Hardware**<br>(Dual Cortex-M33 / 520 KB SRAM evaluation boards)               | UC CubeCats / Lab Inventory              | Dedicated Data Processor for CI computation and S-Band offloading      |                ~$30.00                |
| **CubeCats Cleanroom & Avionics Lab Access**<br>(ESD-safe benches, soldering stations, test equipment)             | University of Cincinnati CEAS / CubeCats | Avionics integration, hardware-in-the-loop (HITL) bench testing        |         ~$1,500.00 / semester         |
| **Oscilloscopes & Digital Logic Analyzers**<br>(Keysight & Saleae logic analyzers, multimeters, DC power supplies) | UC EECS Department Laboratories          | CAN, SPI, and UART signal integrity validation and timing verification |              ~$3,000.00               |
| **NASA F' (F Prime) Framework & FreeRTOS Kernel**                                                                  | NASA JPL / Open-Source Community         | Component-based flight software architecture and RTOS scheduler        | $0.00 (Open Source, Apache 2.0 / MIT) |
| **ASCON-AEAD128 Cryptographic Library**                                                                            | NIST / Open-Source Community             | Lightweight authenticated encryption for uplink telecommands           |      $0.00 (Public Domain, CC0)       |
| **Total Estimated Value of Donated Resources**                                                                     | —                                        | —                                                                      |            **~$9,030.00**             |

### 9.3 Future Projected Expenditures

No direct student expenditures are anticipated for the remainder of the senior design project lifecycle. Any secondary interface cables, breakout test boards, or flight harness materials will be funded directly from the established UC CubeCats mission budget.

---

## 10. Appendix, with references, repository links, meeting notes, and evidence of 45 hours of effort per member

### 10.1 References

1. **CubeSat Design Specification (CDS) Rev. 14.1**, The CubeSat Program, Cal Poly SLO.
2. **NASA Jet Propulsion Laboratory**, _F' (F Prime) Component-Based Flight Software Framework Documentation_, [https://fprime.jpl.nasa.gov](https://fprime.jpl.nasa.gov).
3. **FreeRTOS Real-Time Kernel**, _FreeRTOS Reference Manual_, Amazon Web Services / MIT License, [https://www.freertos.org](https://www.freertos.org).
4. **National Institute of Standards and Technology (NIST)**, _ASCON Lightweight Cryptography Standard (NIST SP 800-232)_.
5. **National Oceanic and Atmospheric Administration (NOAA)**, _Chlorophyll Index (CI) Algorithm Theoretical Basis Document for Satellite Remote Sensing of Harmful Algal Blooms_.
6. **EnduroSat**, _On-Board Computer (OBC) Type I Technical Product Datasheet and Reference Manual_, EnduroSat AD.
7. **Raspberry Pi Ltd.**, _RP2350 Microcontroller Datasheet & Technical Reference Manual_.

### 10.2 Repository and Documentation Links

- **Primary Git Source Repository:** [https://github.com/mezosauce/CubeCatsSeniorDesign](https://github.com/mezosauce/CubeCatsSeniorDesign)
- **Official Design Notebook (Google Docs):** [CubeCats Senior Design Notebook](https://docs.google.com/document/d/1FKvNWf1xkLXfmtQ3VoxUJaoAKvDEfEna3s6TyKDspMo/edit?usp=sharing)
- **Local Project Specifications & Documents:**
  - [Team Contract v1.0](Team_Contract_v1.0.md)
  - [Project Description](Project-Description.md)
  - [User Stories and Use Cases](User_Stories.md)
  - [Constraints Essay](Constraints_Essay.md)
  - [Master Task List](Tasklist.md)
  - [Requirements Document (v1.0)](Requirements_Document.md)
  - [Technical Specification Document (v1.0)](Technical_Specification.md)
  - [Test Plan Document (v1.0)](Test_Plan.md)
  - [Peer Review Notes](Peer_Review_Notes.md)

### 10.3 Meeting Notes Summary

#### Weekly Team Meeting Cadence

In accordance with the Team Contract, formal senior design coordination meetings are conducted weekly every Wednesday immediately following class, supplemented by Tuesday evening working sessions (6:00 PM – 9:00 PM) and Sunday lab sessions in the UC CubeCats avionics cleanroom.

#### Chronological Weekly Meeting Logs (Fall 2026)

##### Meeting 1: Initial Project Plan

- **Date & Time:** 09/08/2026 | 6:00 PM – 9:00 PM
- **Objective / Goal:** Initial project scoping and planning
- **Attendees:** Caden O’Leary, Seunghun Lee, Matthew Goldsberry, Elmoataz Abdellah
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Initial project scoping, semester schedule, meeting cadence, team roles, and verification of CubeCats organizational alignment.
- **Key Decisions:** Established weekly CubeCats lab working sessions every Tuesday 6:00 PM – 9:00 PM; set senior design team check-ins for Wednesdays immediately following lecture; formally selected the HABSat-1 On-Board Computer (OBC) flight software project.
- **Action Items:** Submit Assignment #2 (All, Due: 09/09/2026).

##### Meeting 2: Design Constraints & Project Planning

- **Date & Time:** 09/13/2026 | 8:00 PM – 11:00 PM
- **Objective / Goal:** Discuss Design Constraints & Project Planning
- **Attendees:** Caden O’Leary, Seunghun Lee, Matthew Goldsberry, Elmoataz Abdellah
- **Note Taker:** Matthew Goldsberry
- **Discussion Points:** Upcoming Assignment 3 deliverables (due 09/16/2026); prospective faculty advisors and research alignment statements.
- **Key Decisions:** Selected Economic, Professional, Legal, and Security as the 4 primary constraint domains out of the 8 ABET topical areas; finalized initial drafts of the Team Contract and Constraints Essay; initiated contact with potential faculty advisors.
- **Action Items:** Conduct advisor outreach (Team, Due: 09/16/2026); update project documentation and Senior Design Table with advisor details; finalize Team Contract v1.0 and Constraints Essay (Due: 09/16/2026); initiate RTOS vs. Monolithic State Machine Trade Study (Elmoataz Abdellah).

##### Meeting 3: Supervisor Selection & Trade Studies

- **Date & Time:** 09/15/2026 | 6:00 PM – 9:00 PM
- **Objective / Goal:** Find a Supervisor / Trade Study Workload
- **Attendees:** Caden O’Leary, Seunghun Lee, Matthew Goldsberry, Elmoataz Abdellah, Dr. William Hawkins III
- **Note Taker:** Elmoataz Abdellah
- **Discussion Points:** Faculty supervisor selection; review of LEOPARDSat-1 legacy monolithic state machine limitations; trade study workload allocation; evaluation of MCU candidates.
- **Key Decisions:** Dr. William Hawkins III officially accepted the role of Faculty Advisor / Supervisor for the project.
- **Action Items:** Finalize advisor onboarding documentation and complete Assignment #3 (Team, Due: 09/19/2026).

##### Meeting 4: Assignment 3 Completion & Team Onboarding

- **Date & Time:** 09/16/2026 | 6:00 PM – 8:00 PM
- **Objective / Goal:** Finishing Assignment 3 and onboarding new member
- **Attendees:** Caden O’Leary, Seunghun Lee, Matthew Goldsberry, Elmoataz Abdellah, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Onboarding new team member Kristen Griessman as Cybersecurity Owner; finalizing Assignment #3 deliverables; potential integration of an external secondary payload from MyRadar.
- **Key Decisions:** Integrated cybersecurity engineering ownership into the team responsibility matrix.
- **Action Items:** Final submission of Assignment #3 (Team, Due: 09/19/2026).

##### Meeting 5: Framework Trade Studies & L4 Requirements

- **Date & Time:** 09/22/2026 | 6:00 PM – 8:00 PM
- **Objective / Goal:** Research RTOS systems and satellite frameworks; L4 requirements
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Dr. William Hawkins III
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Satellite flight software framework trade study evaluating NASA F Prime, NASA cFS, FreeRTOS, Zephyr, RODOS, and VxWorks; drafted initial L4 component requirements; discussed privileged telecommand authentication/encryption, ADCS interaction with GPS 1PPS time, and preemptive RTOS scheduling vs. round-robin threading with Dr. Hawkins.
- **Key Decisions:** Formally selected preemptive RTOS (FreeRTOS) over legacy monolithic state machines for deterministic task execution.
- **Action Items:** Complete Assignment #4 User Stories and Use Cases (Team, Due: 09/28/2026).

##### Meeting 6: User Stories & Power Architecture

- **Date & Time:** 09/23/2026 | 6:00 PM – 8:00 PM
- **Objective / Goal:** Complete HW4 (User Stories & Use Cases)
- **Attendees:** Caden O’Leary, Seunghun Lee, Matthew Goldsberry, Elmoataz Abdellah, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Assignment #4 formulation; investigation of rechargeable backup coin cells to maintain RTC epoch and critical flags across main bus power loss.
- **Key Decisions:** Formalized user stories US-01 (Operator), US-02 (Researcher), US-03 (Future Members), and US-04 (Amateur Community).
- **Action Items:** Submit Assignment #4 (Due: 09/28/2026); refine L4 Requirements baseline (Due: 09/28/2026); begin Assignment #5 Architecture Diagrams (Due: 10/02/2026).

##### Meeting 7: Mission Operations & System Architecture

- **Date & Time:** 09/27/2026 | 1:00 PM – 5:00 PM
- **Objective / Goal:** Mission Operations Planning
- **Attendees:** Seunghun Lee, Matthew Goldsberry, Elmoataz Abdellah, Kristen Griessman
- **Note Taker:** Elmoataz Abdellah
- **Discussion Points:** Mission operations workflow, D0 high-level system architecture drafting, hardware watchdog supervision architecture, 10 operational flight modes, payload data flow, and L4 component requirements.
- **Key Decisions:** Established preliminary system block diagrams, watchdog supervisor topology, and operational mode definitions.
- **Action Items:** Finalize Assignment #4 submission (Due: 09/28/2026); progress Assignment #5 Architecture Diagrams (Due: 10/02/2026).

##### Meeting 8: Architecture Diagrams & Interface Specifications

- **Date & Time:** 09/29/2026 | 6:00 PM – 8:00 PM
- **Objective / Goal:** OBC Team Working Session
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah
- **Note Taker:** Caden O’Leary
- **Discussion Points:** L4 component requirement refinement, CAN and UART interface specifications, and operational mode state transition matrices.
- **Key Decisions:** Updated and validated subsystem interfaces on D0 architecture diagrams.
- **Action Items:** Refine L4 Requirements (Due: 10/04/2026); complete Assignment #5 Architecture Diagrams (Due: 10/02/2026).

##### Meeting 9: D0 Architecture Diagrams & Interface Tables (HW5)

- **Date & Time:** 09/30/2026 | 6:00 PM – 9:00 PM
- **Objective / Goal:** Formulate and complete Assignment #5 (Architecture Diagrams)
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Block diagrams, data flow diagrams, architectural patterns (hybrid Embedded Sensor-Actuator and Layered Pattern), Component Responsibility Tables, and Interface Specification Tables.
- **Key Decisions:** Completed D0 block and protocol diagrams establishing CAN, UART, SPI, and GPIO bus topologies.
- **Action Items:** Refine L4 Requirements (Due: 10/04/2026); submit Assignment #5 (Due: 10/02/2026); initiate Assignment #6 System Design D1 (Due: 10/08/2026).

##### Meeting 10: System Design D1 Formulation (HW6)

- **Date & Time:** 10/06/2026 | 6:00 PM – 9:00 PM
- **Objective / Goal:** Develop Assignment #6 (System Design D1)
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Core software algorithms (Pass Execution Sequencer, telemetry polling loops), API contracts, embedded non-relational data modeling, and technology choices and justifications.
- **Key Decisions:** Formally locked the NASA F Prime framework, EnduroSat OBC Type I flight board, and V1 subsystem API contracts across CAN, UART, and SPI.
- **Action Items:** Progress Assignment #6 System Design D1 (Due: 10/08/2026); prepare for Assignment #7 System Design D2 (Due: 10/14/2026).

##### Meeting 11: Finalizing System Design D1

- **Date & Time:** 10/07/2026 | 6:00 PM – 9:00 PM
- **Objective / Goal:** Finalizing Assignment #6
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Final review of D1 sequence diagrams, finite state machine transitions, and API contract specifications.
- **Key Decisions:** Approved and finalized D1 detailed design diagram set.
- **Action Items:** Submit Assignment #6 System Design D1 (Due: 10/08/2026); commence Assignment #7 System Design D2 (Due: 10/14/2026).

##### Meeting 12: System Design D2 & Advisor Alignment (HW7)

- **Date & Time:** 10/13/2026 | 6:00 PM – 9:00 PM
- **Objective / Goal:** Develop Assignment #7 (System Design D2) and Advisor Progress Review
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Kristen Griessman, Dr. William Hawkins III
- **Note Taker:** Caden O’Leary
- **Discussion Points:** D2 detailed subsystem diagrams, edge cases and fault recovery handling, requirements traceability table, and design rationale. Met with Dr. Hawkins to review high-level design progress; discussed command tagging and authentication across the Power and Main Computers.
- **Key Decisions:** Validated command tagging approach for telemetry and power rail transitions.
- **Action Items:** Progress Assignment #7 System Design D2 (Due: 10/14/2026); prepare for Assignment #8 (Due: 10/28/2026).

##### Meeting 13: Finalizing System Design D2 & Peer Review Prep

- **Date & Time:** 10/14/2026 | 6:00 PM – 8:00 PM
- **Objective / Goal:** Finalizing Assignment #7 deliverables
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** D2 diagrams, 80-item component edge case catalog (`EC-01` to `EC-80`), requirements traceability matrix, design rationale, and peer review review rubrics for D2.
- **Key Decisions:** Finalized and verified Assignment #7 package for submission.
- **Action Items:** Submit Assignment #7 (Due: 10/14/2026); prepare for Assignment #8 (Due: 10/28/2026).

##### Meeting 14: Hardware Research & Peer Review Revisions

- **Date & Time:** 10/20/2026 | 6:00 PM – 8:00 PM
- **Objective / Goal:** Research CPU Hardware & Address Peer Review Feedback
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Evaluated physical CPU chips and development boards; reviewed peer review critiques from Teams DigiDarts, StreetSmart, and SkillForge; updated architecture drawings.
- **Key Decisions:** Located and designated an STM32 development board for the desktop test bench.
- **Action Items:** Continue work on Assignment #8 (Due: 10/28/2026).

##### Meeting 15: Project Management & Work Breakdown (HW8)

- **Date & Time:** 10/27/2026 | 6:00 PM – 8:00 PM
- **Objective / Goal:** Formulate Assignment #8 deliverables
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Master task list (Tasks 001–027), milestone schedule, project timeline, team effort matrix, work breakdown structure (WBS), and project risk register.
- **Key Decisions:** Finalized allocation of 27 development tasks across all five team members.
- **Action Items:** Complete Assignment #8 (Due: 10/28/2026); initiate Assignment #9 Requirements Document (Due: 10/30/2026).

##### Meeting 16: Requirements Document Baseline & Tech Spec (HW9)

- **Date & Time:** 10/28/2026 | 6:00 PM – 8:00 PM
- **Objective / Goal:** Work on Assignment #9 and finalize Assignment #8
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Requirements document compilation, separating functional and non-functional requirements, formal MoSCoW opt-out in favor of CubeCats modal-verb formatting (`"shall"` / `"should"`), Technical Specification document, component interfaces, tech stack, and 5-column traceability matrix.
- **Key Decisions:** Formally locked the L3 and L4 requirements baseline (`L3-OBC-129`–`176`, `L4-OBC-185`–`268`).
- **Action Items:** Submit Assignment #8 (Due: 10/28/2026); finalize Assignment #9 Requirements and Tech Spec (Due: 10/30/2026).

##### Meeting 17: Test Plan Formulation & Presentation Deck (HW10)

- **Date & Time:** 11/03/2026 | 5:00 PM – 8:00 PM
- **Objective / Goal:** Work on Assignment #10 (Test Plan) and presentation preparation
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Drafted 10-slide presentation deck; formulated 182 verification test cases across 8 functional groups; established test environments (SITL and HITL), pass/fail criteria, and definition of done.
- **Key Decisions:** Adopted test pyramid architecture (Unit, Integration, System, and Acceptance testing layers).
- **Action Items:** Submit Assignment #10 Test Plan (Due: 11/04/2026); deliver Presentation Deck (Due: 11/04/2026); begin Assignment #12 (Due: 11/18/2026).

##### Meeting 18: Ethics, Licensing, and Legal Analysis (HW11)

- **Date & Time:** 11/10/2026 | 5:00 PM – 6:00 PM
- **Objective / Goal:** Work on Assignment #11
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Privacy summary, cybersecurity impact analysis, software licensing audits (MIT, Apache 2.0, CC0), third-party attribution list, and AI-use disclosure.
- **Key Decisions:** Confirmed full open-source compliance under `CON-02` with zero proprietary license entanglements.
- **Action Items:** Submit Assignment #11 (Due: 11/11/2026); continue Assignment #12 preparation (Due: 11/18/2026).

##### Meeting 19: Rehearsals & Run Sheet Finalization (HW12 & HW13)

- **Date & Time:** 11/17/2026 | 5:00 PM – 6:00 PM
- **Objective / Goal:** Work on Assignments #12 and #13
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Slide outline with designated speaker timings, finalizing the slide deck, video recording plan, presentation run sheet, and rehearsal log execution.
- **Key Decisions:** Rehearsed full deck with a recorded time of 7 minutes 21 seconds (within the 7:30 target).
- **Action Items:** Submit Assignment #12 and Assignment #13 (Due: 11/18/2026).

##### Meeting 20: Faculty Advisor Presentation Review

- **Date & Time:** 11/19/2026 | 5:00 PM – 6:00 PM
- **Objective / Goal:** Review slide deck and receive feedback from Faculty Advisor Dr. William Hawkins III
- **Attendees:** Caden O’Leary, Matthew Goldsberry, Elmoataz Abdellah, Seunghun Lee, Kristen Griessman, Dr. William Hawkins III
- **Note Taker:** Caden O’Leary
- **Discussion Points:** Comprehensive walkthrough of presentation slides; handling buffer overflow risks for the multispectral imager; general packet framing structure; public and private cryptographic key handling for in-flight reprogramming.
- **Key Decisions:** Scheduled dedicated follow-up session with Dr. Hawkins regarding uplink command authentication and downlink data encryption; added connection line from Power Computer to SPI MRAM on the D0 system architecture diagram.
- **Action Items:** Execute slide deck revisions and schedule encryption follow-up session.  
  _(Important Note: Due to scheduling conflicts, the team was unable to meet with Professor Hawkins until after the initial assignment deadline, so these action items remained open for final polish)._

#### Summary of Faculty Advisor & Peer Review Milestones

- **Faculty Advisor Reviews:**
  - _09/15/2026:_ Formal review and endorsement of the Team Contract and initial project scope by Dr. William Hawkins III.
  - _10/13/2026:_ High-level architecture and command tagging review with Dr. Hawkins.
  - _11/19/2026 (Duration: 1.5 hrs):_ Midterm design and presentation review with Dr. Hawkins. Analyzed slide deck structure, abstract phrasing, D0 system architecture bus routing to SPI MRAM, and imager buffer overflow mitigations.
- **Peer Review Sessions (Assignment 8 / Peer Review Notes):**
  - Evaluated feedback from Teams DigiDarts, StreetSmart, and SkillForge.
  - Resolved 4 critical action items: added color-coded subsystem legend, added explicit battery-to-battery monitor line, integrated MRAM non-volatile storage component into Data Storage diagrams, and defined dynamic UART timeout watchdog logic.

---

### 10.4 Evidence of 45 Hours of Effort per Member

In compliance with the senior design curriculum requirement of at least 45 hours of effort per student per semester, individual member work logs are maintained below.

#### Matthew Goldsberry — Time Log (Target: >= 45 Hours)

|    Date    | Duration (Hours) | Category / Activity Description                                                   | Running Total (Hours) |
| :--------: | :--------------: | :-------------------------------------------------------------------------------- | :-------------------: |
| 09/02/2026 |       3.0        | Team formation, scope definition, and CubeCats OBC integration roadmap            |          3.0          |
| 09/09/2026 |       3.5        | Team contract drafting, role assignments, and communication protocol setup        |          6.5          |
| 09/16/2026 |       4.0        | Project constraints analysis, hardware boundary evaluation (EnduroSat OBC Type I) |         10.5          |
| 09/23/2026 |       4.5        | Stakeholder identification, primary user stories (US-01), and use case UC-01      |         15.0          |
| 09/30/2026 |       5.0        | High-level system architecture (D0), CAN/UART/SPI interconnect definitions        |         20.0          |
| 10/07/2026 |       5.5        | Detailed design (D1), F Prime component architecture, FreeRTOS queue allocation   |         25.5          |
| 10/14/2026 |       5.0        | Component edge case modeling (D2), CAN bus timeout handling, memory budgets       |         30.5          |
| 10/21/2026 |       4.5        | Peer review analysis, action item resolution, and MRAM architecture updates       |         35.0          |
| 10/28/2026 |       5.5        | Requirements Document compilation and modal verb standardization                  |         40.5          |
| 11/04/2026 |       5.0        | Unified Technical Specification creation and traceability matrix mapping          |         45.5          |
| 11/11/2026 |       4.5        | Test Plan formulation, 182 test cases definition, and measurable criteria         |         50.0          |
| 11/19/2026 |       3.5        | Presentation deck preparation, run sheet rehearsal, and advisor meeting           |         53.5          |
| **Total**  |     **53.5**     | **Senior Design Effort Completed to Date**                                        |    **>= 45 Hours**    |

#### Caden O'Leary — Time Log (Target: >= 45 Hours)

|    Date    | Duration (Hours) | Category / Activity Description                                            | Running Total (Hours) |
| :--------: | :--------------: | :------------------------------------------------------------------------- | :-------------------: |
| 09/02/2026 |       3.0        | Team alignment, repository initialization, and notebook setup              |          3.0          |
| 09/09/2026 |       3.5        | Team contract formulation, documentation owner guidelines                  |          6.5          |
| 09/16/2026 |       4.0        | Economic and professional constraint essay drafting                        |         10.5          |
| 09/23/2026 |       4.5        | User stories formulation (US-02 limnology focus), use case UC-01 flows     |         15.0          |
| 09/30/2026 |       4.5        | D0 protocol lines diagram documentation, interface specifications          |         19.5          |
| 10/07/2026 |       5.0        | D1 data modeling, power subsystem SPI interface requirements               |         24.5          |
| 10/14/2026 |       4.5        | D2 edge case failure matrix, battery voltage spike documentation           |         29.0          |
| 10/21/2026 |       4.0        | Peer review review sessions with DigiDarts and StreetSmart                 |         33.0          |
| 10/28/2026 |       5.0        | Requirements Document formatting, verification method classifications      |         38.0          |
| 11/04/2026 |       5.0        | Technical Specification documentation, wire framing tables                 |         43.0          |
| 11/11/2026 |       4.5        | Test plan documentation, power rail test cases compilation                 |         47.5          |
| 11/19/2026 |       4.0        | Presentation deck formatting, abstract revisions, advisor feedback logging |         51.5          |
| **Total**  |     **51.5**     | **Senior Design Effort Completed to Date**                                 |    **>= 45 Hours**    |

#### Elmoataz Abdellah — Time Log (Target: >= 45 Hours)

|    Date    | Duration (Hours) | Category / Activity Description                                     | Running Total (Hours) |
| :--------: | :--------------: | :------------------------------------------------------------------ | :-------------------: |
| 09/02/2026 |       3.0        | Team formation, git repository setup, and branch policies           |          3.0          |
| 09/09/2026 |       3.5        | Team contract review, QA/test owner assignment                      |          6.5          |
| 09/16/2026 |       4.0        | Security and legal constraint research (ITAR / radio licensing)     |         10.5          |
| 09/23/2026 |       4.5        | Acceptance criteria drafting (AC-01.1 to AC-01.3)                   |         15.0          |
| 09/30/2026 |       5.0        | ADCS 12-byte CAN frame definition and SITL requirements             |         20.0          |
| 10/07/2026 |       5.5        | Detailed design D1, F Prime `Svc::TlmChan` configuration for ADCS   |         25.5          |
| 10/14/2026 |       5.0        | ASCON-128 cryptographic tag validation and replay protection design |         30.5          |
| 10/21/2026 |       4.5        | Peer review analysis and power battery monitor interface correction |         35.0          |
| 10/28/2026 |       5.0        | Requirements Document trace mapping and QA verification             |         40.0          |
| 11/04/2026 |       5.0        | Ground station SQLite database schema definition (`habsat_gds.db`)  |         45.0          |
| 11/11/2026 |       5.0        | Test Plan compilation, cryptographic test cases (TC-129 to TC-130)  |         50.0          |
| 11/19/2026 |       3.5        | Presentation rehearsal, technical Q&A preparation (Radiation/FDIR)  |         53.5          |
| **Total**  |     **53.5**     | **Senior Design Effort Completed to Date**                          |    **>= 45 Hours**    |

#### Seunghun "Ethan" Lee — Time Log

|    Date    | Duration (Hours) | Category / Activity Description                                       | Running Total (Hours) |
| :--------: | :--------------: | :-------------------------------------------------------------------- | :-------------------: |
| 09/02/2026 |       3.0        | Architecture scoping, CubeCats avionics compatibility review          |          3.0          |
| 09/09/2026 |       3.5        | Team contract, software architect roles and technical ground rules    |          6.5          |
| 09/16/2026 |       4.0        | Open-source tooling evaluation (FreeRTOS vs Zephyr trade study)       |         10.5          |
| 09/23/2026 |       4.5        | Secondary stakeholder user stories (US-03 future club members)        |         15.0          |
| 09/30/2026 |       5.0        | Dual-processor trade study (ADR-001 RP2350 coprocessor addition)      |         20.0          |
| 10/07/2026 |       5.5        | Pass execution sequencer O(1) scheduling algorithm design             |         25.5          |
| 10/14/2026 |       5.0        | Dual-tier storage architecture (SPI MRAM + NAND Flash wear leveling)  |         30.5          |
| 10/21/2026 |       4.5        | Peer review updates, persistent storage block additions               |         35.0          |
| 10/28/2026 |       5.0        | Requirements Document baseline review and hardware constraint mapping |         40.0          |
| 11/04/2026 |       5.0        | Technical Specification ADR documentation, UART/SPI streaming design  |         45.0          |
| 11/11/2026 |       5.0        | Storage and pass sequencer test cases formulation (TC-042, TC-071)    |         50.0          |
| 11/19/2026 |       3.5        | Presentation rehearsal, slides 5-6 delivery, advisor feedback review  |         53.5          |
| **Total**  |     **53.5**     | **Senior Design Effort Completed to Date**                            |    **>= 45 Hours**    |

#### Kristen Griessman — Time Log

|    Date    | Duration (Hours) | Category / Activity Description                                                   | Running Total (Hours) |
| :--------: | :--------------: | :-------------------------------------------------------------------------------- | :-------------------: |
| 09/02/2026 |       3.0        | Project initialization, security domain research for nanosatellites               |          3.0          |
| 09/09/2026 |       3.5        | Team contract agreement, security ownership scope definition                      |          6.5          |
| 09/16/2026 |       4.0        | Security constraints analysis, unauthorized command risks evaluation              |         10.5          |
| 09/23/2026 |       4.5        | Hidden stakeholder user stories (US-04 amateur radio compliance)                  |         15.0          |
| 09/30/2026 |       4.5        | D0 command security interfaces, ASCON-AEAD128 protocol evaluation                 |         19.5          |
| 10/07/2026 |       5.0        | D1 security validation handler, critical two-step token contracts                 |         24.5          |
| 10/14/2026 |       5.5        | D2 telecommand tables (0x00-0x16) and security edge cases (EC-33 to EC-35)        |         30.0          |
| 10/21/2026 |       4.5        | Peer review sessions, color-coded subsystem legend implementation                 |         34.5          |
| 10/28/2026 |       5.0        | Security and export compliance requirement verification (`L4-OBC-185-189`)        |         39.5          |
| 11/04/2026 |       5.0        | Ground Station telemetry API JSON schemas specification (`GET /api/v1/telemetry`) |         44.5          |
| 11/11/2026 |       5.0        | Security test cases compilation (TC-079, TC-185 to TC-189, TC-306)                |         49.5          |
| 11/19/2026 |       4.0        | Presentation rehearsal, slides 9-10 delivery, security Q&A responses              |         53.5          |
| **Total**  |     **53.5**     | **Senior Design Effort Completed to Date**                                        |    **>= 45 Hours**    |
