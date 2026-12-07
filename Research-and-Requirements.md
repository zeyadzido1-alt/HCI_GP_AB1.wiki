
# Research and Requirements

**Research Lead:** Yousef  
**Last updated:** 7 December 2026

## 1. Research Objectives

The research aims to establish:

- Common household safety risks affecting older adults living alone.
- Existing smart-home monitoring solutions and their limitations.
- Suitable sensors for detecting household incidents.
- Appropriate alert severity levels and response options.
- The relationship between safety, privacy, trust and perceived intrusiveness.

## 2. Existing Smart-Home Monitoring Systems

The initial background research identified the following existing solutions:

| System | Main Functionality | Relevance to Quiet Care |
|---|---|---|
| Aloe Care Health | Remote monitoring and emergency assistance. | Caregiver communication and safety alerts. |
| CarePredict Tempo | Activity monitoring and behavioural pattern detection. | Identifying unusual activity and changes in daily routines. |
| Lively Home / Healthsense | Home-based activity and safety monitoring. | Unobtrusive monitoring through household sensors. |

## 3. Academic Literature

Initial research identified literature relating to:

- Smart-home technologies supporting independent living.
- Fall detection and household safety monitoring.
- Activity recognition and behavioural monitoring.
- Privacy and trust in elderly monitoring systems.
- Alert effectiveness and caregiver decision-making.

Full academic references and relevant findings are to be added by the Research Lead.

## 4. Proposed Household Incidents

The following incidents were identified during the initial research and planning phase.

| Incident | Simulated Sensor | Proposed Severity |
|---|---|---|
| Fall | Motion or fall detection sensor | High |
| Smoke or fire | Smoke detector | High |
| Unattended cooker | Temperature or appliance sensor | High |
| Water leak | Water detection sensor | Medium |
| Unusual door activity | Door contact sensor | Medium |
| Prolonged inactivity | Motion sensor | Context-dependent |
| Missed medication | Medication monitoring sensor | Context-dependent |
| Unsafe room temperature | Temperature sensor | Context-dependent |

This table represents the original incident proposals rather than a complete list of implemented incidents.

## 5. Functional Requirements

| ID | Requirement | Status |
|---|---|---|
| FR01 | Display a four-room apartment environment. | Completed |
| FR02 | Visually represent the older resident. | Completed |
| FR03 | Support character movement and environmental interactions. | Completed |
| FR04 | Support participant-controlled daily tasks. | Completed — revised scope |
| FR05 | Generate household safety incidents. | Completed |
| FR06 | Detect incidents through simulated sensors. | Completed |
| FR07 | Display severity-based alerts. | Completed |
| FR08 | Allow participants to respond to monitoring alerts. | Completed — revised scope |
| FR09 | Record participant interactions and response data. | Implemented |
| FR10 | Provide monitoring information through an understandable interface. | Implemented |
| FR11 | Support Standard, Calm and Custom monitoring conditions. | Completed |
| FR12 | Allow participants to customize monitoring devices. | Completed |
| FR13 | Collect questionnaire responses and export evaluation data. | Implemented — final verification pending |

FR04 and FR08 were revised following the transition from an automated resident and caregiver dashboard to a participant-controlled simulation.

## 6. Non-Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| NFR01 | Usability | Participants should understand the interface with minimal instruction. |
| NFR02 | Accessibility | Text, icons and alerts should be clear and distinguishable. |
| NFR03 | Consistency | Similar incidents and interactions should follow consistent design conventions. |
| NFR04 | Reliability | Simulation events and evaluation logging should function consistently. |
| NFR05 | Privacy | The system should minimize unnecessary personal information and intrusive monitoring. |
| NFR06 | Compatibility | The prototype should run in a standard web browser without additional hardware. |
| NFR07 | Performance | The simulation should run smoothly during participant evaluation. |

These requirements will be considered during the final evaluation.

## 7. Research-Informed Design Principles

- Prioritize meaningful alerts over unnecessary notifications.
- Communicate incident severity clearly.
- Avoid relying exclusively on colour to communicate urgency.
- Provide understandable response options.
- Minimize intrusive monitoring.
- Support user autonomy and monitoring preferences.
- Balance visual realism with usability.

## 8. User Research and Preliminary Evaluation

Preliminary evaluation was conducted with six participants across the three experimental conditions.

Initial findings highlighted differences in perceived usability, interruption and monitoring preferences.

Detailed evaluation findings are documented in [[User Evaluation]].

Any separate prospective user research findings should be documented by the Research Lead.

## 9. Outstanding Research Tasks

- [ ] Add complete academic references and publication links.
- [ ] Document findings from existing monitoring systems.
- [ ] Document prospective user research findings.
- [ ] Confirm the final implemented incident and sensor list.
- [ ] Connect relevant literature to the final evaluation findings.

## 10. References

To be completed by the Research Lead.
