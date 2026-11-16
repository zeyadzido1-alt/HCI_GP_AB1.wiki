**Evaluation page is subjected to change as this is not the final version**

## 1. Study Setup
We will run a within-subject test with 5 to 10 participants (mainly classmates/friends, plus older relatives if we can get them). Everyone will test all three versions of the prototype in a shuffled order so that getting used to the interface doesn't skew the results:

Condition A (Standard Alarms): Loud/bright pop-ups whenever something looks off.
Condition B (Calm Cues): Gentle screen colour shifts, soft audio, and an "I'm fine" button before escalating to the carer.
Condition C (Our Custom Design):[Still in the making].

Before starting, each person gets a 1-minute practice run to learn the layout.

## 2. What We Are Measuring (Metrics)
- Response Accuracy: Did the participant notice the cue and handle it properly? We will also count missed emergencies and false alarms. 
  - Target: 100% of falls escalated to the carer within 2 minutes; max 1 false alarm per simulated week.
- Response Time: How many seconds it takes from when a cue appears on screen to when the user clicks "I'm fine" (or acknowledges the alert).
  - Target: Under 30 seconds for routine check-ins.
- Intrusiveness & Trust: After each condition, participants rate how annoying/invasive it felt and whether they trust it on a 1–5 scale.
- Overall Usability: At the end of the session, participants fill out the standard 10-question System Usability Scale (SUS), followed by a quick 2-minute chat about what felt natural or confusing.
  - Target: SUS score above 50.

## 3. Data the Simulation Needs to Log
To avoid timing things manually with a stopwatch, the prototype should automatically save a CSV file per test session with these columns:
- participant_id (anonymised, e.g., P01, P02 — no real names)
- condition (A, B, or C)
- event_type (e.g., normal_movement, late_wakeup, cooker_on, fall)
- cue_shown_time (timestamp when the cue starts)
- user_action_time (timestamp when the user clicks a button)
- escalated_time (timestamp if/when the alert goes to the carer screen)
- outcome (resolved, escalated, missed, or false_alarm)

## 4. Simple Test Scenario (Prototype v1)
For our first pilot test, we will run a 3-minute scripted day with four steps:
1. 0:00 – 0:45 (Normal routine): Resident walks from the bedroom to the kitchen. System should stay quiet.
2. 0:45 – 1:30 (Late wake-up / staying in one room too long): Triggers a gentle ambient cue. Tests if the user notices it and clicks "I'm fine".
3. 1:30 – 2:15 (Cooker left on): Resident leaves the kitchen with the stove still on. Tests whether the cue escalates properly if ignored.
4. 2:15 – 3:00 (Fall): Resident falls in the living room. Tests fast escalation to the carer view.