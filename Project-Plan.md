
# Quiet Care — Project Plan

**Module:** LZSCC.241 — Human-Computer Interaction  
**Project:** #5 — Quiet Care (Modified)  
**Format:** Browser-based interactive smart-home simulation  
**Last updated:** 21 December 2026  
**Status:** Development and evaluation completed; final submission in preparation.

## 1. Project Overview

Quiet Care investigates how different smart-home monitoring and notification designs affect user behaviour, trust, perceived intrusiveness and autonomy.

The project evolved from an automated resident simulation with a caregiver dashboard into an interactive experience where participants directly control the resident.

## 2. Research Questions

The original research question focused on how smart-home alerts could help carers identify and respond to risks involving older adults living independently.

Following lecturer feedback and prototype development, the project adopted a resident-centred approach.

The final research questions investigate:

- The effect of different notification designs on response accuracy, response time and perceived interruption.
- The influence of monitoring on trust and perceived intrusiveness.
- The relationship between privacy, autonomy and safety when selecting monitoring devices.

## 3. Simulation Design

The simulation represents an older adult living independently in a four-room apartment:

- Bedroom
- Bathroom
- Kitchen
- Living room

Participants complete household activities, experience simulated incidents and respond to monitoring alerts across three experimental conditions.

| Condition | Description |
|---|---|
| Home A — Standard | Loud alarms with full monitoring coverage |
| Home B — Calm | Gentle notifications with full monitoring coverage |
| Home C — Custom | Participant-selected monitoring devices and alert preferences |

Further design details are available in [[Design and Prototyping]].

## 4. Development Phases

### Phase 1 — Initial Interactive Prototype

**Status: Completed**

- [x] Design and implement the four-room apartment.
- [x] Implement character movement and collision detection.
- [x] Implement household interactions and day–night cycles.
- [x] Deploy the prototype through GitHub Pages.
- [x] Present the initial prototype on 17 November.

### Phase 2 — Simulation and Incident Development

**Status: Completed**

- [x] Implement participant-controlled daily tasks.
- [x] Define household incidents and simulated sensors.
- [x] Establish incident severity levels.
- [x] Develop incident visuals and response options.

### Phase 3 — Monitoring and Evaluation-Ready Prototype

**Status: Completed**

- [x] Implement three experimental conditions.
- [x] Integrate monitoring devices and notification interfaces.
- [x] Implement customizable monitoring.
- [x] Implement automatic logging and CSV generation.
- [x] Integrate questionnaires.
- [x] Conduct preliminary testing with six participants.
- [x] Present preliminary findings on 1 December.
- [x] Confirm final questionnaires and freeze the prototype.

### Phase 4 — User Evaluation

**Status: Completed**

- [x] Prepare the standardized participant testing protocol.
- [x] Establish participant IDs and testing responsibilities.
- [x] Conduct final participant testing.
- [x] Collect and consolidate quantitative and qualitative data.
- [x] Analyse results and compare experimental conditions.
- [x] Identify key findings and limitations.

### Phase 5 — Final Report and Submission

**Status: Final submission preparation**

- [x] Complete the final presentation.
- [x] Complete the final report and references.
- [x] Complete the recorded demonstration.
- [x] Review individual contributions.
- [x] Complete the final evaluation documentation.
- [ ] Complete the final repository review.
- [ ] Create the final GitHub release.
- [ ] Package all required submission files.
- [ ] Complete official submission on Moodle.

## 5. Evaluation

The evaluation focuses on:

- Response accuracy and response time.
- Notification severity and interruption.
- Trust and perceived intrusiveness.
- Overall usability.
- Monitoring preferences and autonomy.

The original recruitment target was 35 participants, with seven participants allocated to each group member.

The final evaluation produced:

| Measure | Final Result |
|---|---:|
| Identifiable participant sessions | 24 |
| Complete participant sessions | 23 |
| Simulated days | 69 |
| Incident records | 551 |
| Recorded interaction events | 10,732 |

One incomplete session was excluded from the main paired quantitative comparisons.

Although the original recruitment target was not reached, the final evaluation was completed and analysed using the retained dataset.

Detailed methodology, results and limitations are documented in [[User Evaluation]] and [[Final Report]].

## 6. Technology

- HTML5 — application structure.
- CSS — interface styling.
- JavaScript — simulation logic and interactions.
- SVG — apartment and environmental graphics.
- GitHub Pages — prototype deployment.
- GitHub Issues and Project Board — task management.
- CSV — evaluation data storage and export.

All sensors and household incidents are simulated. No physical hardware is required.

## 7. Project Milestones

| Original Target Date | Milestone | Status |
|---|---|---|
| 17 November | Initial interactive prototype presentation | Completed |
| 1 December | Third presentation and preliminary findings | Completed |
| 7 December | Confirm questionnaires and freeze prototype | Completed |
| 9 December | Participant testing | Completed |
| 10 December | Consolidate participant data | Completed |
| 12 December | Initial analysis and visualizations | Completed |
| 14 December | Finalize presentation slides | Completed |
| 15 December | Final presentation | Completed |
| 17 December | Internal completion deadline | Core deliverables completed |
| 18 December | Original official submission deadline | Subject to Moodle confirmation |

These dates represent the original project milestones rather than verified completion dates for every individual task.

## 8. Final Deliverables

| Deliverable | Status |
|---|---|
| Functional simulation prototype | Completed |
| Source code | Completed |
| Final participant evaluation | Completed |
| Quantitative analysis | Completed |
| Qualitative analysis | Completed |
| Final presentation | Completed |
| Final nine-page report | Completed |
| Recorded demonstration | Completed |
| Final GitHub release | Pending |
| Final coursework submission | Pending |

## Related Documentation

- [[Weekly Progress Logs]]
- [[Team Roles and Contributions]]
- [[Research and Requirements]]
- [[Design and Prototyping]]
- [[User Evaluation]]
- [[Final Report]]
- [[Meeting Notes and Decisions]]

## Project Links

- [Live Prototype](https://zeyadzido1-alt.github.io/HCI_GP_AB1/)
- [GitHub Repository](https://github.com/zeyadzido1-alt/HCI_GP_AB1)
- [GitHub Issues](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues)
- [Project Board](https://github.com/users/zeyadzido1-alt/projects/1)
