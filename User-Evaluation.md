
# User Evaluation 

**Evaluation Lead:** Patrick  
**Last updated:** 7 December 2026  
**Status:** Pilot evaluation completed; final evaluation in preparation.

## Original Evaluation Plan

Sections 1–4 document the original evaluation methodology proposed during the initial development phase. They have been retained as a record of the project's development.

The updated methodology and evaluation results are provided in the subsequent sections.


## 1. Study Setup

We will run a within-subject test with 5 to 10 participants (mainly classmates/friends, plus older relatives if we can get them). Everyone will test all three versions of the prototype in a shuffled order so that getting used to the interface doesn't skew the results:

- **Condition A (Standard Alarms):** Loud/bright pop-ups whenever something looks off.
- **Condition B (Calm Cues):** Gentle screen colour shifts, soft audio, and an "I'm fine" button before escalating to the carer.
- **Condition C (Our Custom Design):** ##Choose-Your-Coverage 
Before the session, the participant switches devices on one by one.
Each device adds intrusiveness points, and a meter shows the running total:

| Device | Points |
|---|---|
| Motion sensor (per room) | +1 |
| Smart speaker (per room) | +1 |
| Pill dispenser reminders | +2 |
| Auto stove shut-off | +2 |
| Camera with AI tracking (per room) | +3 |
| Bedroom camera (optional) | +4 |

There is never a camera in the bathroom.

More devices mean better detection but a higher intrusiveness score,
so the privacy vs. safety trade-off is visible as the participant builds
the setup. The final score is logged for each participant.

Alerts go to different people depending on severity:
- Low → caretaker (check-in, e.g. slept too long)
- Medium → caretaker + family (e.g. in the bathroom too long)
- High → emergency services, with caretaker + family informed (e.g. fall)

Main HCI question: was the notification clear enough for the caretaker to
respond in time?.

Before starting, each person gets a 1-minute practice run to learn the layout.

## 2. What We Are Measuring (Metrics)

- **Response Accuracy:** Did the participant notice the cue and handle it properly? We will also count missed emergencies and false alarms.
  - Target: 100% of falls escalated to the carer within 2 minutes; max 1 false alarm per simulated week.
- **Response Time:** How many seconds it takes from when a cue appears on screen to when the user clicks "I'm fine" (or acknowledges the alert).
  - Target: Under 30 seconds for routine check-ins.
- **Intrusiveness & Trust:** After each condition, participants rate how annoying/invasive it felt and whether they trust it on a 1–5 scale.
- **Overall Usability:** At the end of the session, participants fill out the standard 10-question System Usability Scale (SUS), followed by a quick 2-minute chat about what felt natural or confusing.
  - Target: SUS score above 50.

## 3. Data the Simulation Needs to Log

To avoid timing things manually with a stopwatch, the prototype should automatically save a CSV file per test session with these columns:

- `participant_id` (anonymised, e.g., P01, P02 — no real names)
- `condition` (A, B, or C)
- `event_type` (e.g., normal_movement, late_wakeup, cooker_on, fall)
- `cue_shown_time` (timestamp when the cue starts)
- `user_action_time` (timestamp when the user clicks a button)
- `escalated_time` (timestamp if/when the alert goes to the carer screen)
- `outcome` (resolved, escalated, missed, or false_alarm)

## 4. Simple Test Scenario (Prototype v1)

For our first pilot test, we will run a 3-minute scripted day with four steps:

1. **0:00 – 0:45 (Normal routine):** Resident walks from the bedroom to the kitchen. System should stay quiet.
2. **0:45 – 1:30 (Late wake-up / staying in one room too long):** Triggers a gentle ambient cue. Tests if the user notices it and clicks "I'm fine".
3. **1:30 – 2:15 (Cooker left on):** Resident leaves the kitchen with the stove still on. Tests whether the cue escalates properly if ignored.
4. **2:15 – 3:00 (Fall):** Resident falls in the living room. Tests fast escalation to the carer view.

---

---

# Updated Evaluation Methodology — December 2026

The following methodology supersedes the original evaluation plan above and reflects the current prototype.

## 5. Study Design

The evaluation follows a within-subject design in which each participant experiences all three experimental conditions:

- Home A — Standard alarms.
- Home B — Calm notifications.
- Home C — Customizable monitoring.

Participants control the resident rather than acting as carers. They complete household tasks, experience incidents and respond to monitoring alerts.

Home A and Home B primarily compare notification design, while Home C additionally investigates monitoring preferences and user autonomy.

## 6. Preliminary Evaluation

The pilot evaluation involved:

- Six participants.
- 18 simulated days across all three conditions.
- 126 incident records.
- Automatic interaction logs.
- Questionnaires, including SUS.
- Five post-game interview questions.

### Quantitative Results

| Metric | Home A | Home B | Home C |
|---|---|---|---|
| Mean SUS score | 62.9 | 89.6 | 79.2 |
| Median noticing rate | 0% | 25% | 100% |
| Median severity matching | 58.3% | 50% | 58.3% |
| Median serious response time | 2.75s | 4.13s | 4.00s |
| Median perceived interruption | 4.5 | 2.5 | 2.5 |
| Median feeling watched | 4 | 3 | 2 |
| Median trust | 4 | 4 | 4 |
| Median late tasks | 6.5 | 3.5 | 0.5 |

Subjective ratings use a 1–5 scale. Noticing refers to forgotten tasks rather than all household incidents.

Home C had five eligible participants for noticing and serious response time. A median noticing rate of 0% does not mean that no incidents were noticed.

### Qualitative Findings

- All six participants described the red alarms negatively.
- Three participants reported dismissing red alerts.
- Four participants preferred Home C for themselves, while two preferred Home B.
- Some participants wanted earlier reminders for medication or door-related events.

### Preliminary Conclusions

Calmer notifications received higher usability ratings and were perceived as less disruptive. However, response accuracy and response times did not consistently improve.

The pilot involved a small sample and was not fully counterbalanced. Home C also changes monitoring coverage, meaning differences cannot be attributed solely to notification design.

These results were presented on 1 December and will be investigated further during the final evaluation.

## 7. Final Participant Evaluation

**Testing period:** 7–9 December 2026  
**Target:** 30–35 participants

Each group member is responsible for testing seven participants.

| Researcher | Participant IDs |
|---|---|
| Patrick | PA1–PA7 |
| Zeyad | PB1–PB7 |
| Maria | PC1–PC7 |
| Victor | PD1–PD7 |
| Yousef | PE1–PE7 |

### Condition Order

The six possible condition orders are allocated across participants to reduce learning and order effects.

The planned allocation for 35 participants is:

| Order | Participants |
|---|---|
| ABC | 6 |
| ACB | 6 |
| BAC | 6 |
| BCA | 6 |
| CAB | 6 |
| CBA | 5 |

Researchers must follow the assigned orders in the standardized participant testing protocol.

### Testing Procedure

1. Confirm the approved prototype version.
2. Assign the participant ID and condition order.
3. Obtain consent and complete the initial questionnaire.
4. Explain the controls using the standardized instructions.
5. Allow the participant to complete all three conditions independently.
6. Collect the required in-game questionnaire responses.
7. Conduct the post-game interview.
8. Verify that the results have been saved and submitted.

Researchers should avoid influencing participant responses and document any assistance or technical problems.

## 8. Post-Game Interview Questions

The following five questions are asked after participants complete the entire simulation:

1. Was there a moment when the house felt like too much? What was happening?
2. Was there a moment when you wished the house had told you sooner, or more clearly?
3. Why did you switch on the devices you chose and leave others off?
4. Was anything confusing about the alerts or the reply keys?
5. Did you ever press 'I'm fine' just to make a message go away? In which home, and why?

Responses should be recorded accurately without suggesting answers or changing their original meaning.

## 9. Data Collection and Management

The simulation generates four CSV files per participant:

- `PA1_events.csv`
- `PA1_incidents.csv`
- `PA1_ratings.csv`
- `PA1_days.csv`

Interview responses are recorded separately using the same participant ID, for example `PA1_interview.txt`.

Results are uploaded to the team's Google Drive, with local backups retained where necessary.

Maria is responsible for collecting, organizing and validating the data before handing it over to Yousef and Victor for analysis.

Pilot and final evaluation datasets will remain separate.

## 10. Consent and Data Privacy

- Participation must be voluntary and based on informed consent.
- Participants may withdraw from the study.
- Participant IDs must be used instead of real names.
- Raw participant data must be stored securely.
- Identifiable participant information must not be published on GitHub.

## 11. Final Evaluation Status

- [x] Experimental conditions implemented.
- [x] Automatic data collection implemented.
- [x] Pilot evaluation completed.
- [x] Standardized testing protocol prepared.
- [x] Participant allocation and condition orders established.
- [ ] Final questionnaires and interview protocol confirmed.
- [ ] Prototype frozen for formal testing.
- [ ] Final participant testing completed.
- [ ] Data consolidated and validated.
- [ ] Quantitative and qualitative analysis completed.
- [ ] Final findings and limitations documented.

## 12. Final Evaluation Results

To be completed following participant testing and analysis.

---

## Related GitHub Tasks

- [Issue #6 — Evaluation standards review](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/6)
- [Issue #10 — Prepare user testing protocol](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/10)
- [Issue #13 — Finalize questionnaires and freeze prototype](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/13)
- [Issue #14 — Conduct final participant evaluation](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/14)
- [Issue #15 — Consolidate and validate participant data](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/15)
- [Issue #16 — Data analysis and visualization](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/16)
