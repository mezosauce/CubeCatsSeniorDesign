# CS5001 Design Notebook — Seunghun Lee

**Fall 2026 · HABSat-1 Flight Software · OBC Developer / Architect**

## Weekly Entries

### Week 1 (Aug 24 to Sep 1, 2026)

- **Hours**: 1
- **Entry Type**: Reconstructed from Assignment 1 schedule and team notebook.
- **Work Completed**: The semester opened with the professional biography assignment and initial team formation. The shared record gives no individual completion date for my biography.
- **Decisions Made**: The project scope was still open.
- **Blockers**: Team membership and project selection were pending.

### Week 2 (Sep 2 to Sep 8, 2026)

- **Hours**: 4
- **Entry Type**: Reconstructed from Sep 8 meeting minutes.
- **Work Completed**: I attended the kickoff meeting to discuss the HABSat-1 on-board computer (OBC), confirm team membership, and plan the first project deliverable.
- **Decisions Made**: We selected HABSat-1 OBC flight software and scheduled Tuesday lab sessions and Wednesday team meetings.
- **Blockers**: We still needed a faculty advisor.

### Week 3 (Sep 9 to Sep 15, 2026)

- **Hours**: 7
- **Entry Type**: Reconstructed from Sep 13 and 15 minutes and team contract.
- **Work Completed**: I discussed project constraints with the team. At the advisor meeting, we examined why LEOPARDSat used a state machine and discussed the trade studies needed for our software and processor choices.
- **Decisions Made**: Dr. Hawkins agreed to supervise the project. My role was OBC Developer / Architect, covering hardware and software interfaces.
- **Blockers**: A possible processor change was still under discussion.

### Week 4 (Sep 16 to Sep 22, 2026)

- **Hours**: 3
- **Entry Type**: Reconstructed from Sep 16 minutes and Assignment 3.
- **Work Completed**: I joined the Assignment 3 working session as Kristen joined the team. We reviewed the remaining assignment work and discussed what a possible second payload from MyRadar could mean for the mission.
- **Decisions Made**: No decision on adding the payload was recorded.
- **Blockers**: The secondary payload was still unconfirmed.

### Week 5 (Sep 23 to Sep 29, 2026)

- **Hours**: 10
- **Entry Type**: Reconstructed from Sep 23 and 27 minutes.
- **Work Completed**: I worked with the team on user stories and discussed whether backup power could keep the computer running through a power interruption. At the mission operations session, we traced data flow across operating modes and reviewed the watchdog architecture and L4 requirements.
- **Decisions Made**: We drafted the system and watchdog architectures for the next design assignment.
- **Blockers**: The rechargeable backup power option still needed investigation.

### Week 6 (Sep 30 to Oct 6, 2026)

- **Hours**: 12
- **Entry Type**: Reconstructed from Sep 30 and Oct 6 minutes.
- **Work Completed**: I participated in the block diagram and data flow review. We used the component responsibility and interface specification tables to describe which component handled each operation. On Oct 6 we reviewed the core algorithms and first API contract.
- **Decisions Made**: The team selected the F′ framework and EnduroSat board and established the first version of the APIs.
- **Blockers**: The D1 diagrams and API contract still needed a final review.

### Week 7 (Oct 7 to Oct 13, 2026)

- **Hours**: 8
- **Entry Type**: Reconstructed from Oct 7 minutes and Assignment 6.
- **Work Completed**: I joined the D1 working session to review the subsystem diagrams alongside the API contract before the Oct 8 deadline.
- **Decisions Made**: We settled the D1 diagrams for Assignment 6.
- **Blockers**: No blocker was recorded for this meeting.

### Week 8 (Oct 14 to Oct 20, 2026)

- **Hours**: 10
- **Entry Type**: Reconstructed from Oct 14 and 20 minutes and D2 peer review.
- **Work Completed**: I took part in the D2 review of error handling, edge cases, and requirements traceability. The peer review assigned me a correction to the Payload / Data Storage diagram so readers could locate MRAM and identify its bus interface. On Oct 20 we revisited the drawings and examined processor options.
- **Decisions Made**: My design position was that the Payload / Data Storage diagram should show both the MRAM block and its bus connection. A memory block alone tells the reader where data is stored, but leaves the access path unclear. The team also identified an STM32 development board as a candidate.
- **Blockers**: The MRAM diagram correction was due Oct 21. The review table records the assignment but gives no completion date.

### Week 9 (Oct 21 to Oct 27, 2026)

- **Hours**: 4
- **Entry Type**: Reconstructed from Oct 27 minutes and Assignment 8 work breakdown.
- **Work Completed**: I reviewed the implementation schedule, milestones, risk register, and effort estimates with the team. My planned work included characterizing imager SPI throughput, specifying frame layout, and designing storage buffering and file chunking.
- **Decisions Made**: For my imager and storage tasks, my position was that the buffer design should account for measured SPI write throughput. If frames arrive faster than storage can accept them, the backlog grows. This is why I treated throughput measurement and buffer design as linked tasks in the spring plan.
- **Blockers**: Maximum sustained write throughput remained a measurement task for implementation.

### Week 10 (Oct 28 to Nov 3, 2026)

- **Hours**: 8
- **Entry Type**: Reconstructed from Oct 28 and Nov 3 minutes and Assignments 9 and 10.
- **Work Completed**: I joined the requirements review covering functional and nonfunctional requirements, interface constraints, and the traceability matrix. At the next meeting we reviewed the test environment, pass/fail criteria, and presentation draft.
- **Decisions Made**: The team settled the L4 requirements for Assignment 9.
- **Blockers**: No specific blocker was recorded in either meeting.

### Week 11 (Nov 4 to Nov 10, 2026)

- **Hours**: 3
- **Entry Type**: Reconstructed from Nov 10 minutes and Assignment 11 AI-use disclosure.
- **Work Completed**: I participated in the privacy, security, licensing, and attribution review. Our disclosure documents two of my earlier hands-on contributions. I ran KiCad’s electrical rules check on the prototype schematic and consulted the club’s electrical engineers. For the ground support equipment (GSE) to OBC simulation, I tested the Docker containers, inspected their logs, and verified UART command transmission. The simulation also included CAN. The recorded transmission check was for UART.
- **Decisions Made**: We documented how implementation assistance was used and how the resulting work was checked.
- **Blockers**: The disclosure gives no separate work dates or durations for these prototype tests.

### Week 12 (Nov 11 to Nov 17, 2026)

- **Hours**: 2
- **Entry Type**: Reconstructed from Nov 17 minutes and presentation run sheet.
- **Work Completed**: I participated in the presentation working session. We reviewed the slide sequence, speaking times, recording plan, and rehearsal log ahead of the Nov 18 deliverables.
- **Decisions Made**: We organized the recording around a timed slide outline and run sheet.
- **Blockers**: No specific blocker was recorded.

### Week 13 (Nov 18 to Nov 24, 2026)

- **Hours**: 1
- **Entry Type**: Reconstructed from Nov 19 minutes and advisor feedback log.
- **Work Completed**: I attended the slide review with Dr. Hawkins. One concrete hardware correction was to show the connection from the power computer to MRAM on the D0 diagram. The feedback log credits Matthew with that edit. We also discussed what should happen when the imager buffer fills.
- **Decisions Made**: The team accepted the diagram correction and deferred the imager overflow strategy to implementation.
- **Blockers**: Imager overflow handling and the uplink/downlink encryption review remained open.

### Week 14 (Nov 25 to Dec 2, 2026)

- **Hours**: 2
- **Entry Type**: Reconstructed from Assignment 14 and the semester work breakdown.
- **Work Completed**: I compiled this notebook from the team’s meeting records, design reviews, task assignments, and prototype disclosure. For the spring handoff, I identified my open storage and imager tasks, including tracking processed packets in a circular buffer and exercising health reporting during sustained reads and writes.
- **Decisions Made**: The spring plan keeps frame specification, buffer design, file preparation, and load testing as separately verifiable tasks.
- **Blockers**: Imager buffer overflow behavior still needs an implementation decision and a test case.

## Semester Summary

**Semester effort: approximately 75 hours.** The weekly figures reconstruct my time across meetings and individual work, including design review, prototyping, and documentation. The team README records 53.5 hours in dated entries. Those entries overlap with this broader account and should not be added to the 75 hours. The additional 21.5 hours are a retrospective allowance for work beyond the dated log.

My fall work focused on how the flight software would interact with the hardware. I participated in architecture and interface reviews, took responsibility for clarifying the MRAM interface in the storage design, and checked parts of the prototype using KiCad and a Docker-based GSE–OBC simulation. The UART test verified that a ground command could be transmitted in the simulated setup. My spring assignments extend that work to imager throughput and frame layout, storage buffering and file preparation, high-I/O health reporting, and on-orbit software recovery.


