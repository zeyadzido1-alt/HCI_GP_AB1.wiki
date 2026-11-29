
# User Evaluation

**Evaluation Lead:** Patrick  
**Status:** Preliminary evaluation plan  

**Evaluation page is subjected to change as this is not the final version**

## 1. Study Setup

We will run a within-subject test with 5 to 10 participants (mainly classmates/friends, plus older relatives if we can get them). Everyone will test all three versions of the prototype in a shuffled order so that getting used to the interface doesn't skew the results:

- **Condition A (Standard Alarms):** Loud/bright pop-ups whenever something looks off.
- **Condition B (Calm Cues):** Gentle screen colour shifts, soft audio, and an "I'm fine" button before escalating to the carer.
- **Condition C (Our Custom Design):** ## Condition C — Choose-Your-Coverage (Proposal)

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

## Additional Evaluation Planning

The following sections identify additional requirements and outstanding decisions for review by the Evaluation Lead. They do not replace the preliminary methodology above.

## 5. Alignment with the Research Question

The final evaluation should establish how effectively severity-based alerts support caregiver decision-making while maintaining trust and minimizing intrusiveness.

Before finalizing the methodology, the group should confirm:

- Whether participants will act as residents, carers or both.
- How each experimental condition relates to the research question.
- Whether all three conditions are feasible within the remaining development time.
- How appropriate caregiver responses will be defined and measured.
- Whether the proposed performance targets are suitable for the final simulation duration.
- Whether usability will be measured separately for each condition or across the overall system.

## 6. Participant Consent and Data Privacy

Before conducting participant testing:

- Explain the purpose of the study and the participant's role.
- Obtain informed consent.
- Explain what interaction data will be collected.
- Ensure participation is voluntary.
- Allow participants to withdraw from the study.
- Avoid collecting unnecessary personal information.
- Store evaluation data securely.
- Follow university requirements for participant research and data handling.

Participant consent materials and instructions are to be prepared by the Evaluation Lead.

## 7. Evaluation Preparation Checklist

### Study Design

- [ ] Finalize experimental conditions.
- [ ] Confirm participant roles and tasks.
- [ ] Finalize incident scenarios.
- [ ] Define correct and incorrect responses.
- [ ] Finalize performance targets.
- [ ] Prepare participant instructions.
- [ ] Prepare consent materials.
- [ ] Prepare questionnaires and interview questions.

### Technical Requirements

- [ ] Implement required household incidents.
- [ ] Implement the agreed alert conditions.
- [ ] Implement participant response options.
- [ ] Implement automatic timestamp logging.
- [ ] Implement CSV data export.
- [ ] Verify that the collected data supports the evaluation metrics.
- [ ] Conduct a pilot test before formal participant testing.

### Participant Evaluation

- [ ] Recruit at least five participants.
- [ ] Conduct evaluation sessions.
- [ ] Collect questionnaire responses.
- [ ] Collect qualitative feedback.
- [ ] Analyse quantitative and qualitative results.
- [ ] Document findings, limitations and recommended improvements.

## 8. Proposed Evaluation Timeline

| Period | Objective |
|---|---|
| 23–29 November | Finalize evaluation methodology and communicate technical requirements to the implementation leads. |
| 30 November–6 December | Verify evaluation functionality, prepare participant materials and conduct a pilot test. |
| 7–13 December | Conduct participant testing and analyse collected data. |
| 14–17 December | Incorporate evaluation findings into the final report and presentation. |

These are proposed internal milestones, subject to group agreement and prototype readiness.

## 9. Evaluation Results

To be completed following participant testing.

### Participant Overview

### Quantitative Results

### Qualitative Feedback

### Comparison Between Experimental Conditions

### Usability Findings

### Limitations

### Recommended Improvements

---

## Related GitHub Tasks

- [Issue #6 — Evaluation standards review](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/6)
- [Issue #10 — Prepare user testing protocol](https://github.com/zeyadzido1-alt/HCI_GP_AB1/issues/10)
