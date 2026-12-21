
# User Evaluation

**Evaluation Lead:** Patrick  
**Last updated:** 21 December 2026  
**Status:** Final evaluation, data validation and analysis completed.

## 1. Evaluation Objectives

Quiet Care investigates how smart-home monitoring and notification design affect the resident's experience, response behaviour, trust, privacy and perceived intrusiveness.

The evaluation addresses three research questions:

- How do different notification designs affect response accuracy and response time?
- How do monitoring systems affect interruption, perceived intrusiveness and trust?
- How do participants balance privacy, autonomy and simulated safety when configuring their own monitoring devices?

The original project focused on carers. Following lecturer feedback, the evaluation was redesigned around the resident's perspective.

## 2. Experimental Conditions

The study follows a within-subject design in which participants experience three monitoring conditions.

| Condition | Alert Design | Monitoring Coverage |
|---|---|---|
| Home A — Standard | Loud, full-screen red alarms | Full monitoring |
| Home B — Calm | Gentle sounds and short messages | Full monitoring |
| Home C — Custom | Participant-selected gentle or loud alerts | Participant-selected devices |

Homes A and B primarily compare notification design. Home C additionally investigates autonomy, monitoring preferences and the privacy–safety trade-off.

## 3. Custom Monitoring Configuration

Before entering Home C, participants select their preferred monitoring devices. Each device contributes to an intrusiveness score.

| Device | Intrusiveness Points |
|---|---:|
| Motion sensor, per room | 1 |
| Smart speaker, per room | 1 |
| Door sensor | 1 |
| Medication reminders | 2 |
| Automatic oven shut-off | 2 |
| Camera, per eligible room | 3 |
| Bedroom camera | 4 |

The maximum intrusiveness score is 28. Bathroom cameras are not available.

The configuration makes the relationship between privacy and monitoring coverage visible to participants.

## 4. Evaluation Methods and Design Stages

| Test | Method | Measurements | Design Stage and HCI Connection |
|---|---|---|---|
| T1 — Pilot | Early prototype user testing, questionnaires and interviews | Initial usability, interruption, logging reliability and response behaviour | Formative evaluation and iterative design |
| T2 — Final comparison | Within-subject comparison of Homes A, B and C | Response accuracy, response time, false alarms, unmet needs and simulated outcomes | Summative evaluation, alarm fatigue and attention |
| T3 — Questionnaires | Post-condition ratings, SUS and final preference questions | Interruption, trust, clarity, intrusiveness, usability and preferences | Usability measurement and trust in automation |
| T4 — Interviews | Five structured post-game questions | Privacy choices, confusion, notification overload and alert dismissals | Qualitative evaluation, user needs and mental models |

Before prototype development, the team also conducted desk research, reviewed existing monitoring systems and identified household risks to establish user requirements.

## 5. Preliminary Evaluation — Pilot Study

The preliminary evaluation involved:

- Six participants.
- 18 simulated days.
- 126 incident records.
- Automatic interaction logs.
- Questionnaires, including SUS.
- Five post-game interview questions.

### Quantitative Results

| Metric | Home A | Home B | Home C |
|---|---:|---:|---:|
| Mean SUS score | 62.9 | 89.6 | 79.2 |
| Median noticing rate | 0% | 25% | 100% |
| Median severity matching | 58.3% | 50% | 58.3% |
| Median serious response time | 2.75 s | 4.13 s | 4.00 s |
| Median perceived interruption | 4.5 | 2.5 | 2.5 |
| Median feeling watched | 4 | 3 | 2 |
| Median trust | 4 | 4 | 4 |
| Median late tasks | 6.5 | 3.5 | 0.5 |

Subjective ratings use a 1–5 scale. Noticing refers to forgotten tasks rather than all household incidents.

Home C had five eligible participants for noticing and serious response time. These are preliminary results from the earlier prototype and should not be combined with the final evaluation dataset.

### Qualitative Findings

- All six participants described the red alarms negatively.
- Three participants reported dismissing red alerts.
- Four participants preferred Home C for themselves, while two preferred Home B.
- Some participants requested earlier medication or door-related reminders.

### Design Improvements Following the Pilot

The preliminary evaluation and lecturer feedback informed:

- Clearer consequences for inappropriate responses.
- Rule-based medication and inactivity events.
- Improved simulation and monitoring functionality.
- Standardized questionnaires and interview questions.
- Improvements to the testing and data collection protocol.

The pilot findings were presented on 1 December 2026.

## 6. Final Participant Evaluation

### Participants

The original recruitment target was 35 participants, with each team member responsible for testing seven people.

The final dataset contained:

- 24 identifiable participant sessions.
- 23 complete sessions covering all three homes.
- 69 simulated days.
- 551 incident records.
- 10,732 recorded interaction events.

Participants were recruited among students and friends who role-played an older resident.

Session PC4 contained only Homes B and C and was excluded from the main repeated-measures quantitative comparisons. Internal development exports and superseded incomplete exports were also excluded.

### Original Participant Allocation

| Researcher | Participant IDs |
|---|---|
| Patrick | PA1–PA7 |
| Zeyad | PB1–PB7 |
| Maria | PC1–PC7 |
| Victor | PD1–PD7 |
| Yousef | PE1–PE7 |

These identifiers represent the original recruitment allocation, rather than the final number of complete and retained sessions.

### Actual Condition Orders

The six possible condition orders were used to reduce learning and order effects.

| Order | Complete Participants |
|---|---:|
| ABC | 6 |
| BAC | 6 |
| ACB | 3 |
| CAB | 3 |
| BCA | 3 |
| CBA | 2 |
| Total | 23 |

Home C appeared last for 12 participants. The unequal distribution is acknowledged as an evaluation limitation.

## 7. Testing Procedure

The standardized testing protocol consisted of:

1. Confirm the approved prototype version.
2. Assign the anonymised participant ID and condition order.
3. Obtain informed consent and complete the initial questionnaire.
4. Explain the controls using standardized instructions.
5. Allow the participant to complete all three homes independently.
6. Collect the required in-game questionnaire responses.
7. Conduct the five-question post-game interview.
8. Verify that the results have been saved and submitted.

Researchers were instructed to avoid influencing participant responses and to document assistance and technical difficulties.

## 8. Post-Game Interview Questions

The following five questions were used:

1. Was there a moment when the house felt like too much? What was happening?
2. Was there a moment when you wished the house had told you sooner, or more clearly?
3. Why did you switch on the devices you chose and leave others off?
4. Was anything confusing about the alerts or the reply keys?
5. Did you ever press “I'm fine” just to make a message go away? In which home, and why?

Responses were recorded using anonymised participant identifiers.

## 9. Data Collection and Management

The simulation generates four CSV files per participant:

- `events.csv` — gameplay actions, interactions and timestamps.
- `incidents.csv` — simulated incidents, alerts, responses and outcomes.
- `ratings.csv` — questionnaire responses and usability measures.
- `days.csv` — daily gameplay performance and simulated outcomes.

Interview responses were collected separately.

Evaluation data was consolidated and examined for completeness before the final analysis. Pilot data, incomplete development exports and final evaluation records were distinguished during data preparation.

Maria led data consolidation and technical support. Patrick led evaluation and final report preparation, supported by the team's wider analysis and documentation work.

## 10. Consent and Data Privacy

The evaluation protocol required:

- Voluntary participation and informed consent.
- The right to withdraw.
- Anonymised participant identifiers.
- Secure storage of participant data.
- No publication of identifiable participant information on GitHub.

Anonymised research records and supporting analysis documents are to be included in the final coursework submission.

## 11. Final Quantitative Results

The final analysis was conducted on 23 complete sessions.

### 11.1 Behaviour and Subjective Ratings

Values below represent participant-level medians.

| Measure | Home A | Home B | Home C | Friedman p | A vs B p | B vs C p |
|---|---:|---:|---:|---:|---:|---:|
| Forgotten tasks handled (%) | 0 | 100 | 100 | .002 | .006 | .076 |
| Reply matched situation (%) | 42.9 | 71.4 | 80 | <.001 | .009 | .45 |
| Serious response time (s) | 2.00 | 3.30 | 2.75 | <.001 | <.001 | .52 |
| Alerts per day | 7 | 7 | 5 | <.001 | .60 | <.001 |
| False alarms per day | 2 | 1 | 1 | .015 | .006 | .36 |
| Unmet needs per day | 1 | 0 | 1 | .065 | .12 | .060 |
| Felt interrupted | 4 | 3 | 2 | .002 | .007 | .51 |
| Felt watched | 4 | 3 | 2 | .079 | .026 | .41 |
| Trust | 3 | 3 | 3 | .47 | .14 | .37 |
| Alerts were clear | 4 | 3 | 4 | .67 | .38 | .66 |

Subjective ratings use a 1–5 scale. Sample sizes vary where participants did not encounter eligible scored incidents.

Friedman tests were used for three-condition comparisons and Wilcoxon signed-rank tests for paired comparisons. The p-values are exploratory because multiple comparisons were not corrected.

### 11.2 Simulated Safety Outcomes

| Measure | Home A | Home B | Home C |
|---|---:|---:|---:|
| False alarms | 42 | 25 | 20 |
| Incorrect “I'm fine” responses while hurt | 21 | 13 | 6 |
| Unmet needs | 24 | 13 | 29 |
| Simulated hospital visits | 13 | 7 | 12 |
| Simulated deaths | 0 | 0 | 2 |

Home A produced the fastest responses but the lowest reply accuracy. Home B had the fewest unmet needs and hospital visits within the simulation. Home C achieved the highest reply accuracy and lowest perceived interruption.

An additional simulated death occurred in the incomplete PC4 session and is excluded from the main comparison.

### 11.3 System Usability Scale (SUS)

| Measure | Result |
|---|---:|
| Mean SUS | 56.85 |
| Median SUS | 60 |
| Standard deviation | 19.54 |
| Range | 15–90 |
| Participants scoring above 50 | 15 of 23 |
| Participants scoring 68 or above | 6 of 23 |

The overall mean exceeded the project's target of 50 but remained below the commonly used benchmark of 68.

SUS was administered once per participant in the final study and therefore cannot be used to compare usability scores independently across the three homes.

### 11.4 Home C Monitoring Preferences

- Median intrusiveness score: 14 out of 28.
- Intrusiveness range: 0–28.
- Seventeen participants selected gentle alerts.
- Six participants selected loud alerts.
- Medication reminders and automatic oven shut-off were each selected by 20 participants.
- Seventeen participants selected at least one camera.
- Four participants selected a bedroom camera.
- Two participants selected no monitoring devices.

Reduced monitoring was associated with more unmet needs (Spearman rho = −0.58, p = .004).

No statistically significant association was established between intrusiveness and trust or between intrusiveness and feeling watched.

### 11.5 Final Participant Preferences

| Question | Home A | Home B | Home C |
|---|---:|---:|---:|
| Home you would live in yourself | 1 | 12 | 10 |
| Home for an older relative | 6 | 5 | 12 |
| Most intrusive home | 15 | 2 | 6 |
| Best at communicating what matters | 3 | 8 | 12 |

Twenty-two of the 23 participants preferred Home B or Home C for themselves.

## 12. Final Qualitative Results

The qualitative evaluation retained 23 interview records.

| Source | Records | Treatment |
|---|---:|---|
| Direct participant answers | 7 | Primary qualitative evidence |
| Facilitator-written summaries | 16 | Supplementary observations |
| Crossed-out records | 4 | Excluded |

The provenance of the supplementary third-person summaries could not be independently verified. They were therefore not treated as verbatim participant testimony.

### Main Interview Findings

| Theme | Direct Participant Findings |
|---|---|
| Notification overload | Five of seven named Home A; three also identified Home B |
| Medication timing | Four of seven raised insufficient medication response time |
| Privacy | Six of seven selected devices to protect privacy |
| Alert dismissals | Five of seven confirmed pressing “I'm fine” to clear an alert |

Supplementary observations also identified potential confusion around reply keys and difficulties understanding the consequences of limited monitoring coverage.

The qualitative findings complement the quantitative results, particularly regarding alarm fatigue, competing attention and privacy preferences.

## 13. Evaluation Against Project Targets

| Target | Final Outcome |
|---|---|
| Mean SUS above 50 | Met: 56.85 |
| Routine check-in responses below 30 seconds | Met for recorded responses; unanswered events excluded |
| Low false-alarm frequency | Median of two per day in A and one per day in B and C |
| Falls consistently result in help | Not established; missed and unmet incidents occurred |

The results indicate that the prototype achieved some evaluation targets but requires further improvement.

## 14. Connections to HCI Theory

### Alarm Fatigue

Home A produced faster but less accurate responses, alongside frequent inappropriate dismissals. This supports the importance of limiting unnecessary notifications and considering the cost of repeated interruptions.

### Calm Technology and Attention

Home B reduced perceived interruption while achieving favourable simulated safety outcomes. This illustrates how less disruptive notification design can support everyday activities.

### Privacy and User Autonomy

Home C allowed participants to choose their monitoring devices. Privacy was a prominent motivation, although reduced coverage was associated with more unmet needs.

### Mental Models and Visibility of System Status

Potential confusion around reply controls and monitoring coverage suggests a need for clearer system feedback and better communication of device capabilities.

### Trust in Automation

Trust ratings remained similar across conditions, indicating that a short evaluation may be insufficient for users to calibrate trust to system reliability.

## 15. Limitations

- Participants were primarily young adults role-playing an older resident rather than representative older adults.
- The final sample contained 23 complete sessions rather than the planned 35.
- Condition orders were not fully balanced.
- SUS was administered once in the final evaluation.
- Home C changes both monitoring coverage and alert design.
- Statistical tests were exploratory and not corrected for multiple comparisons.
- Simulated emergencies do not establish real-world clinical effectiveness.
- Only seven direct interview responses were available as primary qualitative evidence.
- Supplementary interview summaries had uncertain provenance.
- The qualitative analysis used a single coder.

## 16. Future Design Improvements

The evaluation identified the following proposed improvements:

- Severity-sensitive notifications.
- An always-available independent help action.
- Clear warnings about gaps in monitoring coverage.
- Longer response windows for medication tasks.
- Reduced unnecessary notifications during normal activities.
- More balanced experimental condition orders.
- Separate experimental comparisons of alert design and monitoring coverage.
- Further validation with representative older adults and carers.

These improvements are recommendations rather than functionality evaluated in the final study.

## 17. Final Evaluation Status

- [x] Experimental conditions implemented.
- [x] Automatic data collection implemented.
- [x] Pilot evaluation completed.
- [x] Standardized testing protocol prepared.
- [x] Participant allocation established.
- [x] Final questionnaires and interview protocol confirmed.
- [x] Prototype frozen for formal evaluation.
- [x] Final participant testing completed.
- [x] Data consolidated and validated.
- [x] Quantitative and qualitative analysis completed.
- [x] Final findings and limitations documented.
- [x] Final presentation completed.
- [x] Final report completed.

## 18. Related Documentation

The final results are documented in the nine-page Quiet Care Final Project Report and the quantitative and qualitative analysis documents dated 15 December 2026.

- [Final Report](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Final-Report)
- [Research and Requirements](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Research-and-Requirements)
- [Design and Prototyping](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Design-and-Prototyping)
- [Team Roles and Contributions](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Team-Roles-and-Contributions)

## 19. Related GitHub Tasks

- [Issue #6 — Evaluation standards review](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/6)
- [Issue #10 — Prepare user testing protocol](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/10)
- [Issue #13 — Finalize questionnaires and freeze prototype](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/13)
- [Issue #14 — Conduct final participant evaluation](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/14)
- [Issue #15 — Consolidate and validate participant data](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/15)
- [Issue #16 — Data analysis and visualization](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/16)

