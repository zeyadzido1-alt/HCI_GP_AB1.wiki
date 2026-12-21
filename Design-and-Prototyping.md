
# Design and Prototyping

**Last updated:** 21 December 2026  
**Status:** Final prototype implementation completed.

## 1. Initial Design Concept

The original concept consisted of an animated four-room apartment alongside a caregiver monitoring dashboard.

The apartment represented an older adult's daily routine, while the dashboard displayed household incidents, sensor alerts and response options.

Following lecturer feedback, the team prioritized the apartment simulation before developing the monitoring dashboard.

## 2. First Interactive Prototype — 17 November 2026

The first prototype was developed using HTML, CSS, JavaScript and SVG graphics.

Implemented features included:

- Isometric four-room apartment.
- Interactive keyboard-controlled character movement.
- Collision detection.
- Sleeping and waking interactions.
- Day, sunset and night cycles.
- Simulation session tracking and results screen.

The prototype was deployed using GitHub Pages and presented during the second project presentation.

## 3. Design Evolution

During development, the project evolved from an automated resident simulation towards a participant-controlled smart-home experience.

Participants directly control Margaret, complete everyday household activities, experience simulated incidents and respond to monitoring alerts.

This resident-centred approach allows the evaluation to investigate response behaviour, perceived interruption, trust, privacy and autonomy.

## 4. Final Prototype

The completed simulation contains three experimental conditions.

| Condition | Design | Purpose |
|---|---|---|
| Home A — Standard | Loud, full-screen red alarms with full monitoring coverage | Establish a baseline for comparison |
| Home B — Calm | Gentler notifications with full monitoring coverage | Evaluate calm notification design |
| Home C — Custom | Participant-selected monitoring devices and a choice between gentle and loud notifications | Evaluate privacy, autonomy and monitoring preferences |

Home A and Home B primarily compare notification design, while Home C additionally introduces user control over monitoring coverage.

### Apartment Environment

The simulation contains four main rooms:

- Bedroom.
- Bathroom.
- Kitchen.
- Living room.

Participants navigate the apartment, interact with objects and complete household activities throughout a simulated day.

### Household Incidents

The simulation includes incidents and monitoring events such as:

- Oven left on.
- Missed medication.
- Falls.
- Sofa inactivity check-ins.
- Unlocked doors.
- Night-time bathroom activity.
- Simulated health emergencies.
- Prolonged inactivity.

The prototype distinguishes between incidents experienced by the resident and incidents detected by the available monitoring devices.

All incidents are simulated and do not represent validated real-world emergency detection.

### Carer Interface

A separate read-only carer interface displays household alerts, resident status and task progress.

The carer interface provides additional monitoring context but was not independently evaluated in the final participant study.

## 5. Interaction Design

| Control | Function |
|---|---|
| WASD / Arrow keys | Character movement |
| E | Interact with objects |
| Space | Bed interaction |
| 1 | I'm fine |
| 2 | Call carer |
| 3 | Emergency help |
| P | Activate help pendant |

Consistent controls are maintained across the experimental conditions.

## 6. Custom Monitoring Design

Home C allows participants to configure their own monitoring devices.

| Device | Intrusiveness Points |
|---|---:|
| Motion sensor, per room | 1 |
| Smart speaker, per room | 1 |
| Door sensor | 1 |
| Medication reminders | 2 |
| Automatic oven shut-off | 2 |
| Camera, per eligible room | 3 |
| Bedroom camera | 4 |

The maximum intrusiveness score is 28.

Bathroom cameras are not available.

Participants can select devices according to their monitoring preferences and choose between gentle and loud notifications.

This enables investigation of the trade-off between monitoring coverage, privacy and user autonomy.

## 7. Design Principles and HCI Theory

| Principle | Application |
|---|---|
| Visual saliency | Use visual prominence to communicate urgency without making every notification equally disruptive |
| Attention and multitasking | Investigate how notifications interrupt ongoing household activities |
| Consistency | Maintain understandable controls and response options across conditions |
| User autonomy | Allow participants to configure monitoring devices in Home C |
| Privacy and trust | Explore the relationship between monitoring coverage and perceived intrusiveness |
| Feedback | Communicate incidents, alerts and available response options clearly |
| Calm technology | Reduce unnecessary demands on the user's attention |
| Mental models | Investigate whether users understand the capabilities and limitations of the system |
| Visibility of system status | Communicate monitoring availability and relevant system behaviour |

These principles connect prototype design decisions with the HCI concepts investigated during evaluation.

## 8. Evaluation-Driven Design

### Formative Evaluation

The preliminary evaluation involved six participants, producing 18 simulated days and 126 incident records.

The findings informed:

- Clearer consequences for inappropriate responses.
- Improvements to medication and inactivity events.
- Refinement of the testing protocol.
- Standardization of questionnaires and interview questions.
- Improvements to alert and response functionality.

The preliminary results were presented on 1 December 2026.

### Summative Evaluation

The completed prototype was evaluated using 23 complete participant sessions.

The final evaluation combined:

- Automatic gameplay logs.
- Post-condition questionnaires.
- System Usability Scale.
- Final preference questions.
- Structured interviews.

The results highlighted differences in response behaviour, notification interruption and monitoring preferences.

Detailed findings are documented in [[User Evaluation]] and [[Final Report]].

## 9. Final Implementation Status

- [x] Interactive apartment environment.
- [x] Character movement and household interactions.
- [x] Daily tasks and simulated household incidents.
- [x] Simulated monitoring devices.
- [x] Three experimental conditions.
- [x] Alert and response mechanisms.
- [x] Customizable monitoring.
- [x] Intrusiveness meter.
- [x] Read-only carer interface.
- [x] Interaction logging and CSV generation.
- [x] Questionnaire functionality.
- [x] Preliminary participant evaluation.
- [x] Final questionnaire confirmation and prototype freeze.
- [x] Final participant evaluation.

## 10. Potential Future Design Improvements

Based on the final evaluation findings, the following improvements are recommended:

- Severity-sensitive notifications.
- An independent help action available at any time.
- Clearer warnings about monitoring coverage gaps.
- Longer medication response windows.
- Fewer unnecessary routine notifications.
- Further testing with representative older adults and carers.

These are proposed future improvements rather than features evaluated in the completed prototype.

## 11. Design Evidence

- [Live Prototype](https://zeyadzido1-alt.github.io/HCI_GP_AB1/)
- [GitHub Repository](https://github.com/zeyadzido1-alt/HCI_GP_AB1)
- [Prototype Source Code](https://github.com/zeyadzido1-alt/HCI_GP_AB1/tree/main/grandma-apartment)
- [Project Board](https://github.com/users/zeyadzido1-alt/projects/1)
- [User Evaluation](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/User-Evaluation)
- [Final Report](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Final-Report)
