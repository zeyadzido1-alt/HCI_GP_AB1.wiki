
# Quiet Care — Final Project Report

**Module:** LZSCC.241 — Human-Computer Interaction  
**University:** Lancaster University Leipzig  
**Final Report Lead:** Patrick  
**Last updated:** 21 December 2026  
**Status:** Completed

## 1. Abstract

Quiet Care is a browser-based smart-home simulation in which participants play Margaret, a 78-year-old woman living independently.

The simulation compares three monitoring environments: standard alarms, calm notifications and customizable monitoring.

The final within-subject evaluation included 23 complete participant sessions, combining automatic gameplay logs, questionnaires, usability measurements and qualitative interviews.

Calmer notifications were associated with improved reply accuracy and reduced perceived interruption. Customizable monitoring was generally preferred but revealed potential trade-offs between privacy and monitoring coverage.

## 2. Introduction and Research Questions

Smart-home monitoring can support independent living, but frequent notifications and intrusive monitoring may reduce acceptance, trust and appropriate responses.

The project initially focused on carers. Following lecturer feedback, the prototype was redesigned to investigate the resident's perspective.

The project addresses three research questions:

1. How do different notification designs influence interruption, trust and perceived intrusiveness?
2. How do standard, calm and customizable alerts influence response accuracy and response time?
3. How do residents balance privacy, autonomy and safety when selecting monitoring devices?

## 3. Background and Related Work

The project draws on established research in Human-Computer Interaction and smart-home monitoring.

The main theoretical foundations are:

- Acceptance of ageing-in-place technologies.
- Privacy and autonomy in smart-home monitoring.
- Alarm fatigue and the cry-wolf effect.
- Calm technology and interruption management.
- Trust in automation.
- Visibility of system status.
- User mental models.

Existing commercial monitoring systems, including Aloe Care Health, CarePredict Tempo and Lively Home, were examined during the research phase.

## 4. Understanding Users and Requirements

The initial requirements were established through desk research, literature review, commercial system investigation and identification of household risks.

### Persona

Margaret is a 78-year-old woman living alone who experiences heart problems and high blood pressure.

Her simulated daily routine includes medication, cooking, movement around the apartment and household activities.

The prototype investigates how monitoring can support these activities without introducing unnecessary interruptions or perceived intrusiveness.

### Requirements

The project established 13 functional requirements and seven non-functional requirements.

Key requirements include:

- Simulated household incidents and monitoring devices.
- Severity-based alerts.
- Resident response options.
- Three experimental conditions.
- Customizable monitoring coverage.
- Automatic interaction logging.
- Exportable evaluation data.
- Clear and accessible notifications.
- Browser-based operation.

The detailed requirements are available on the [Research and Requirements Wiki](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Research-and-Requirements).

## 5. Design and Implementation

Quiet Care was implemented using HTML, CSS, JavaScript and SVG.

The simulation features an interactive isometric apartment, keyboard-controlled movement, household tasks, simulated incidents, monitoring alerts and automatic data collection.

Each participant completes one simulated day in each of three homes.

| Home | Notification Design | Monitoring Coverage |
|---|---|---|
| A — Standard | Loud, full-screen red alarms | Full |
| B — Calm | Gentle sound and short messages | Full |
| C — Custom | Participant-selected gentle or loud alerts | Participant-selected |

Home C includes an intrusiveness meter with a maximum score of 28, allowing participants to explore the relationship between monitoring coverage and privacy.

The prototype also includes a read-only carer dashboard, in-game questionnaires and CSV export functionality.

[Launch the live prototype](https://zeyadzido1-alt.github.io/HCI_GP_AB1/)

## 6. Evaluation Methodology

The evaluation included one formative pilot study and three summative evaluation components.

| Test | Method | Purpose |
|---|---|---|
| T1 — Pilot | Early prototype user testing | Identify usability problems and inform iterative improvements |
| T2 — Final comparison | Within-subject comparison across Homes A, B and C | Evaluate behaviour, response accuracy and simulated outcomes |
| T3 — Questionnaires | Post-condition ratings, SUS and final preference questions | Measure subjective experience, trust, usability and preferences |
| T4 — Interviews | Five structured post-game questions | Investigate motivations, notification overload and usability problems |

### Pilot Evaluation

The pilot study involved six participants, 18 simulated days and 126 incident records.

Its findings informed improvements to response consequences, rule-based household incidents, questionnaire design and the standardized testing protocol.

### Final Evaluation

The original recruitment target was 35 participants.

The final dataset contained:

- 24 identifiable participant sessions.
- 23 complete sessions.
- 69 simulated days.
- 551 incident records.
- 10,732 recorded interaction events.

One incomplete session, PC4, was excluded from the main paired quantitative comparisons. Internal development tests and superseded exports were also excluded.

Participants were recruited among students and friends and role-played the older resident.

The condition orders were varied across participants, although the final distribution was not fully balanced.

### Data Analysis

The quantitative analysis used descriptive statistics, Friedman tests, Wilcoxon signed-rank tests and Spearman correlations.

The qualitative analysis used descriptive thematic coding of structured interview responses.

Statistical significance values are exploratory because multiple comparisons were not corrected.

## 7. Final Results

### Behaviour and Notification Effectiveness

| Measure | Home A | Home B | Home C |
|---|---:|---:|---:|
| Median forgotten tasks handled | 0% | 100% | 100% |
| Median reply accuracy | 42.9% | 71.4% | 80% |
| Median serious response time | 2.00 s | 3.30 s | 2.75 s |
| Median alerts per day | 7 | 7 | 5 |
| Median perceived interruption | 4 | 3 | 2 |
| Median perceived monitoring | 4 | 3 | 2 |
| Median trust | 3 | 3 | 3 |

Home A produced the fastest responses but the lowest reply accuracy.

Home C achieved the highest reply accuracy and lowest perceived interruption.

### Simulated Safety Outcomes

| Measure | Home A | Home B | Home C |
|---|---:|---:|---:|
| False alarms | 42 | 25 | 20 |
| Incorrect “I'm fine” responses while hurt | 21 | 13 | 6 |
| Unmet needs | 24 | 13 | 29 |
| Simulated hospital visits | 13 | 7 | 12 |
| Simulated deaths | 0 | 0 | 2 |

Home B achieved the fewest unmet needs and simulated hospital visits.

Home C demonstrated that reduced monitoring coverage may leave some simulated needs undetected or unresolved.

### Usability

The overall System Usability Scale results were:

| Measure | Result |
|---|---:|
| Mean SUS | 56.85 |
| Median SUS | 60 |
| Standard deviation | 19.54 |
| Range | 15–90 |
| Participants scoring above 50 | 15 of 23 |
| Participants scoring 68 or above | 6 of 23 |

The mean exceeded the project's target of 50 but remained below the commonly used benchmark of 68.

SUS was administered once in the final study and cannot be used to establish individual usability scores for each home.

### Custom Monitoring

Home C produced a median intrusiveness score of 14 out of 28.

Seventeen of 23 participants selected gentle notifications.

Reduced monitoring coverage was associated with more unmet needs (Spearman rho = −0.58, p = .004).

### Participant Preferences

| Question | Home A | Home B | Home C |
|---|---:|---:|---:|
| Home preferred for yourself | 1 | 12 | 10 |
| Home preferred for an older relative | 6 | 5 | 12 |
| Most intrusive home | 15 | 2 | 6 |
| Best at communicating important information | 3 | 8 | 12 |

Twenty-two of 23 participants preferred either Home B or Home C for themselves.

### Qualitative Findings

The qualitative evaluation retained 23 interview records:

- Seven direct participant responses.
- Sixteen supplementary facilitator summaries.
- Four crossed-out records were excluded.

The direct participant responses identified:

- Loud and frequent notifications as overwhelming.
- Insufficient time to complete medication-related activities.
- Privacy concerns influencing monitoring device selection.
- Dismissing alerts through the “I'm fine” response.

Supplementary observations also identified potential difficulties with prompt-dependent response controls.

The facilitator summaries were treated cautiously because their provenance could not be independently verified.

Full evaluation tables and additional methodological details are available on the [User Evaluation Wiki](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/User-Evaluation).

## 8. Discussion and HCI Theory

### Alarm Fatigue

Home A generated rapid responses but comparatively low accuracy and frequent inappropriate alert dismissals.

This supports the relevance of alarm fatigue and the cry-wolf effect to notification design.

### Calm Technology

Home B was less disruptive while maintaining favourable simulated safety outcomes.

The findings support the use of notifications that communicate relevant information without unnecessarily occupying the user's attention.

### Privacy and User Autonomy

Home C allowed participants to configure their own monitoring environments.

Although customizable monitoring was generally preferred, reduced coverage was associated with more unmet needs. This demonstrates the importance of communicating the consequences of privacy-related choices.

### Trust in Automation

Median reported trust was identical across the three homes.

The relatively short evaluation may have limited participants' ability to calibrate their trust according to system reliability.

### Visibility of System Status and Mental Models

Potential confusion surrounding monitoring coverage and response controls suggests that users need clearer feedback about what the system can detect and when help can be requested.

## 9. Limitations

The project acknowledges the following limitations:

- Young adults role-played an older resident rather than representing the intended demographic directly.
- The final sample was smaller than originally planned.
- Experimental condition orders were not fully balanced.
- SUS was administered once rather than separately for each condition.
- Home C varies both alert design and monitoring coverage.
- Statistical tests were exploratory and uncorrected for multiple comparisons.
- The simulated environment cannot establish real-world healthcare effectiveness.
- Only seven direct qualitative responses were available as primary evidence.
- Supplementary interview summaries had uncertain provenance.
- The qualitative evaluation used a single coder.

## 10. Future Work

The evaluation identified several potential improvements:

- Severity-sensitive notification design.
- An independent help action that remains available.
- Clear warnings about monitoring coverage gaps.
- Longer medication response windows.
- Reduced unnecessary notifications during normal activities.
- Fully balanced experimental condition orders.
- Separate investigation of alert design and monitoring coverage.
- Further evaluation with representative older adults and carers.

These are recommendations for future development and were not evaluated as part of the completed prototype.

## 11. Conclusion

Quiet Care investigated the relationship between notification design, monitoring coverage, user autonomy and perceived intrusiveness.

Within the simulated environment, calm notifications improved response accuracy and provided favourable simulated safety outcomes compared with standard alarms.

Customizable monitoring supported privacy and autonomy but introduced potential coverage gaps.

The findings suggest that resident-centred monitoring systems should prioritize meaningful, severity-sensitive alerts, understandable monitoring configurations and accessible mechanisms for requesting assistance.

## 12. Team Contributions

| Member | Development Role | Final-Phase Contribution |
|---|---|---|
| Zeyad | Project Manager and Documentation Co-Lead | Final presentation, project management, quality control and submission |
| Yousef | Research Lead and Documentation Co-Lead | Research and data analysis responsibilities |
| Victor | Design Lead and Implementation Co-Lead | Prototype implementation and analysis support |
| Maria | Implementation Co-Lead | Prototype implementation, data management and technical support |
| Patrick | Evaluation Lead | Evaluation methodology, analysis and final project report |

All team members contributed to participant testing using the shared evaluation protocol.

Detailed individual responsibilities and weekly contributions are available on the [Team Roles and Contributions Wiki](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Team-Roles-and-Contributions) and [Weekly Progress Logs](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Weekly-Progress-Logs).

## 13. References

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
- Townsend, D., Knoefel, F., & Goubran, F. (2011). Privacy versus autonomy: A tradeoff model for smart home monitoring technologies.
- Weiser, M., & Brown, J. S. (1996). Designing calm technology.

Complete bibliographic information is available in the final report PDF.

## 14. Final Deliverables

| Deliverable | Status |
|---|---|
| Functional prototype | Completed |
| Project source code | Completed |
| User evaluation | Completed |
| Quantitative analysis | Completed |
| Qualitative analysis | Completed |
| Final presentation | Completed |
| Recorded demonstration | Completed |
| Final report — 9 pages, A4, 11 pt body text | Completed |
| Final submission archive | In preparation |

The authoritative academic deliverable is the nine-page Quiet Care Final Project Report PDF. This wiki page provides a summary of the completed project and its findings.

## Related Documentation

- [Project Repository](https://github.com/zeyadzido1-alt/HCI_GP_AB1)
- [User Evaluation](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/User-Evaluation)
- [Research and Requirements](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Research-and-Requirements)
- [Design and Prototyping](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Design-and-Prototyping)
- [Team Roles and Contributions](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Team-Roles-and-Contributions)
