
# Design and Prototyping

## Initial Design Concept

The original concept consisted of an animated four-room apartment alongside a caregiver monitoring dashboard. The apartment would represent an older adult's daily routine, while the dashboard would display household incidents, sensor alerts and response options.

## Initial Design Decisions

Following positive lecturer feedback, the group decided to prioritize the apartment simulation before developing the monitoring dashboard.

This allowed the group to establish the simulation environment and its underlying functionality before introducing more complex monitoring and interaction features.

## First Interactive Prototype — 17 November 2026

The first prototype was developed using HTML, CSS, JavaScript and SVG graphics.

Implemented features included:

- Isometric apartment containing four rooms.
- Interactive character movement using keyboard controls.
- Collision detection to prevent movement through obstacles.
- Sleeping and waking interactions.
- Day, sunset and night cycles.
- Simulation session tracking and a results screen.

The prototype was deployed using GitHub Pages and presented during the second project presentation.

## Design Evolution

During development, the project evolved from an automated resident simulation towards a participant-controlled smart-home experience.

Participants directly control the resident, complete daily household tasks, experience incidents and respond to monitoring alerts.

This approach allows us to evaluate how different monitoring interfaces affect user behaviour, perceived interruption, trust and autonomy.

## Current Prototype — December 2026

The current prototype contains three experimental conditions.

| Condition | Design | Purpose |
|---|---|---|
| Home A — Standard | Prominent red alerts and intrusive notification presentation. | Establish a baseline for comparison. |
| Home B — Calm | Less intrusive notifications with clearer severity distinctions. | Evaluate the effectiveness of calm notification design. |
| Home C — Custom | Calm notifications with customizable monitoring devices and an intrusiveness indicator. | Evaluate user control and monitoring preferences. |

Home A and Home B primarily compare notification design, while Home C additionally introduces control over monitoring coverage.


### Carer Interface

The prototype includes a separate read-only carer interface displaying household alerts, resident status and task progress. Participants continue to interact with the simulation from the resident's perspective.

## Interaction Design

Participants navigate the apartment, complete daily tasks and respond to household incidents.

| Control | Function |
|---|---|
| WASD / Arrow keys | Character movement |
| E | Interact with objects |
| 1 | I'm fine |
| 2 | Call carer |
| 3 | Emergency help |
| P | Activate help pendant |

The simulation distinguishes between incidents experienced by the resident and incidents detected by the available monitoring devices.

## Design Principles and HCI Theory

| Principle | Application |
|---|---|
| Visual saliency | Use visual prominence to communicate urgency without making every notification equally disruptive. |
| Attention and multitasking | Investigate how notifications interrupt ongoing household tasks. |
| Consistency | Maintain understandable controls and response options across conditions. |
| User autonomy | Allow participants to customize monitoring devices in Home C. |
| Privacy and trust | Explore the balance between perceived safety and intrusiveness. |
| Feedback | Communicate incidents, alerts and available response options clearly. |

These principles connect the prototype to concepts introduced during the HCI lectures.

## Evaluation-Driven Design

Preliminary testing with six participants provided initial insights into usability, interruption and monitoring preferences.

The pilot findings were presented during the third project presentation on 1 December and informed preparation for the final participant evaluation.

The final evaluation combines interaction logs, questionnaires and interviews to investigate both observed behaviour and subjective experiences.

## Current Implementation Status

- [x] Interactive apartment environment.
- [x] Character movement and household interactions.
- [x] Daily tasks and household incidents.
- [x] Simulated monitoring devices.
- [x] Three experimental conditions.
- [x] Alert and response mechanisms.
- [x] Customizable monitoring.
- [x] Interaction logging and CSV generation.
- [x] Questionnaire functionality.
- [x] Preliminary participant evaluation.
- [ ] Final questionnaire confirmation and prototype freeze.
- [ ] Final participant evaluation.

## Design Evidence

- [Live Prototype](https://zeyadzido1-alt.github.io/HCI_GP_AB1/)
- [GitHub Repository](https://github.com/zeyadzido1-alt/HCI_GP_AB1)
- [Project Board](https://github.com/users/zeyadzido1-alt/projects/1)
- [User Evaluation](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/User-Evaluation)

Additional screenshots and design iterations may be added as supporting evidence.
