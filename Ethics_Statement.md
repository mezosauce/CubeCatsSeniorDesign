# Ethics, Privacy, Security, Licensing, and AI-Use Statement

**Project:** HABSat-1 On-Board Computer (OBC) Flight Software  
**Authors:** Caden O'Leary, Elmoataz Abdellah, Matthew Goldsberry, Seunghun Lee, Kristen Griessman  
**Source Deliverable:** [Assignment 11 (PDF)](Assignments/HW#11.pdf)

---

## Ethical Commitments

The HABSat-1 3U CubeSat mission asks environmental researchers, licensed amateur radio operators, launch providers, regulators (FCC, NOAA, BIS/DDTC), and the UC community to trust our OBC flight software with orbital safety, spectrum integrity, and data fidelity. Building on `CON-01` through `CON-10` and the IEEE/ACM Code of Ethics, this statement deepens our ethical, legal, security, and diversity commitments without altering earlier constraints:

- **Ethical Responsibility (Public Welfare & Scientific Integrity):** HABs in western Lake Erie threaten drinking water. Falsified or corrupted Chlorophyll Index (CI) maps could mislead researchers (`US-02`). Flight software enforces CRC-32 storage integrity (`L4-OBC-224`), divide-by-zero fallback to raw frames (`L4-OBC-246`, `EC-73`), and synchronized ECEF/LVLH georeferencing (`L4-OBC-260`).
- **Legal & Regulatory Compliance (`CON-06`, `CON-07`):** We enforce hardware-persisted 30-min mechanical and 45-min RF transmission wait timers in SPI MRAM (`L2-MIS-071`–`072`, `L4-OBC-212`–`213`), a Ground Station RF kill switch (`0x07` Enter RF Inhibit, `L3-OBC-171`), NOAA resolution bounds (`GSD <= 90 m/pixel`, `L1-PRJ-020`, `L4-OBC-237`), and U.S. EAR/ITAR compliance (`L1-PRJ-021`) via ASCON-AEAD128 cryptography with hardware key isolation (`L4-OBC-188`).
- **Security & Fault Isolation (`CON-08`, `CON-09`, `CON-10`):** We authenticate operational telecommands with ASCON-AEAD128 128-bit MAC tags (`L4-OBC-186`), monotonic sequence replay windows (`L4-OBC-187`), 2-step confirmation tokens for destructive commands (`L4-OBC-193`), and EPS power-rail fault isolation (`L4-OBC-263`).
- **Diversity, Cultural & Community Stewardship (`US-03`, `US-04`):** Addressing LEOPARDSat-1 lessons learned, we built an open-source (`CON-02`), off-target unit test suite (`L4-OBC-256`) for student onboarding without lab access. We honor amateur radio commitments (`L1-PRJ-018`, `US-04`) via an unencrypted 49-s housekeeping beacon (`L4-OBC-203`) and rate-limited UHF repeater (`L2-MIS-080`, `L4-OBC-207`–`208`).

---

## 1. Privacy Summary

**Section Owner & Reviewers:** Caden O'Leary & Seunghun Lee

| Data Item & Schema Field | Source (D0–D2 Arrow) | Purpose | Consent Mechanism | Storage Location & Protection | Access Control | Retention & Deletion Mechanism |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Encrypted Telecommand Frames (`0x00`–`0x01`, `0x03`–`0x16`)**<br>*(16B IV, 4B Header, <=219B Ciphertext, 16B ASCON MAC Tag)* | Ground Station Operator Console -> UHF Radio -> Main Computer (115.2 kbps UART) | Execute authorized spacecraft mode transitions, rail toggles, TLE/target uploads, image downlinks, and time sync (`L2-SYS-049`, `L3-OBC-129`–`131`). | Explicit written & digital role agreement signed by UC CubeCats operators during Ground Station credential onboarding (`US-01`); 2-step confirmation prompt for critical commands (`L4-OBC-193`). | Decrypted transiently in 40 B static SRAM buffer on STM32F407VG; outcome (Cmd ID, Seq, Epoch, Status) logged to onboard SPI NAND Flash (`0x0100`) with CRC-32 (`L4-OBC-196`) and Ground Station SQLite 3 (`habsat_gds.db`, `chmod 600` on encrypted SSD). | Onboard: `Radio_SecurityHandler` & `Svc::CmdDispatcher`.<br>Ground: RBAC restricted to authenticated UC CubeCats Mission Ops role & Faculty Advisor. | Onboard SPI NAND Flash overwrites oldest unflagged command logs via FIFO rollover at 99% capacity (`L4-OBC-230`). Ground `habsat_gds.db` retains logs for the 2-year mission (`L2-SYS-044`), then scrubs operator IDs via automated SQLite purge script within 30 days of closeout. |
| **Amateur Radio Digipeater Frames (`0x02` Repeat Message / `0xA3`)**<br>*(AX.25 Callsign + <=200B Payload)* | Licensed Amateur Radio Operator (`US-04`) -> UHF Antenna -> UHF Radio -> Main Computer (UART) | Provide public educational amateur radio packet relay across the authorized UHF band (`L1-PRJ-018`, `L2-MIS-080`, `L3-OBC-155`). | Affirmative opt-in by licensed amateur operators transmitting to the published HABSat-1 callsign under the public CubeCats Operating Guide and FCC Part 97 (47 CFR § 97.119, public station ID). | Staged exclusively in an isolated 64-kb (8 KB) static circular ring buffer in Main Computer SRAM (`L4-OBC-207`); never written to onboard SPI MRAM or SPI NAND Flash. | Publicly receivable over UHF downlink during nominal Standby/Repeater mode (`L4-OBC-208`); zero access to internal command bus. | Ephemerally onboard: overwritten continuously in the 64-kb circular SRAM buffer as new packets arrive and zeroed on mode exit or processor reset (< 1 orbit retention). |
| **Orbital Ephemeris (`0x12` / `0x03` `CMD_ADCS_LOAD_TLE`) & Target Coordinates (`0x15` / `0x04`–`0x06`)**<br>*(`PassRecord[16]`)* | Ground Station (CelesTrak NORAD GP) -> Main Computer (UART) -> ADCS Computer (CAN 2.0B `0x03`–`0x06`) | Propagate orbit on ADCS Computer and populate 16-slot imaging schedule queue (`0x43`) over Lake Erie targets (`L3-OBC-151`, `L4-OBC-234`–`235`). | N/A — Public U.S. Space Force / NORAD orbital elements and non-personal geographic coordinates of Lake Erie water bodies. | Stored in static `PassRecord pass_queue[16]` (384 B SRAM) on Main Computer, ADCS TLE register buffer, SPI MRAM parameter table (`L4-OBC-264`), and Ground Station `habsat_gds.db`. | Main Computer Pass Sequencer, ADCS Computer, and authenticated Ground Station operators. | Onboard `pass_queue[16]` slots overwrite in-place as passes complete or new TLEs (`0x12`) arrive; archived in `habsat_gds.db` for post-mission image georeferencing verification. |
| **Multispectral (620, 650, 680, 708 nm) & Truth Imagery (`multi_imgr_data`, `truth_imgr_data`) & CI Maps (`pyld_data`)** | Multispectral & Truth Imagers -> Imager Adapter (Camera Link) -> Data Processor (3.0 Mbps UART) -> Data Storage (SPI) -> S-Band (42 MHz SPI) / UHF (`0x13`) | Quantify Harmful Algal Bloom (HAB) chlorophyll concentration in Lake Erie (`L0-PRJ-001`, `L1-SCI-008`, `L4-OBC-244`, `US-02`). | N/A — Non-human environmental water-quality sensing; optical hardware & pre-pass software gate (`GSD <= 90 m/pixel`, `L1-SCI-009`, `L4-OBC-237`) physically preclude human or residential identification. | Buffered in RP2350 520 KB SRAM; stored losslessly compressed (`L4-OBC-223`) with CRC-32 (`L4-OBC-224`) in 8 GB SPI NAND Flash (>=7 sets, `L2-SYS-042`); encrypted in transit via ASCON-AEAD128 (`CON-08`); archived on Ground Station RAID/SQLite. | Encrypted over RF (`DL-05`, `DL-06`); decrypted on Ground Station for UC CubeCats team and Environmental Data Researchers (`US-02`). | Retained in onboard SPI NAND Flash until an explicit, 2-step authenticated `Purge Stored Image` (`0x14` / `0x33`) command is received from the Ground Station (`L2-MIS-084`, `L4-OBC-225`); permanently published in open science archive at project end. |
| **ADCS Attitude, Rate & Georeference Vectors**<br>*(`adcs_data`: `pos_x/y/z` ECEF, `vel_x/y/z`, LVLH Matrix, 1PPS)* | Attitude Sensors (I2C) & GPS Receiver (SPI + 1PPS) -> ADCS Computer -> Main Computer (CAN 2.0B `0x01`/`0x45`, `0x41`–`0x44`) | Point spacecraft (`L3-OBC-153`), synchronize epoch clock (`L4-OBC-218`), and write ECEF/LVLH georeference sidecar headers (`L3-OBC-173`, `L4-OBC-260`). | N/A — Spacecraft physical orientation and orbital position telemetry. | Sampled every 60 s into static `Svc::TlmChan` SRAM (`L4-OBC-220`), embedded in SPI NAND Flash image sidecar headers (`L4-OBC-260`) and `0x0100` logs, and stored in Ground Station `habsat_gds.db` (`adcs_telemetry` table). | Main Computer, ADCS Computer, Ground Station F' GDS, and Environmental Researchers (`US-02`). | Image sidecar headers persist until image purge (`0x14`); routine 60-second ADCS telemetry logs roll over in FIFO order at 99% NAND capacity (`L4-OBC-230`). |
| **Power Subsystem Vitals & Alerts**<br>*(`pwr_data`: `voltage`, `bus_current`, `battery_temp`, `SoC`, `time_to_empty`, `0x51`–`0x54`)* | Solar Panels, Battery Charging & Battery Monitor (SPI) -> Power Computer -> Main Computer (CAN 2.0B `0x20`/`0x53`) & UHF Radio (`ADR-004` UART) | Verify orbit energy balance (`L2-SYS-046`), gate pass execution (`SoC >= 20%`, `L4-OBC-237`), trigger `<15%` SoC Safe Mode load shedding (`L4-OBC-254`), and populate 49-s beacon (`0xA1`). | N/A — Spacecraft electrical health telemetry. | Polled every 60 s into static `Svc::TlmChan` SRAM; logged to SPI NAND Flash (`0x0100`) with CRC-32; summary broadcast in unencrypted 49-s UHF beacon (`0xA1`); full logs encrypted (`0x01`) into Ground Station `habsat_gds.db` (`pwr_telemetry`). | Basic survival vitals (mV, SoC, temp) public in 49-s UHF beacon (`L4-OBC-203`); full rail/shunt logs restricted to UC CubeCats engineers. | Onboard logs overwritten via FIFO rollover at 99% NAND capacity (`L4-OBC-230`); Ground Station `habsat_gds.db` retains records for 2-year mission plus post-mission educational archive (`US-03`). |
| **Processor Health, State Flags & Fault Logs**<br>*(`health_status`, `SOLAR_DEPLOY`, `DETUMBLE`, `COMMISSIONED`, `boot_count`, `PIN_DEP_*`)* | Main Computer (STM32F407VG ADC & I2C Aux IMU), Data Processor (`0x70`/`0x73`), Data Storage (SPI), Deployables (GPIO) | Enforce 30-min deploy / 45-min RF hold timers (`L4-OBC-213`), persist mode across brownouts (`L4-OBC-212`), monitor CPU/RAM/thermal bounds (`L4-OBC-231`–`233`), and dump fault logs (`0x0B`). | N/A — Internal avionics state and diagnostic fault telemetry. | State flags, `boot_count`, and cumulative inhibit timers written every 30 s to radiation-tolerant 4 MB SPI MRAM (`0x0010`, `L4-OBC-212`); fault logs written to SPI NAND Flash (`0x0100`) and downlinked via encrypted `0x0B` (`DL-11`) to `habsat_gds.db`. | Onboard bootloader/FSM; encrypted error logs (`0x0B`) accessible only to authenticated UC CubeCats engineers. | SPI MRAM state flags persist for mission life (zeroed on ground only when physical deployment switches cycle per `L4-OBC-216`); fault logs follow 99% NAND FIFO rollover onboard. |
| **Secondary Payload Experiment Packets**<br>*(`0xB1`–`0xB3` / `0xD0`–`0xD1` / Downlink `0x0F`, `0x10`)* | Secondary Payload <-> Main Computer (115.2 kbps gated UART) -> UHF Radio (`0x0F`, `0x10`) -> Ground Station | Trigger secondary experiment sequences (`0xB2`), poll science blocks (`0xB3`), and downlink indexed packets (`0x0F`, `0x10`). | Formal institutional MOU executed between UC CubeCats and Secondary Payload partner prior to hardware integration (`OQ-01`). | Buffered in static SRAM (`SecPayload_CacheManager`, `EC-62`), written to SPI NAND Flash with CRC-32, and downlinked via ASCON-AEAD128 encrypted UHF frames to `habsat_gds.db`. | Restricted to UC CubeCats OBC/Comms leads and authorized Secondary Payload partner investigators. | Purged onboard via FIFO rollover or explicit command; transferred to partner organization at mission end and deleted from Ground Station staging servers within 90 days post-mission. |

### Consent Acquisition, End-of-Project Disposition, and Removed Unjustified Fields

1. **How Consent is Obtained (Explicit & Role-Specific):**
   - **Ground Station Satellite Operators (`US-01`):** Before receiving Ground Station console credentials, operators complete UC CubeCats training and sign an Operator Data & Command Accountability Agreement disclosing that session timestamps, operator role IDs, and uplinked command opcodes (`0x00`–`0x16`) are logged in `habsat_gds.db` for FCC regulatory compliance (`L1-PRJ-019`) and anomaly auditing (`L4-OBC-196`). Critical commands (`0x05`, `0x06`, `0x07`, `0x09`, `0x14`) present an interactive confirmation prompt requiring a secondary confirmation token (`L4-OBC-193`).
   - **Licensed Amateur Radio Operators (`US-04`):** Consent is obtained through affirmative opt-in documented in the public HABSat-1 Amateur Radio Operating Guide. Operators are notified before transmitting that `0x02` Repeat Message frames are unencrypted public broadcasts under FCC Part 97 (47 CFR § 97.119) staged transiently in a 64-kb SRAM ring buffer (`L4-OBC-207`) and never written to persistent flash.
   - **General Public Around Lake Erie:** Zero PII is collected; optical hardware and pre-pass software gates (`GSD <= 90 m/pixel`, `L1-SCI-009`, `L4-OBC-237`) physically cannot resolve individuals, vehicles, or dwellings.
2. **End-of-Project Data Disposition:** Upon atmospheric re-entry de-orbit after the >= 2-year mission (`L2-SYS-044`), all onboard SPI MRAM and SPI NAND Flash chips burn up completely. Within 30 days of mission closeout on the Ground Station, an automated Python closeout script (`scripts/mission_closeout_scrub.py`) runs SQL `DELETE` and `VACUUM` on `habsat_gds.db` to strip all operator user accounts, session tokens, and identity mappings, and overwrites Ground Station ASCON-AEAD128 keys via `shred -u -z -n 3`. De-identified spacecraft telemetry and Lake Erie Chlorophyll Index imagery are permanently archived under `CC-BY-4.0` in the UC CubeCats open science repository.
3. **Removed Unjustified Fields (Data Minimization):**
   - **Removed `operator_student_id` from Over-the-Air Telecommand Headers (`0x00`–`0x16`):** Removed during our D1/D2 security review so student operator identities are never broadcast over RF; operator attribution is logged strictly locally inside the Ground Station's access-controlled `habsat_gds.db`.
   - **Removed `amateur_grid_locator` & Persistent NAND Flash Logging of `0x02` Digipeater Packets:** Removed because permanently recording external amateur operators' Maidenhead GPS grid locations on board served no flight-safety or science purpose (`L4-OBC-207` isolates `0x02` strictly to a volatile 64-kb SRAM ring buffer).
   - **Removed Unconstrained Terrestrial RGB Capture:** Enforced pre-pass lake target coordinate and `GSD <= 90 m/pixel` verification (`L4-OBC-237`) so the imagers cannot be used for terrestrial surveillance.

---

## 2. Security Summary

**Section Owner & Reviewers:** Kristen Griessman & Elmoataz Abdellah

### Addressing the Three Common Capstone Security Gaps
1. **Default Credentials:** Flight firmware on the STM32F407VG and RP2350 runs bare-metal FreeRTOS/F' with zero shell logins, and `Radio_SecurityHandler::init()` executes a boot-time key-entropy guard that refuses to arm the command dispatcher if zero-filled or sample NIST KAT keys (`0x000102...0F`) are present in a flight build (`L4-OBC-188`). Ground Station SQLite 3 (`habsat_gds.db`) uses local filesystem permissions (`chmod 600 /var/lib/habsat/habsat_gds.db`) with no network-exposed default database port.
2. **Unauthenticated Endpoints & Rate Limiting:** All 19 operational RF telecommands (`0x00`–`0x01`, `0x03`–`0x16`) enforce ASCON-AEAD128 authenticated encryption (128-bit key, 128-bit unique IV with 32-bit epoch + 32-bit sequence counter + 64-bit salt, and 128-bit MAC tag, `L3-OBC-129`–`130`, `L4-OBC-185`–`189`) plus a 64-count sliding replay window (`L4-OBC-187`) and a **60-second two-step confirmation token** for destructive commands (`0x05`, `0x06`, `0x07`, `0x09`, `0x14`, `L4-OBC-193`). The single unencrypted endpoint (`0x02` amateur digipeater, required by FCC Part 97) is sandboxed in a 64-kb SRAM ring buffer (`L4-OBC-207`) with zero path to `Svc::CmdDispatcher` and rate-limited to **6 packets/minute and <=10% UHF duty cycle** (`L4-OBC-208`). Ground Station JSON API endpoints run exclusively over **HTTPS (TLS 1.3)** with JWT bearer middleware (**15-minute access token lifetime**) and token-bucket rate limiting (**60 req/min** on telemetry reads; **5 req/min** on command uplink staging).
3. **Secrets in Source Control & Git History Audit:** Flight ASCON-AEAD128 keys live in write-protected SPI MRAM / STM32 OTP Flash (`L4-OBC-188`, RDP Level 1) provisioned via physical umbilical (`L4-OBC-268`); ground and SITL secrets live in `/etc/habsat/gds.env` (`chmod 600`, `.gitignore`'d) and GitHub Actions Encrypted Secrets.

### Security Self-Audit Questions & Answers

| Self-Audit Question | HABSat-1 Status & Concrete Implementation Mechanism | Owner |
| :--- | :--- | :--- |
| **1. Are any default passwords, vendor logins, or sample cryptographic keys active in flight or ground builds?** | **No.** Bare-metal FreeRTOS/F' has zero shell logins; `Radio_SecurityHandler::init()` blocks boot on sample/zero keys (`L4-OBC-188`). | Kristen Griessman |
| **2. Is every external command and API endpoint authenticated, and what is the token/nonce lifetime?** | **Yes.** RF commands (`0x00`–`0x01`, `0x03`–`0x16`) require ASCON-AEAD128 128-bit MAC tags (`L4-OBC-186`), single-use nonces (64-count replay window, `L4-OBC-187`), and a **60-s** 2-step confirmation token for critical commands (`L4-OBC-193`). Ground API requires TLS 1.3 HTTPS + JWT tokens (**15-min** access lifetime). | Kristen Griessman & Elmoataz Abdellah |
| **3. How is the unencrypted amateur radio digipeater (`0x02`) prevented from compromising the spacecraft?** | Isolated in a 64-kb SRAM ring buffer (`L4-OBC-207`) with zero path to `Svc::CmdDispatcher`, rate-limited to 6 packets/min and <=10% UHF duty cycle (`L4-OBC-208`), preempted by ground uplinks (`L4-OBC-206`), and disabled outside Standby/Repeater modes. | Caden O'Leary & Kristen Griessman |
| **4. Where do cryptographic keys and secrets live at rest?** | Flight keys live in write-protected SPI MRAM / STM32 OTP Flash (`L4-OBC-188`) loaded via physical umbilical (`L4-OBC-268`). Ground secrets live in `/etc/habsat/gds.env` (`chmod 600`) and GitHub Actions Encrypted Secrets. | Kristen Griessman & Seunghun Lee |
| **5. Was the full Git commit history searched for secrets, and what was the result?** | **Yes.** Scanned via `gitleaks detect --log-opts="--all"`. Current scan result: **0 leaks found.** | Elmoataz Abdellah & Kristen Griessman |
| **6. Are all Ground Station DB queries and onboard parsers protected against injection and overflows?** | **Yes.** `Radio_BufferManager` drops frames >255 B (`EC-33`, `L4-OBC-190`) with zero heap allocation (`L4-OBC-248`); Ground SQLite 3 uses SQLAlchemy 2.0 bound parameters (`TC-022`). | Matthew Goldsberry & Elmoataz Abdellah |

---

## 3. Licensing Summary

**Section Owner & Reviewers:** Matthew Goldsberry & Seunghun Lee

The HABSat-1 OBC Flight Software and Ground Station Repository is licensed under the **Apache License 2.0 (`Apache-2.0`)**, which is 100% compatible with every third-party library, toolchain, dataset, and creative asset listed below.

| Name | Version | License (SPDX Identifier) | Permissive or Copyleft | Obligation Placed on HABSat-1 Project |
| :--- | :--- | :--- | :--- | :--- |
| **NASA F' (F Prime) Framework** | v4.4.2 | `Apache-2.0` | Permissive | Retain Caltech/JPL copyright notice, `LICENSE.txt`, and `NOTICE` attribution; state modifications to F' files. |
| **FreeRTOS Kernel** | v11.3.3 | `MIT` | Permissive | Retain Amazon.com / Real Time Engineers Ltd. copyright notice and MIT license text in `NOTICE`. |
| **ASCON-C (NIST SP 800-232)** | v1.3.0 | `CC0-1.0` | Permissive (Public Domain) | No legal obligation under CC0-1.0; credited in `NOTICE` and source headers. |
| **STM32CubeF4 HAL & CMSIS** | v1.28.3 | `BSD-3-Clause` | Permissive | Retain STMicroelectronics & ARM Ltd. copyright notices and BSD-3-Clause disclaimer in `NOTICE`. |
| **Raspberry Pi Pico C/C++ SDK** | v2.3.1 | `BSD-3-Clause` | Permissive | Retain Raspberry Pi (Trading) Ltd. copyright notice and BSD-3-Clause text in `NOTICE`. |
| **Python Runtime & Stdlib** | v3.15.0 | `PSF-2.0` | Permissive | Executes Ground Station GDS and PyTest suite; retain PSF copyright notice if bundling runtime. |
| **PyTest** | v9.2.0 | `MIT` | Permissive | Used in SITL/HITL test runner; retain PyTest-Dev MIT notice. |
| **Ruff Linter & Pyrefly** | v0.17.4 / v1.4.1 | `MIT` | Permissive | Standalone CI Python linters; retain Astral Software & Meta Platforms MIT notices. |
| **Cppcheck Static Analyzer** | v2.22.0 | `GPL-3.0-or-later` | **Strong Copyleft (Flagged)** | Invoked strictly as external CLI analyzer in CI (`TC-248`); zero code linked or distributed with HABSat-1. |
| **NORAD GP / TLE Dataset (CelesTrak)** | 2026 Catalog | `CC-PDDC` | Permissive (Public Domain Dataset) | Credit USSF/CelesTrak and obey rate limit (`<=10 requests/24 hrs`, no automated scraping). |

**Copyleft Decisions:** (1) Cppcheck (`GPL-3.0-or-later`) is executed solely as a separate CLI process in CI/SITL and is never linked into or distributed with our flight or ground code, preserving full `Apache-2.0` compatibility.

---

## 4. Attribution List

**Section Owner & Reviewers:** Caden O'Leary & Elmoataz Abdellah

- **Libraries with Source URLs:**
  - NASA F' (`Apache-2.0`): [https://github.com/nasa/fprime](https://github.com/nasa/fprime)
  - FreeRTOS Kernel (`MIT`): [https://github.com/FreeRTOS/FreeRTOS-Kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel)
  - ASCON-C (`CC0-1.0`): [https://github.com/ascon/ascon-c](https://github.com/ascon/ascon-c)
  - STM32CubeF4 (`BSD-3-Clause`): [https://github.com/STMicroelectronics/STM32CubeF4](https://github.com/STMicroelectronics/STM32CubeF4)
  - Raspberry Pi Pico C/C++ SDK (`BSD-3-Clause`): [https://github.com/raspberrypi/pico-sdk](https://github.com/raspberrypi/pico-sdk)
  - PyTest (`MIT`): [https://github.com/pytest-dev/pytest](https://github.com/pytest-dev/pytest)
  - Ruff (`MIT`): [https://github.com/astral-sh/ruff](https://github.com/astral-sh/ruff)
  - Cppcheck (`GPL-3.0-or-later`): [https://github.com/danmar/cppcheck](https://github.com/danmar/cppcheck)
- **Adapted Code & Algorithms:**
  1. `MainComp_Watchdog` and `Svc::TlmChan` patterns adapted from NASA `fprime-examples` (`Apache-2.0`).
  2. 32-bit ARM Cortex-M4 bit-interleaved permutation in `Radio_SecurityHandler` adapted from `crypto_aead/ascon128v12/bi32_armv7m` in `ascon/ascon-c` (`CC0-1.0`).
  3. 255-byte radio packet structure (`ASM-03`) and command IDs (`0x00`–`0x16`) adapted from UC CubeCats LEOPARDSat-1 heritage specifications.
  4. 4-band (620, 650, 680, 708 nm) Chlorophyll Index equation adapted from Wynne & Stumpf in the NOAA NCCOS Lake Erie HAB Forecast System.
- **Datasets & Usage Restrictions:**
  1. CelesTrak NORAD GP/TLE Catalog (`CC-PDDC`, fetched via HTTPS, restricted to `<=10 requests/24 hrs` with local SQLite caching).
  2. NOAA NCCOS Lake Erie HAB Archive (17 U.S.C. § 105 Public Domain).
  3. Internal 50-scene synthetic 4-band Lake Erie calibration dataset (`Apache-2.0`).
- **Non-Code Assets:**
  - D0–D2 Draw.io/SVG diagrams authored by the HABSat-1 OBC team (`CC-BY-4.0`).
  - EnduroSat OBC Type I hardware pinout reference (`CON-01`).
  - Inter (`OFL-1.1`) and DejaVu Sans Mono (`Public Domain`) fonts.
  - Also linked in [README.md](README.md#58-ethics--responsible-ai-use-disclosure).

---

## 5. AI-Use Disclosure

**Section Owner & Reviewers:** Matthew Goldsberry, Caden O'Leary, Elmoataz Abdellah, Seunghun Lee, and Kristen Griessman

> *"Generative AI tools may be used for drafting and code assistance but not for the design decisions or written analysis that are assessed in this course."*

| Tool | Used by | Task | Class Assessment | How Verified |
| :--- | :--- | :--- | :--- | :--- |
| **Gemini** | Matthew Goldsberry | Proofreading and clarity improvements | Generally Okay | Reviewed by myself and Chief Engineer to ensure well-defined requirements. |
| **Gemini** | Matthew Goldsberry, Caden O'Leary, Elmoataz Abdellah | Assisting with document structure, formatting, and wording based on content | Generally Okay | Team review of drafted documents for correctness. |
| **Copilot CLI / AGY CLI** | Caden O'Leary | Converting into Markdown and improving repository formatting | Generally Okay | Team review of markdown files before committing. |
| **ChatGPT** | Seunghun Lee | Providing KiCad usage guidance and schematic implementation assistance based on circuit designs | Generally Okay | Ran ERC built-in tests on KiCad and validated with experienced Electrical Engineers in club. |
| **ChatGPT** | Seunghun Lee | Assisting with implementation, debugging, and troubleshooting of team-defined GSE to OBC communication simulations using UART/CAN and Docker | Generally Okay | Tested communication through Docker containers, inspected logs, and validated UART command transmission. |
| **Gemini** | Elmoataz Abdellah | Drafting D# diagrams | Generally Okay | Took the AI response and updated/expanded on the diagrams to validate with crew. |
| **Gemini** | Elmoataz Abdellah | Document structure templating | Generally Okay | Used as a starting point to expand on the document; template verified through implementation. |
| **Gemini** | Elmoataz Abdellah, Matthew Goldsberry, Caden O'Leary, Seunghun Lee | Trade study search expansion | Generally Okay | Took all information and utilized AI as a collaborative tool to research all topics and hardware components; all results were subject to human review. |

### Team Member Authorship & Engineering Ownership Affirmations
- **Matthew Goldsberry** (OBC Team Lead / Data Processor Owner): *"I confirm that the HABSat-1 OBC system architecture, data model, requirement priorities, and design rationale are our team's own original engineering work."* — **Signed:** Matthew Goldsberry
- **Caden O'Leary** (OBC Documentation, Comms & Secondary Payload Owner): *"I confirm that the HABSat-1 OBC system architecture, data model, requirement priorities, and design rationale are our team's own original engineering work."* — **Signed:** Caden O'Leary
- **Elmoataz Abdellah** (OBC QA / Test, ADCS Comms & Ground Database Owner): *"I confirm that the HABSat-1 OBC system architecture, data model, requirement priorities, and design rationale are our team's own original engineering work."* — **Signed:** Elmoataz Abdellah
- **Seunghun Lee** (OBC Developer / Architect, Storage & Power Owner): *"I confirm that the HABSat-1 OBC system architecture, data model, requirement priorities, and design rationale are our team's own original engineering work."* — **Signed:** Seunghun Lee
- **Kristen Griessman** (OBC Security, Imager Adapter & Ground API Schema Owner): *"I confirm that the HABSat-1 OBC system architecture, data model, requirement priorities, and design rationale are our team's own original engineering work."* — **Signed:** Kristen Griessman
