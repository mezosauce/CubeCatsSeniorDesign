# CS5001 Design Notebook

## Weekly Entries

### Week 1 (Aug 24 to Sep 1, 2026)

- **Hours**: 1.0 hours
- **Entry Type**: Reconstructed (from assignments)
- **Work Completed**: Completed Assignment 1 (Professional Biography).
- **Decisions Made**: N/A
- **Blockers**: Pending finalization of formal senior design team roster and faculty advisor assignment.

### Week 2 (Sep 2 to Sep 8, 2026)

- **Hours**: 4.5 hours (3.0 hr team meeting on 09/08 + 1.5 hr individual work)
- **Entry Type**: Reconstructed (from 09/08/2026 meeting minutes and Assignment 2 milestone)
- **Work Completed**: Attended the 09/08 initial project planning meeting. Drafted the HABSat-1 Flight Software topic statement and Assignment 2 project description establishing core Command and Data Handling (CDH) and autonomous flight state goals. Documented lessons learned from the previous CubeCats LEOPARDSat-1 mission (steep onboarding curve, lack of an off-hardware software test suite, monolithic state machine complexity, and missing hardware setup guides) to shape HABSat-1 OBC goals.
- **Decisions Made**: Officially selected the HABSat-1 OBC flight software project, established weekly CubeCats lab sessions on Tuesdays (6:00 to 8:00 PM), and set recurring senior design team meetings on Wednesdays after class.
- **Blockers**: Faculty advisor identification and confirmation required prior to Assignment 3 submission.

### Week 3 (Sep 9 to Sep 15, 2026)

- **Hours**: 7.5 hours (3.0 hr meeting on 09/13 + 3.0 hr meeting on 09/15 + 1.0 hr drafting)
- **Entry Type**: Reconstructed (from 09/13 and 09/15 meeting minutes and Assignment 3)
- **Work Completed**: Drafted the Team Contract v1.0 (taking on the OBC Team Lead / Coordinator role) and Constraints Essay. Met with Dr. Will Hawkins III on 09/15 to review LEOPARDSat-1 state-machine lessons, trade study workload, and potential CPU options.
- **Decisions Made**: Selected Economic, Professional, Legal, and Security as the four primary project constraint areas (CON-01 through CON-10). Secured Dr. Will Hawkins III as faculty advisor (approved via email on 09/15/2026). Established consensus-driven decision making with PR review requirements.
- **Blockers**: Evaluating trade study directions between RTOS and state machine architectures.

### Week 4 (Sep 16 to Sep 22, 2026)

- **Hours**: 5.5 hours (2.0 hr meeting on 09/16 + 2.0 hr meeting on 09/22 + 1.5 hr research/drafting)
- **Entry Type**: Reconstructed (from 09/16 and 09/22 meeting minutes)
- **Work Completed**: Signed and finalized Assignment 3 on 09/16 and onboarded new team member Kristen Griessman as OBC Security Owner. On 09/22, met with Dr. Hawkins and conducted framework trade studies across NASA F', cFS, FreeRTOS, and Zephyr. Began drafting initial L4 OBC requirements and evaluated privileged command authentication, and ADCS-GPS interaction.
- **Decisions Made**: Officially selected an RTOS architecture over a pure state machine to avoid LEOPARDSat-1's complexity bottleneck. Agreed to design a backup Power Computer-to-Telemetry Radio failover link and require authentication/encryption on privileged commands.
- **Blockers**: Unconfirmed secondary payload candidate (MyRadar), leaving secondary interface requirements tentative.

### Week 5 (Sep 23 to Sep 29, 2026)

- **Hours**: 9.5 hours (2.0 hr meeting on 09/23 + 4.0 hr mission ops session on 09/27 + 2.0 hr OBC meeting on 09/29 + 2.0 hrs drafting documents from mission ops meeting)
- **Entry Type**: Reconstructed (from 09/23, 09/27, and 09/29 meeting minutes and Assignment 4)
- **Work Completed**: Completed Assignment 4 (stakeholder classification, user stories US-01 through US-04, use case UC-01, and acceptance criteria AC-01.1 through AC-01.3). Worked through the 4-hour mission operations planning session with the Chief Engineer of the project on 09/27 covering system architecture, operational modes, data flows, and L4 requirements. Refined system architecture interfaces on 09/29.
- **Decisions Made**: Drafted the initial system and finalized core user stories and operational modes, and updated subsystem interface definitions across the architecture diagrams.
- **Blockers**: Balancing hardware backup power feasibility while aligning L4 OBC requirements with evolving subsystem boundaries.

### Week 6 (Sep 30 to Oct 6, 2026)

- **Hours**: 9.0 hours (3.0 hr meeting on 09/30 + 3.0 hr meeting on 10/06 + 3.0 hr drafting)
- **Work Completed**: Completed Assignment 5 (D0 High-Level System Design: data/power block diagrams, protocol lines, component responsibility tables with ownership of Main Computer and Data Processor, interface specification tables, data flow diagrams, and ADRs 001 to 004). Started Assignment 6 (D1 Detailed Design) on 10/06, defining the Pass Execution Sequencer algorithm, V1 CAN/UART/SPI/GPIO API contracts, and technology justifications.
- **Decisions Made**: Accepted ADR-001 (dedicated Data Processor), ADR-002 (direct S-Band downlink from Data Processor), ADR-003 (CAN bus for Imager Adapter), and ADR-004 (EPS-to-UHF backup failover). Selected NASA F' (Apache 2.0) and the existing EnduroSat OBC Type I board ($0 project cost) as the flight software and hardware baseline.
- **Blockers**: High-bandwidth payload processing risked saturating the primary OBC prior to approving the dedicated Data Processor split (ADR-001).

### Week 7 (Oct 7 to Oct 13, 2026)

- **Hours**: 10.0 hours (3.0 hr meeting on 10/07 + 3.0 hr meeting on 10/13 + 4.0 hr drafting)
- **Entry Type**: Reconstructed (from 10/07 and 10/13 meeting minutes, Assignment 6, and Assignment 7)
- **Work Completed**: Finalized Assignment 6 (D1 diagrams, non-relational embedded data store rationale, Build-vs-Reuse table, and subsystem API contracts). On 10/13, met with Dr. Hawkins reviewed the high-level design and worked on Assignment 7 (D2 subsystem diagrams, edge-case and error-handling catalog, requirements traceability table, and design rationale).
- **Decisions Made**: Added explicit command source/destination tagging for Power and Main Computer frames per advisor feedback. Choose a centralized event-driven pass sequencer on the Main Computer over direct ADCS-to-Imager triggering, static command queuing over dynamic heap allocation, and ground-verified image buffer purging.
- **Blockers**: Aligning terminology between D1 API contracts and D2 component diagrams across subsystem edge cases.

### Week 8 (Oct 14 to Oct 20, 2026)

- **Hours**: 5.5 hours (2.0 hr meeting on 10/14 + 2.0 hr meeting on 10/20)
- **Entry Type**: Reconstructed (from 10/14 and 10/20 meeting minutes and D2 peer review notes)
- **Work Completed**: Finalized Assignment 7 (D2 design and peer review notes) on 10/14 and reviewed peer teams' architectures. On 10/20, researched CPU/MCU development boards for hardware-in-the-loop (HITL) testing, verified existing EnduroSat/STM32 hardware availability, and began addressing peer review action items (including missing legends, Battery-to-Monitor links, MRAM storage block, and UART watchdog coverage).
- **Decisions Made**: Identified and selected an STM32 development board for off-target/HITL testing. Logged four must-fix peer review action items, taking direct ownership of Action #4 (defining UART timeout watchdog and recovery handler logic).
- **Blockers**: Pending updates to D2 diagrams for MRAM storage blocks and dynamic UART watchdog logic before technical spec lock.

### Week 9 (Oct 21 to Oct 27, 2026)

- **Hours**: 4.0 hours (2.0 hr meeting on 10/27 + 2.0 hr individual planning/watchdog spec)
- **Entry Type**: Reconstructed (from 10/27 meeting minutes, Assignment 8, and Peer Review Action #4)
- **Work Completed**: Completed Peer Review Action #4 (UART timeout watchdog and recovery handler specification). Collaborated on Assignment 8 (27-task Work Breakdown Structure, Spring 2027 milestones and timeline, effort matrix allocating 108 hours to my Main Computer and Data Processor tasks, and FMEA risk register).
- **Decisions Made**: Scoped Phase 1 Spring 2027 development around static memory buffers (Task 001), Chlorophyll Index processing (Task 003), Data Processor health API (Task 004), CAN bus latency validation (Task 005), and IPC serialization load testing (Task 027).
- **Blockers**: Workload imbalances across the Spring effort matrix required formalizing a dynamic balancing and test harness plan.

### Week 10 (Oct 28 to Nov 3, 2026)

- **Hours**: 11.0 hours (2.0 hr meeting on 10/28 + 3.0 hr meeting on 11/03 + 6.0 hr drafting requirements)
- **Entry Type**: Reconstructed (from 10/28 and 11/03 meeting minutes, Assignment 9, and Assignment 10)
- **Work Completed**: Authored L3 and L4 requirements based on baseline design decisions for the overall CubeCats system documentation. Finalized Assignment 8 and compiled Assignment 9 (Requirements Document v1.0 and Technical Specification Document v1.0) on 10/28, mapping L0 to L4 requirements (L3-OBC-129 to 176, L4-OBC-185 to 268) and CON-01 to CON-10 into a unified traceability matrix. On 11/03, completed Assignment 10 (Test and Validation Plan: 4-layer test pyramid, measurable success criteria, and 182 mapped test cases TC-001 through TC-310) and drafted the presentation slide deck.
- **Decisions Made**: Formally opted out of MoSCoW prioritization in favor of standard aerospace modal verbs ("shall" / "should"). Standardized ASCON-AEAD128 framing and 255-byte max encrypted packet schema.
- **Blockers**: Open system parameters (NAND flash sizing, power/mass budgets, secondary payload protocol) pending input from adjacent subteams.

### Week 11 (Nov 4 to Nov 10, 2026)

- **Hours**: 2.5 hours (1.0 hr meeting on 11/10 + 1.0 hr requirements cleanup)
- **Entry Type**: Reconstructed (from 11/10 meeting minutes and Assignment 11 milestone)
- **Work Completed**: Attended the 11/10 team meeting and contributed to Assignment 11 (Ethics and Responsible-Use Statement), covering privacy and remote sensing compliance (NOAA/FCC/ITAR/EAR), telecommand security posture (ASCON-AEAD128 and key isolation), open-source licensing summaries (Apache 2.0, MIT, BSD-3, CC0), attribution list, and generative AI-use disclosure.
- **Decisions Made**: Documented strict adherence to public-domain/open-source licenses and confirmed that flight cryptographic keys will never be committed to Git repositories.
- **Blockers**: None.

### Week 12 (Nov 11 to Nov 17, 2026)

- **Hours**: 3.0 hours (1.0 hr meeting on 11/17 + 1.0 hr deck work/rehearsal prep)
- **Entry Type**: Reconstructed (from 11/17 meeting minutes and Assignments 12/13 milestones)
- **Work Completed**: Attended the 11/17 meeting to finalize the oral presentation slide deck, speaker timings, recording plan, run sheet, and rehearsal log for Assignments 12 and 13.
- **Decisions Made**: Finalized speaker assignments and pacing across architecture, requirements, verification, and Spring 2027 implementation milestones.
- **Blockers**: Advisor availability constraints prior to presentation due date, delaying formal slide feedback collection.

### Week 13 (Nov 18 to Nov 24, 2026)

- **Hours**: 2.5 hours (1.0 hr advisor meeting on 11/19 + 1.5 hr revisions/recording)
- **Entry Type**: Reconstructed (from 11/19 meeting minutes)
- **Work Completed**: Met with Dr. Hawkins on 11/19 to review the presentation slides, discuss imager buffer overflow handling, general packet structures, and public/private key management for on-orbit software updates. Updated the D0 diagram and finalized presentation deliverables.
- **Decisions Made**: Added an explicit connection line from the Power Computer to MRAM in the D0 diagram.
- **Blockers**: Managing tight turnaround times between post-deadline advisor feedback and recording finalized presentation deliverables.

### Week 14 (Nov 25 to Dec 2, 2026)

- **Hours**: 3.5 hours (reconciliation, report assembly, and individual documentation)
- **Entry Type**: Reconstructed (final report assembly week)
- **Work Completed**: Reconciled requirement IDs, component names, and test case IDs across the Requirements Document, D0/D1/D2 diagrams, Technical Specification, and Test Plan. And completed the personal Design Notebook, Self-Assessment Essay, and Team/Self Assessment for Assignment 14.
- **Decisions Made**: Locked the Fall 2026 design baseline (cs5001-final tag) as the handoff specification for Spring 2027 prototype implementation.
- **Blockers**: Coordinating final advisor assessment form collection (Assignment 15) ahead of the deadline.

## Semester Summary

- **Total Hours**: 78.5 hours (52.5 hours logged in documented team/advisor meetings + 26.0 hours of individual design, specification, review, and documentation work)

Throughout Fall 2026, I served as the OBC Team Lead (Coordinator) for the On-Board Cats team, guiding the HABSat-1 flight software architecture from initial project scoping through a complete, PDR-ready baseline while ensuring continuous alignment with interdisciplinary satellite teams. Building on critical lessons learned from LEOPARDSat-1, our team transitioned from a monolithic state machine to a deterministic FreeRTOS and NASA F' architecture running on the EnduroSat OBC Type I board paired with a dedicated RP2350 Data Processor (ADR-001/002). My primary technical efforts focused on defining the Main Computer and Data Processor architectures, specifying CAN/UART/SPI interface contracts, and authoring the L0 to L4 requirements to substantiate our design choices. All 14 weekly entries above were reconstructed from our shared Senior Design Notebook, meeting minutes, and submitted project deliverables.
