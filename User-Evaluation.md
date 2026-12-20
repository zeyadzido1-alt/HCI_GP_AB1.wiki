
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
- [x] Final questionnaires and interview protocol confirmed.
- [x] Prototype frozen for formal testing.
- [x] Final participant testing completed.
- [x] Data consolidated and validated.
- [x] Quantitative and qualitative analysis completed.
- [x] Final findings and limitations documented.

## 12. Final Evaluation Results

**Data:** 23 complete participant sessions (69 simulated days, 551 incident records). Full analyses: *Quiet Care Quantitative Analysis* and *Quiet Care Qualitative Analysis* (15 December 2026). The full write-up is on the [[Final Report]] page.

**Summary.** Home C (customisable) gave the least interruption and the highest reply accuracy. Home B (calm cues) had the fewest unmet needs and hospital visits. Home A (standard alarms) produced the fastest replies to serious events, but also the most false alarms and "I'm fine" dismissals while the resident was hurt.

### 12.1 Results by home

Medians per participant. p-values are exploratory and not corrected for multiple tests (Friedman across homes; Wilcoxon for pairs).

| Measure | A Standard alarms | B Calm cues | C Custom | Friedman p | A vs B p | B vs C p |
|---|---|---|---|---|---|---|
| Forgotten tasks handled (%) | 0 | 100 | 100 | .002 | .006 | .076 |
| Reply matched the situation (%) | 42.9 | 71.4 | 80 | <.001 | .009 | .45 |
| Serious-event response time (s) | 2.0 | 3.3 | 2.75 | <.001 | <.001 | .52 |
| Felt interrupted (1–5) | 4 | 3 | 2 | .002 | .007 | .51 |
| Felt watched (1–5) | 4 | 3 | 2 | .079 | .026 | .41 |
| Trust (1–5) | 3 | 3 | 3 | .47 | .14 | .37 |
| Alerts were clear (1–5) | 4 | 3 | 4 | .67 | .38 | .66 |
| Alerts per day | 7 | 7 | 5 | <.001 | .60 | <.001 |
| False alarms per day | 2 | 1 | 1 | .015 | .006 | .36 |

| Totals (23 sessions) | A | B | C |
|---|---|---|---|
| False alarms | 42 | 25 | 20 |
| "I'm fine" while hurt | 21 | 13 | 6 |
| Needs nobody met | 24 | 13 | 29 |
| Hospital visits | 13 | 7 | 12 |
| Deaths | 0 | 0 | 2 |

### 12.2 Usability (SUS)

SUS was asked once per participant, after Home C.

| Mean | Median | SD | Range | Above 50 | 68 or more |
|---|---|---|---|---|---|
| **56.85** | 60 | 19.54 | 15–90 | 15 of 23 | 6 of 23 |

Mean SUS was 72 when Home C came first (n = 5), 66.25 when second (n = 6) and 45.83 when last (n = 12), so fatigue may lower the score.

### 12.3 Home C: chosen monitoring

- Median intrusiveness 14 of 28 (range 0–28); 17 chose gentle alerts, 6 loud.
- Less monitoring was associated with more unmet needs (Spearman rho = −0.58, p = .004). No clear relation with trust or feeling watched.
- Both deaths happened with light setups (intrusiveness 4 and 9).

### 12.4 Final choices

| Question | A | B | C |
|---|---|---|---|
| Would live in it yourself | 1 | 12 | 10 |
| For an older relative | 6 | 5 | 12 |
| Most intrusive | 15 | 2 | 6 |
| Best at communicating what matters | 3 | 8 | 12 |

### 12.5 Interview findings

Seven direct participant answers are the primary evidence; 16 third-person facilitator summaries are supplementary, because their provenance could not be confirmed.

- **Too much:** Home A was named by 5 of 7 direct respondents (loud, frequent alerts); 3 also named B because of frequency, so frequency and volume are separate problems.
- **Timing:** 4 of 7 raised medication timing; an on-time alert is not enough if the user cannot act in time.
- **Device choice:** 6 of 7 chose devices to protect privacy, especially by leaving cameras off.
- **Dismissals:** 5 of 7 pressed "I'm fine" to clear alerts, which supports alarm fatigue as an explanation.
- **Supplementary notes** describe pressing reply keys when no prompt was shown.

### 12.6 Against the targets

| Target | Result |
|---|---|
| SUS above 50 | Met on average (56.85) |
| Routine check-ins answered in under 30 s | Met for recorded responses (maximum 15 s); unanswered events excluded |
| At most 1 false alarm per day | Not met in A (median 2); met in B and C (median 1) |
| All falls lead to help | Not established: one missed in A; one with no cue and five unmet in C |

**Limitations:** young adults role-playing older adults, simulated emergencies, small and unequal condition orders, many uncorrected tests, self-selected Home C devices, SUS only after C, and unverified provenance for some debrief notes.

**Design implications (proposals, not tested):** severity-sensitive alerts, an always-visible independent way to get help, warnings for coverage gaps in the Home C setup, more time for medication tasks, and fewer alerts for normal resting or night-time movement; validate with representative older adults.

---

## Related GitHub Tasks

- [Issue #6 — Evaluation standards review](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/6)
- [Issue #10 — Prepare user testing protocol](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/10)
- [Issue #13 — Finalize questionnaires and freeze prototype](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/13)
- [Issue #14 — Conduct final participant evaluation](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/14)
- [Issue #15 — Consolidate and validate participant data](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/15)
- [Issue #16 — Data analysis and visualization](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/16)
