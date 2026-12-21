
# Research and Requirements

**Research Lead:** Yousef  
**Last updated:** 21 December 2026  
**Status:** Research and requirements documentation completed.

## 1. Research Objectives

The initial research established:

- Common household safety risks affecting older adults living alone.
- Existing smart-home monitoring solutions and their limitations.
- Suitable simulated sensors for detecting household incidents.
- Appropriate alert severity levels and response options.
- The relationship between safety, privacy, trust and perceived intrusiveness.

The research informed prototype development, incident definitions, monitoring configurations and the evaluation methodology.

## 2. Existing Smart-Home Monitoring Systems

| System | Main Functionality | Relevance to Quiet Care |
|---|---|---|
| Aloe Care Health | Remote monitoring and emergency assistance | Caregiver communication and safety alerts |
| CarePredict Tempo | Activity monitoring and behavioural pattern detection | Identifying unusual activity and changes in daily routines |
| Lively Home / Healthsense | Home-based activity and safety monitoring | Unobtrusive monitoring through household sensors |

The project identified an opportunity to investigate monitoring from the resident's perspective, particularly the effects of notification design, perceived intrusiveness and user autonomy.

## 3. Academic Literature

### Smart-Home Monitoring and Independent Living

Research into ageing-in-place technologies highlights how motion sensors, contact sensors and environmental monitoring can support independent living.

Acceptance depends on perceived usefulness, privacy, individual needs and user preferences.

### Privacy and Autonomy

Monitoring technologies can introduce privacy concerns, particularly when cameras are used in private spaces.

Home C was designed to investigate how residents balance monitoring coverage against personal privacy and autonomy.

### Alarm Fatigue

Frequent and unnecessary alerts may encourage users to dismiss or ignore notifications.

Home A and Home B were designed to compare standard alarms with calmer notification methods.

### Calm Technology

Calm technology emphasizes presenting information without unnecessarily occupying the user's attention.

Home B applies this principle through gentler notifications while retaining full simulated monitoring coverage.

### Trust in Automation

Trust should reflect the reliability and capabilities of an automated system.

The evaluation investigated whether different monitoring configurations influenced perceived trust and users' responses to alerts.

## 4. Proposed Household Incidents

The initial research identified a range of potential household incidents.

| Incident | Proposed Sensor | Proposed Severity |
|---|---|---|
| Fall | Motion or simulated fall detector | High |
| Smoke or fire | Smoke detector | High |
| Unattended cooker | Temperature or appliance sensor | High |
| Water leak | Water detection sensor | Medium |
| Unusual door activity | Door contact sensor | Context-dependent |
| Prolonged inactivity | Motion sensor | Context-dependent |
| Missed medication | Medication monitoring sensor | Context-dependent |
| Unsafe room temperature | Temperature sensor | Context-dependent |

These were initial research proposals rather than a complete list of incidents implemented in the final prototype.

## 5. Final Implemented Incidents

| Incident | Monitoring or Simulation Mechanism |
|---|---|
| Oven left on | Simulated appliance monitoring |
| Missed medication | Medication reminders and task tracking |
| Fall | Simulated fall event and monitoring coverage |
| Sofa inactivity check-in | Simulated activity monitoring |
| Unlocked door | Simulated contact sensor |
| Night-time bathroom activity | Simulated motion monitoring |
| Dizziness and other health emergencies | Scripted simulated health events |
| Prolonged inactivity | Simulated motion and activity monitoring |

The prototype uses controlled and simulated events to maintain repeatable experimental conditions.

No real medical diagnosis, emergency detection or physical sensor integration is claimed.

## 6. Functional Requirements

| ID | Requirement | Final Status |
|---|---|---|
| FR01 | Display a four-room apartment environment | Implemented |
| FR02 | Visually represent the older resident | Implemented |
| FR03 | Support character movement and environmental interactions | Implemented |
| FR04 | Support participant-controlled daily tasks | Implemented — revised scope |
| FR05 | Generate household safety incidents | Implemented |
| FR06 | Detect incidents through simulated sensors | Implemented |
| FR07 | Display severity-based alerts | Implemented |
| FR08 | Allow participants to respond to monitoring alerts | Implemented — revised scope |
| FR09 | Record participant interactions and response data | Implemented |
| FR10 | Provide monitoring information through an understandable interface | Implemented |
| FR11 | Support Standard, Calm and Custom monitoring conditions | Implemented |
| FR12 | Allow participants to customize monitoring devices | Implemented |
| FR13 | Collect questionnaire responses and export evaluation data | Implemented |

FR04 and FR08 were revised following the transition from an automated resident and caregiver dashboard to a participant-controlled simulation.

The generation of evaluation logs and questionnaire data was demonstrated during participant testing.

## 7. Non-Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| NFR01 | Usability | Participants should understand the interface with minimal instruction |
| NFR02 | Accessibility | Text, icons and alerts should be clear and distinguishable |
| NFR03 | Consistency | Similar incidents and interactions should follow consistent design conventions |
| NFR04 | Reliability | Simulation events and evaluation logging should function consistently |
| NFR05 | Privacy | Minimize unnecessary personal information and intrusive monitoring |
| NFR06 | Compatibility | Run in a standard web browser without additional hardware |
| NFR07 | Performance | Support smooth interaction during participant evaluation |

These requirements informed the prototype design and evaluation.

The final study identified opportunities for usability and reliability improvements. Full accessibility compliance and real-world monitoring reliability were not independently established.

## 8. Research-Informed Design Principles

- Prioritize meaningful alerts over unnecessary notifications.
- Communicate incident severity clearly.
- Avoid relying exclusively on colour to communicate urgency.
- Provide understandable response options.
- Minimize intrusive monitoring.
- Support user autonomy and monitoring preferences.
- Balance visual realism with usability.

## 9. Research and Evaluation Findings

### Preliminary Evaluation

The formative evaluation involved six participants across the three experimental conditions.

Initial findings highlighted differences in usability, perceived interruption and monitoring preferences.

These findings informed improvements to the prototype and final evaluation methodology.

### Final Evaluation

The final study analysed 23 complete participant sessions.

Key findings included:

- Home A produced the fastest responses but the lowest reply accuracy.
- Calm notifications improved reply accuracy compared with standard alarms.
- Home B produced the fewest unmet needs within the simulation.
- Home C achieved the lowest perceived interruption and highest reply accuracy.
- Privacy was an important motivation for monitoring device choices.
- Reduced monitoring coverage was associated with more unmet needs.
- The overall mean SUS score was 56.85.

These findings connect the original research objectives to observed participant behaviour.

The results are limited to the simulated environment and should not be interpreted as evidence of real-world clinical effectiveness.

No separate prospective end-user study was conducted before design; the initial requirements were established through desk research. Further evaluation with representative older adults and carers is recommended.

## 10. Academic References

- Adamczyk, P. D., & Bailey, B. P. (2004). If not now, when? The effects of interruption at different moments within task execution.
- Braun, V., & Clarke, V. (2006). Using thematic analysis in psychology.
- Breznitz, S. (1984). Cry wolf: The psychology of false alarms.
- Brooke, J. (1996). SUS: A quick and dirty usability scale.
- Cvach, M. (2012). Monitor alarm fatigue: An integrative review.
- Demiris, G., et al. (2004). Older adults' attitudes towards and perceptions of smart home technologies.
- Lee, J. D., & See, K. A. (2004). Trust in automation: Designing for appropriate reliance.
- Nielsen, J. (1994). Enhancing the explanatory power of usability heuristics.
- Norman, D. A. (2013). The design of everyday things.
- Parasuraman, R., & Riley, V. (1997). Humans and automation: Use, misuse, disuse, abuse.
- Peek, S. T. M., et al. (2014). Factors influencing acceptance of technology for aging in place.
- Sauro, J., & Lewis, J. R. (2016). Quantifying the user experience.
- Townsend, D., Knoefel, F., & Goubran, R. (2011). Privacy versus autonomy: A tradeoff model for smart home monitoring technologies.
- Weiser, M., & Brown, J. S. (1996). Designing calm technology.

Complete bibliographic details are provided in the final project report.

## 11. Research Completion Status

- [x] Investigate existing smart-home monitoring systems.
- [x] Research household incidents and simulated sensors.
- [x] Prepare incident definitions and severity specifications.
- [x] Establish functional and non-functional requirements.
- [x] Document implemented prototype requirements.
- [x] Connect relevant academic literature to evaluation findings.
- [x] Include academic references in the final report.

## Related Documentation

- [[Project Plan]]
- [[Design and Prototyping]]
- [[User Evaluation]]
- [[Final Report]]
- [[Team Roles and Contributions]]

## Related GitHub Tasks

- [Issue #1 — Research smart-home safety incidents and simulation requirements](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/1)
- [Issue #9 — Finalize incident definitions and research](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/9)
