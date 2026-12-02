# CS5001 Design Notebook — Caden O'Leary

## Weekly Entries

### Week 1 (Aug 24 to Sep 1, 2026)

- **Hours**: 1.0 hours (1.0 hr individual work)
- **Entry Type**: Reconstructed (from assignment schedule)
- **Work Completed**: Completed Assignment 1 (Professional Biography) and initial course onboarding.
- **Decisions Made**: N/A
- **Blockers**: Pending finalization of formal senior design team roster and faculty advisor assignment.

### Week 2 (Sep 2 to Sep 8, 2026)

- **Hours**: 4.5 hours (3.0 hr team meeting on 09/08 + 1.5 hr individual onboarding/repo prep)
- **Entry Type**: Reconstructed (from 09/08/2026 meeting minutes and Assignment 2)
- **Work Completed**: Attended the 09/08 initial project planning meeting (6:00–9:00 PM) as Note Taker. Contributed to initial project scoping, semester scheduling, team verification, and Assignment 2 topic selection for the HABSat-1 On-Board Computer (OBC) flight software.
- **Decisions Made**: Selected the HABSat-1 OBC flight software project; established Tuesday 6:00–9:00 PM CubeCats lab sessions and Wednesday post-class senior design team meetings; assumed the Note Taker and documentation coordination role.
- **Blockers**: Faculty advisor not yet selected ahead of Assignment 3.

### Week 3 (Sep 9 to Sep 15, 2026)

- **Hours**: 8.5 hours (3.0 hr meeting on 09/13 + 3.0 hr meeting on 09/15 + 2.5 hr individual drafting and git commits)
- **Entry Type**: Reconstructed (from 09/13 and 09/15 meeting minutes, git history, and Team Contract v1.0)
- **Work Completed**: Pushed personal biography (`Bios/CadenOLeary.md`) to the repository on 09/09. Attended the 09/13 design constraints planning meeting (8:00–11:00 PM) and pushed `Constraints_Essay.md` along with updates to `Project-Description.md`. Attended the 09/15 supervisor selection meeting (6:00–9:00 PM) with Dr. William Hawkins III and signed Team Contract v1.0 as OBC Documentation Owner.
- **Decisions Made**: Selected Economic, Professional, Legal, and Security as the four primary constraint domains (`CON-01` through `CON-10`); formalized OBC Documentation Owner responsibilities (design report, notebook consistency, submission formatting); confirmed Dr. William Hawkins III as faculty advisor.
- **Blockers**: Pending onboarding of a fifth team member and evaluating RTOS vs. state machine trade study directions.

### Week 4 (Sep 16 to Sep 22, 2026)

- **Hours**: 5.5 hours (2.0 hr meeting on 09/16 + 2.0 hr meeting on 09/22 + 1.5 hr documentation updates)
- **Entry Type**: Reconstructed (from 09/16 and 09/22 meeting minutes and git history)
- **Work Completed**: Attended the 09/16 meeting (6:00–8:00 PM) as Note Taker, onboarding Kristen Griessman as OBC Security Owner and updating project documentation with advisor approval and new member details. Attended the 09/22 meeting (6:00–8:00 PM) with Dr. Hawkins as Note Taker, reviewing flight software framework trade studies (NASA F', cFS, FreeRTOS, Zephyr, RODOS, VxWorks) and drafting initial L4 requirements.
- **Decisions Made**: Selected a preemptive RTOS (FreeRTOS) over a legacy monolithic state machine architecture; updated team documentation to integrate Cybersecurity Engineering ownership.
- **Blockers**: Unconfirmed secondary payload candidate (MyRadar), leaving secondary payload interface requirements tentative.

### Week 5 (Sep 23 to Sep 29, 2026)

- **Hours**: 6.5 hours (2.0 hr meeting on 09/23 + 2.0 hr meeting on 09/29 + 2.5 hr authoring/pushing `User_Stories.md` and L4 requirements)
- **Entry Type**: Reconstructed (from 09/23 and 09/29 meeting minutes, git history, and Assignment 4)
- **Work Completed**: Attended the 09/23 HW4 meeting (6:00–8:00 PM) as Note Taker and authored/pushed `User_Stories.md` (stakeholder classification, `US-01` through `US-04`, use case `UC-01`, and acceptance criteria `AC-01.1` through `AC-01.3`). Investigated rechargeable coin-cell backup feasibility for RTC/flag retention. Attended the 09/29 OBC working session (6:00–8:00 PM) as Note Taker, refining L4 requirements, operational modes, and CAN/UART interface specifications.
- **Decisions Made**: Finalized core user stories (`US-01` through `US-04`) and `UC-01` acceptance criteria; updated subsystem interfaces on D0 architecture diagrams.
- **Blockers**: Aligning L4 OBC requirements with evolving subsystem boundaries and evaluating hardware backup power feasibility.

### Week 6 (Sep 30 to Oct 6, 2026)

- **Hours**: 8.5 hours (3.0 hr meeting on 09/30 + 3.0 hr meeting on 10/06 + 2.5 hr D0 interface/table documentation)
- **Entry Type**: Reconstructed (from 09/30 and 10/06 meeting minutes and Assignments 5 and 6)
- **Work Completed**: Attended the 09/30 HW5 meeting (6:00–9:00 PM) as Note Taker, completing D0 architecture deliverables (block diagrams, protocol lines, Component Responsibility Table, Interface Specification Table, and data flow diagrams). Attended the 10/06 HW6 meeting (6:00–9:00 PM) as Note Taker, initiating D1 Detailed Design (core algorithms, API contracts, and technology justifications).
- **Decisions Made**: Locked D0 CAN, UART, SPI, and GPIO bus topologies; formally selected NASA F', the existing EnduroSat OBC Type I board, and V1 subsystem API contracts for D1.
- **Blockers**: Mapping consistent interface terminology across D0 block diagrams and D1 API contracts.

### Week 7 (Oct 7 to Oct 13, 2026)

- **Hours**: 9.5 hours (3.0 hr meeting on 10/07 + 3.0 hr meeting on 10/13 + 3.5 hr Draw.io D1 diagramming and D2 prep)
- **Entry Type**: Reconstructed (from 10/07 and 10/13 meeting minutes, git history, and Assignments 6 and 7)
- **Work Completed**: Attended the 10/07 HW6 completion meeting (6:00–9:00 PM) as Note Taker and pushed HW6 D1 diagrams and updated `Design_Diagrams/design_diagrams.drawio` on 10/08. Attended the 10/13 HW7 meeting (6:00–9:00 PM) with Dr. Hawkins as Note Taker, working on D2 diagrams, edge cases/error handling, requirements traceability table, and design rationale.
- **Decisions Made**: Finalized D1 diagrams; adopted explicit command source/destination tagging for Power and Main Computer frames following Dr. Hawkins's review.
- **Blockers**: Reconciling D1 API contract details with D2 component edge cases across subsystems.

### Week 8 (Oct 14 to Oct 20, 2026)

- **Hours**: 7.5 hours (2.0 hr meeting on 10/14 + 2.0 hr meeting on 10/20 + 3.5 hr Draw.io D2 diagramming and peer review revisions)
- **Entry Type**: Reconstructed (from 10/14 and 10/20 meeting minutes, `Peer_Review_Notes.md`, and git history)
- **Work Completed**: Attended the 10/14 HW7 meeting (6:00–8:00 PM) as Note Taker and pushed HW7 D2 diagrams, updated `Design_Diagrams/design_diagrams.drawio`, and peer review feedback. Attended the 10/20 meeting (6:00–8:00 PM) as Note Taker, researching CPU/MCU development boards and pushing updated diagrams incorporating peer review feedback.
- **Decisions Made**: Finalized Assignment 7 (D2) package; identified an STM32 development board for desktop/HITL testing; incorporated peer review fixes into Draw.io diagrams.
- **Blockers**: Addressing all four must-fix peer review action items (subsystem legend, battery-to-monitor link, MRAM block, UART watchdog) before technical specification lock.

### Week 9 (Oct 21 to Oct 27, 2026)

- **Hours**: 4.0 hours (2.0 hr meeting on 10/27 + 2.0 hr WBS/task list and effort matrix drafting)
- **Entry Type**: Reconstructed (from 10/27 meeting minutes, Assignment 8, and `Tasklist.md`)
- **Work Completed**: Attended the 10/27 Assignment 8 meeting (6:00–8:00 PM) as Note Taker, collaborating on the 27-task master list, milestones, timeline, effort matrix, Work Breakdown Structure (WBS), and risk register. Scoped individual Spring 2027 ownership of six tasks across the Power Subsystem, Watchdog Petting, and Ground Station Packet Decoding (Tasks 012–016, Task 025).
- **Decisions Made**: Accepted ownership of Power Subsystem SPI polling/FDIR (`Tasks 012–016`) and Ground Station fragmented `pyld_data` packet decoding (`Task 025`) in the 27-task WBS.
- **Blockers**: Finalizing power and mass budget allocations (`L3-OBC-157`, `L3-OBC-158`, `L3-OBC-164`) with the EPS and Systems teams.

### Week 10 (Oct 28 to Nov 3, 2026)

- **Hours**: 10.5 hours (2.0 hr meeting on 10/28 + 3.0 hr meeting on 11/03 + 5.5 hr compiling/pushing Assignment 9 markdowns, Test Plan, and presentation slides)
- **Entry Type**: Reconstructed (from 10/28 and 11/03 meeting minutes, git history, and Assignments 9 and 10)
- **Work Completed**: Attended the 10/28 Assignment 8/9 meeting (6:00–8:00 PM) as Note Taker and pushed `Requirements_Document.md` and `Technical_Specification.md`. Attended the 11/03 Assignment 10 and presentation meeting (5:00–8:00 PM) as Note Taker, contributing to `Test_Plan.md` (182 test cases across 8 functional groups), updating `Tasklist.md`, and drafting presentation slides 3 and 4 (Abstract, Stakeholders, and User Stories) with timed rehearsal (`Run_Sheet.md`).
- **Decisions Made**: Locked the `L3-OBC-129`–`176` and `L4-OBC-185`–`268` requirements baseline with formal MoSCoW opt-out in favor of aerospace modal verbs (`"shall"` / `"should"`); structured presentation slides 3–4 for the 11/03 rehearsal.
- **Blockers**: Open system questions (`OQ-03`) on final standby/peak power and mass thresholds pending EPS and Systems confirmation.

### Week 11 (Nov 4 to Nov 10, 2026)

- **Hours**: 3.5 hours (1.0 hr meeting on 11/10 + 2.5 hr repo cleanup, PDF uploads, and Assignment 11 drafting)
- **Entry Type**: Reconstructed (from 11/10 meeting minutes, git history, and Assignment 11)
- **Work Completed**: Resolved `Test_Plan.md` merge, fixed header and line spacing inconsistencies, and uploaded assignment PDFs (`HW#3`–`HW#10`) on 11/04. Attended the 11/10 Assignment 11 meeting (5:00–6:00 PM) as Note Taker, contributing to the Ethics and Responsible-Use Statement (privacy summary, security posture, open-source licensing audits, attribution list, and AI-use disclosure).
- **Decisions Made**: Confirmed full open-source licensing compliance (`CON-02`) and standardized repository formatting across assignment PDFs and markdown documents.
- **Blockers**: None.

### Week 12 (Nov 11 to Nov 17, 2026)

- **Hours**: 3.0 hours (1.0 hr meeting on 11/17 + 2.0 hr slide deck finalization and git upload)
- **Entry Type**: Reconstructed (from 11/17 meeting minutes, git history, and Assignments 12 and 13)
- **Work Completed**: Attended the 11/17 Assignments 12 & 13 meeting (5:00–6:00 PM) as Note Taker, finalizing the slide outline, speaker timings, recording plan, run sheet, and rehearsal log. Uploaded presentation files (`Presentation/Draft_Deck.pptx`, `Presentation/Draft_Deck.pdf`, `Presentation/OnBoardCats_Presentation_Final.pdf`) on 11/17.
- **Decisions Made**: Locked the 7 minute 21 second presentation pacing and speaker hand-offs across all 10 slides (owning Slides 3 and 4, plus Fault Handling Q&A).
- **Blockers**: Scheduling conflicts delayed the faculty advisor slide review with Dr. Hawkins until after the initial assignment due date.

### Week 13 (Nov 18 to Nov 24, 2026)

- **Hours**: 4.5 hours (1.5 hr advisor meeting on 11/19 + 3.0 hr slide revisions, feedback/run sheet commits, and missing HW PDF uploads)
- **Entry Type**: Reconstructed (from 11/19 meeting minutes, `Presentation/Advisor_Feedback.md`, and git history)
- **Work Completed**: Attended the 11/19 advisor review meeting (1 hr 30 min) with Dr. Hawkins as Note Taker. Logged feedback and completed Slide 3 (condensed abstract) and Slide 4 (removed extra top-right box) revisions. Updated `Presentation/Advisor_Feedback.md`, finalized `Presentation/Run_Sheet.md`, and uploaded remaining homework PDFs (`HW#12.pdf`).
- **Decisions Made**: Condensed the Slide 3 abstract for visual clarity while preserving assignment format requirements; logged open follow-up items for uplink/downlink encryption review with Dr. Hawkins.
- **Blockers**: Post-deadline turnaround for advisor feedback and open follow-up items on uplink/downlink encryption and imager buffer overflow handling.

### Week 14 (Nov 25 to Dec 2, 2026)

- **Hours**: 5.5 hours (3.5 hr `README.md` report assembly/revisions + 2.0 hr personal design notebook and Assignment 14 closeout)
- **Entry Type**: Reconstructed (final report assembly week)
- **Work Completed**: Authored and uploaded the root `README.md` final report on 11/25 with the linked 10-section Table of Contents, relative GitHub pathing, chronological meeting notes, and requirements traceability matrix. Reconciled final Fall 2026 documentation and completed personal Design Notebook (`notebooks/oleary_notebook.md`) and Assignment 14 closeout deliverables.
- **Decisions Made**: Standardized all repository links in `README.md` to relative paths for GitHub hosting and finalized the Fall 2026 documentation baseline for Spring 2027 handoff.
- **Blockers**: Coordinating final advisor assessment form collection (Assignment 15) and team self-assessment essay insertions into `README.md`.

## Semester Summary

- **Total Hours**: 82.5 hours (45.5 hours logged in documented team/advisor meetings + 37.0 hours of individual design, diagramming, specification, and documentation work)

Throughout Fall 2026, I served as the OBC Documentation Owner for the On-Board Cats team, maintaining design report consistency, recording minutes across nearly all weekly team and advisor meetings, and authoring core repository deliverables for the HABSat-1 On-Board Computer flight software. My primary technical contributions focused on stakeholder and user story modeling (`User_Stories.md`), D1 and D2 Draw.io architecture diagrams, requirements and test plan compilation, presentation materials, and assembling the unified root `README.md` report while scoping my Spring 2027 implementation tasks around the Power Subsystem, hardware watchdog petting, and Ground Station packet decoding (`Tasks 012–016` and `Task 025`). All 14 weekly entries above were reconstructed after the fact from our shared Senior Design Notebook, meeting minutes, git commit history, and submitted project deliverables.
