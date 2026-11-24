
# Quiet Care — Project Plan

## 1. Project Overview

**Module:** LZSCC.241 — Human-Computer Interaction  
**Project:** #5 — Quiet Care (Modified)  
**Format:** Browser-based interactive smart-home simulation  

Quiet Care is an interactive simulation designed to investigate how carers identify and respond to potential safety incidents involving older adults living alone.

Following positive lecturer feedback, the group prioritized the development of the home simulation before introducing monitoring functionality, severity-based alerts and caregiver interactions.

## 2. Research Question

How effectively can a smart-home system use severity-based alerts to help carers identify and respond to risks involving older adults living alone, while maintaining trust and minimizing intrusiveness?

## 3. Simulation Design

The simulation represents an older adult living in a four-room apartment:

- Bedroom
- Bathroom
- Kitchen
- Living room

**Proposed automated daily routine:** Wake up → Bathroom → Prepare breakfast → Eat → Wash hands → Relax → Sleep.

Randomly selected household incidents will occur during the simulation. These incidents will be detected through simulated sensors and communicated to participants through severity-based alerts.

The final prototype should allow participants to identify potential risks, interpret alerts and select appropriate responses.

## 4. Development Phases

### Phase 1 — Initial Interactive Prototype

**Status: Completed**

- [x] Design and implement the four-room apartment.
- [x] Represent the older resident visually.
- [x] Implement interactive character movement.
- [x] Implement collision detection.
- [x] Implement sleeping and waking interactions.
- [x] Introduce day, sunset and night cycles.
- [x] Deploy the prototype through GitHub Pages.
- [x] Present the initial prototype on 17 November.

[Access the current prototype](https://zeyadzido1-alt.github.io/HCI_GP_AB1/)

### Phase 2 — Automated Simulation and Incident Development

**Target: 29 November 2026**

- [ ] Automate the resident's daily routine.
- [ ] Finalize household incident definitions.
- [ ] Define simulated sensors for each incident.
- [ ] Establish incident severity levels.
- [ ] Develop visual representations of household incidents.
- [ ] Review implementation requirements against evaluation objectives.

### Phase 3 — Monitoring and Evaluation-Ready Prototype

**Target: 6 December 2026**

- [ ] Integrate randomized household incidents.
- [ ] Implement severity-based alerts.
- [ ] Implement caregiver monitoring functionality.
- [ ] Introduce appropriate response options.
- [ ] Implement automatic interaction and response logging.
- [ ] Integrate and test all essential functionality.
- [ ] Conduct preliminary usability testing.

The complexity of the monitoring interface will depend on the remaining development time. Functionality directly supporting the research question will take priority over additional visual features.

### Phase 4 — User Evaluation

**Target: 13 December 2026**

- [ ] Finalize the participant testing protocol.
- [ ] Prepare participant instructions and consent materials.
- [ ] Conduct a pilot evaluation.
- [ ] Recruit and test at least five participants.
- [ ] Collect quantitative and qualitative data.
- [ ] Analyse evaluation results.
- [ ] Identify usability issues and potential improvements.

### Phase 5 — Final Report and Submission

**Internal target: 17 December 2026**

- [ ] Complete the final presentation.
- [ ] Document the design and implementation process.
- [ ] Present and discuss evaluation findings.
- [ ] Discuss limitations and future improvements.
- [ ] Finalize the report and references.
- [ ] Review individual contributions.
- [ ] Finalize the source code and GitHub documentation.
- [ ] Complete the official submission.

## 5. Evaluation

Participants will act as carers responding to simulated household incidents.

The evaluation will focus on:

- Response accuracy.
- Response time.
- Perceived appropriateness of alert severity.
- Trust in the monitoring system.
- Perceived intrusiveness.
- Overall usability.

We aim to recruit at least five participants, with a preferred target of ten where feasible.

The detailed methodology, participant instructions, data collection procedures and evaluation results will be documented in the [[User Evaluation]] page.

## 6. Technology

The prototype uses:

- HTML — application structure.
- CSS — interface styling and visual presentation.
- JavaScript — simulation logic, interactions and event handling.
- SVG — apartment, character and environmental graphics.
- GitHub Pages — browser-based prototype deployment.
- GitHub Issues and Project Board — task management.

All household sensors and incidents will be simulated. No physical sensors or additional hardware are required.

## 7. Project Priorities

Given the remaining development time, the group will prioritize:

1. A functional automated simulation.
2. Realistic household incidents.
3. Clear severity-based alerts and response options.
4. Reliable evaluation data collection.
5. Participant testing and analysis.
6. Final report and documentation.

Additional features and visual improvements will be considered only where they do not compromise these priorities.

---

**Related documentation:**

- [[Weekly Progress Logs]]
- [[Team Roles and Contributions]]
- [[Research and Requirements]]
- [[Design and Prototyping]]
- [[User Evaluation]]
- [[Meeting Notes and Decisions]]

**Project management:**

- [GitHub Issues](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues)
- [Project Board](https://github.com/users/zeyadzido1-alt/projects/1)
