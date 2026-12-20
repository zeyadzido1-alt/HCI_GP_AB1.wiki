**Module:** LZSCC.241 — Human-Computer Interaction  
**Final report lead:** Patrick  
**Last updated:** 20 December 2026

## Abstract

Calm, customisable alerts were less intrusive than standard alarms, and they also produced more appropriate replies. Customisable alerts, however, left more needs unmet, because some participants switched most monitoring off.

Quiet Care is a browser game in which the player lives as Margaret, a 78-year-old woman with a heart condition who lives alone in a monitored flat. Each participant played three simulated days, each in a different home: Home A (standard loud alarms), Home B (calm cues) and Home C (calm or loud cues, with monitoring devices the player chooses). We ran a within-subject study with 23 complete participants, recording automatic interaction logs, ratings after each home, a System Usability Scale (SUS) and a five-question interview.

Home C had the highest share of replies that matched the situation (median 80% against 42.9% in A) and the lowest interruption ratings. Home A gave the fastest replies to serious events, but also the most false alarms (42) and the most “I’m fine” replies while Margaret was hurt (21). Home B had the fewest unmet needs and hospital visits. Mean SUS was 56.85: above our target of 50, below the common benchmark of 68. In Home C, choosing less monitoring was associated with more unmet needs (Spearman rho = −0.58). The findings support calm, severity-sensitive alerts, together with warnings when a chosen setup leaves gaps in emergency coverage.

## 1. Introduction

Smart-home monitoring can help older adults keep living alone, but only if they accept it and react to its alerts. Systems that alarm too often or watch too closely risk being ignored, switched off or resented. Quiet Care studies this balance from the resident’s side: how alerts feel to the person being monitored, and whether she still replies correctly.

The project began with a carer-facing question: how severity-based alerts help carers respond to risks while keeping trust and limiting intrusiveness. After lecturer feedback, we moved the player into the resident’s role, so that the human-computer interaction being studied is between Margaret and her home. A read-only carer screen remained as context.

We asked three questions:

1. **Experience:** How interrupted, watched and trusting do residents feel under standard alarms, calm cues and customisable monitoring?
2. **Behaviour:** Do calm or customisable alerts change how quickly and how appropriately residents reply, including false “I’m fine” replies?
3. **Choice:** When residents choose their own monitoring, how do they trade privacy against safety, and what does that cost?

Section 2 reviews related work. Sections 3 to 5 cover requirements, design and implementation. Section 6 describes the study, Section 7 the results, and Sections 8 to 10 the discussion, limitations and conclusion.

## 2. Background and related work

Four strands of work shape Quiet Care: acceptance of monitoring, alarm fatigue, trust in automation and calm technology.

**Monitoring and acceptance.** Reviews of technology for ageing in place find that acceptance depends on perceived need, usefulness and privacy concerns, not only on what the technology can detect (Peek et al., 2014). Older adults are often positive about home sensors but uneasy about being visible to others, especially through cameras (Demiris et al., 2004). Townsend et al. (2011) describe a trade-off: some residents accept less privacy in exchange for staying independent. Home C makes this trade-off explicit by letting the player pay for coverage in intrusiveness points.

**Alarm fatigue.** When alarms are frequent and often false, people become desensitised and silence or ignore them (Cvach, 2012). This is the “cry wolf” effect described by Breznitz (1984). Home A deliberately reproduces a loud, frequent alarm style so that we can measure this effect, for example as “I’m fine” replies sent while Margaret was hurt.

**Trust in automation.** Trust should match how reliable a system really is (Lee & See, 2004). False alarms push users towards disuse, while over-trust leads to misuse (Parasuraman & Riley, 1997). We therefore rated trust after each home and compared it with false-alarm counts.

**Calm technology and interruption.** Weiser and Brown (1996) argue that technology should move between the edge of attention and its centre only when needed. Interrupting a task has a cost that depends on when the interruption arrives (Adamczyk & Bailey, 2004). Home B applies these ideas with softer, graded cues, and the logs record how cues interrupt Margaret’s daily tasks.

Commercial systems such as Aloe Care Health, CarePredict Tempo and Lively Home combine sensors, activity tracking and emergency calls. They are mostly designed around the carer, which left room for a study of the resident’s experience.

## 3. Research and requirements

The research phase defined Margaret’s risks, the sensors that could detect them, and the requirements the prototype had to meet.

**Persona.** Margaret is 78, lives alone in a four-room flat and has heart problems and high blood pressure. She takes pills twice a day, cooks her own meals and wants to stay independent. Her risks come from the incident list drawn up in the research phase: falls, an oven left on, missed medication, an unlocked front door, prolonged inactivity and sudden health events.

**Functional requirements.** The final prototype meets the 13 functional requirements on the project wiki. Two of them (FR04 daily tasks, FR08 replies to alerts) were revised when the player became the resident instead of the carer. The main ones are:

| ID | Requirement |
| --- | --- |
| FR05–FR07 | Generate incidents, detect them through simulated sensors and show severity-based alerts |
| FR08 | Let the resident reply to alerts |
| FR09, FR13 | Log every interaction and questionnaire answer and export them |
| FR11 | Support Standard, Calm and Custom conditions |
| FR12 | Let the resident choose monitoring devices |

**Non-functional requirements.** The interface had to be usable with minimal instruction, should not rely on colour alone for urgency, should minimise intrusive monitoring and had to run in a standard browser without extra hardware (NFR01, NFR02, NFR05, NFR06).

**Design principles.** From this research we took seven principles: prioritise meaningful alerts over unnecessary ones, communicate severity clearly, avoid colour-only urgency, offer understandable replies, minimise intrusive monitoring, support autonomy and balance realism with usability.

## 4. Design

The three homes share the same flat, tasks and incidents; they differ in how alerts are presented and, in Home C, in which devices are switched on.

| Home | Alert style | Monitoring | What it tests |
| --- | --- | --- | --- |
| A Standard alarms | Loud, red, full-screen alarm text for every alert | All devices on | Baseline: a typical alarm-led system |
| B Calm cues | Soft sound and a short, plain message (“Time for your pills.”), with a follow-up if the problem continues | All devices on | Whether calm presentation changes experience and replies |
| C Custom | The player chooses gentle or loud alerts | The player switches devices on room by room | User control over the privacy and safety trade-off |

**Replies.** In every home Margaret answers with the same four keys: 1 “I’m fine”, 2 call the carer, 3 emergency help, and P for the help pendant. Using the same keys everywhere follows the consistency principle and keeps the comparison fair.

**Home C setup.** Before the Home C day, a setup screen shows each device and its intrusiveness cost, with a running meter out of 28:

| Device | Points |
| --- | --- |
| Motion sensor, per room (5 rooms) | 1 each |
| Smart speaker, per room (5 rooms) | 1 each |
| Door sensor | 1 |
| Pill dispenser reminders | 2 |
| Automatic oven shut-off | 2 |
| Camera, per room (living room, kitchen, hall) | 3 each |
| Bedroom camera | 4 |

There is never a camera in the bathroom. More devices mean that more incidents are detected, but at a higher intrusiveness score, so the cost of privacy is visible while the player builds the setup.

**Severity.** Each incident carries a severity (low, medium or high) and a response window of 8 to 15 seconds. If Margaret does not reply in time, or replies “I’m fine” while the problem continues, the home escalates to the carer or to emergency services. Two low-severity check-ins, a long rest on the sofa and a night-time toilet visit, are deliberate false alarms, so that unnecessary alerts can be counted.

## 5. Implementation

Quiet Care is a single-page browser game written in HTML, CSS, JavaScript and SVG, hosted on GitHub Pages so that participants need only a browser ([live prototype](https://zeyadzido1-alt.github.io/HCI_GP_AB1/grandma-apartment/index.html)).

**The flat and the day.** An isometric four-room flat (bedroom, bathroom, kitchen and living room, joined by a hall) is drawn in SVG with collision detection. The player moves Margaret with WASD or the arrow keys and uses objects with E. Each simulated day lasts three minutes, from 07:00 to night, and contains 12 tasks: get up, wash, cook and eat breakfast, morning pills, rest, use the bathroom, cook and eat dinner, evening pills, lock the door and go to bed.

**Incidents.** Six incidents happen every day: oven left on, missed pills, a fall, the sofa check-in, the unlocked door and the night-time toilet alarm. A seventh, the day’s health event, changes from day to day: a dizzy spell (day 1), a heart attack (day 2) or not getting up in the morning (day 3). Two further events depend on the player: a health warning when pills stay untaken, and an inactivity check-in. Incidents are either detected by the house, which needs the right device switched on, or defined by the story, so that in Home C an incident with no device in that room produces no cue.

**Logging.** Every key press, cue, reply and outcome is logged with game-clock and wall-clock timestamps. Each session exports four CSV files (events, incidents, ratings and days), is kept in the browser’s local storage and is uploaded to a shared Google Drive folder through a Google Apps Script endpoint. Ratings, the SUS and the final choices are asked inside the game, so no data is retyped by hand.

**Carer screen.** A separate read-only page shows the alerts and task progress the carer would see. It gave context but was not part of the evaluation.

The main changes during development were the switch from a carer dashboard to a resident-controlled game (after lecturer feedback), clearer consequences for wrong replies, and the rule-based pill and inactivity events added after the pilot.

## 6. Evaluation method

We ran a within-subject study: every participant played all three homes, one simulated day each, in a varied order.

**Pilot.** Six participants tested an earlier version (18 days, 126 incident records). After the pilot and lecturer feedback we added clearer consequences for wrong replies and the rule-based pill and inactivity events, and fixed the interview protocol.

**Participants.** Each of the five team members was to test seven participants (target 35). Twenty-four sessions could be identified and 23 were complete, giving 69 simulated days, 551 incident records and 10,732 logged events. All complete participants were aged 18 to 24 and were recruited among students and friends; they played Margaret in role. One session (PC4) covered only Homes B and C and was excluded from paired comparisons, as were team test exports.

**Condition order.** The planned allocation balanced all six orders. The orders actually played were ABC 6, BAC 6, ACB 3, CAB 3, BCA 3 and CBA 2, so Home C came last for 12 of 23 participants.

**Procedure.** After consent and a short pre-questionnaire, the facilitator explained the controls with a standard script. The participant played the three days without help, answered ratings after each day, completed the SUS and four final choice questions after the last day, and then took part in the five-question interview. IDs were anonymised (for example PA1) and no names were stored.

**Measures.**

| Type | Measure | Source |
| --- | --- | --- |
| Behaviour | Forgotten tasks handled after a cue; reply matched the situation (match, under- or over-reaction); response time to medium and high incidents; alerts and false alarms per day; “I’m fine” while hurt; unmet needs; hospital visits and deaths | Game logs |
| Experience | Felt interrupted, felt watched, trust, clarity, trade-off and honesty (1–5, after each home) | In-game ratings |
| Usability | System Usability Scale, 10 items (Brooke, 1996) | In-game, once after Home C |
| Preference | Home to live in, home for a relative, most intrusive, best at flagging what matters | In-game, after all three |
| Experience | Five interview questions (moments of overload, late warnings, device choices, confusion, dismissing alerts) | Interview |

**Analysis.** We compared medians per participant. Friedman tests compared the three homes on complete triples, and Wilcoxon signed-rank tests compared pairs. These p-values are exploratory and not corrected for multiple tests. SUS was scored in the standard way and compared with our target of 50 and the benchmark of 68 (Sauro & Lewis, 2016). In Home C, Spearman correlations related intrusiveness score to unmet needs, trust and feeling watched.

Interview answers were coded into themes per question (Braun & Clarke, 2006). Seven records (PB1–PB7) are participants’ own written answers and form the primary evidence. Sixteen are facilitator summaries written in the third person; because we cannot confirm how each was produced, they are treated as supplementary and no quotes are taken from them. Four crossed-out records were excluded.

## 7. Results

Home C gave the least interruption and the most appropriate replies, Home B the safest outcomes, and Home A the fastest but least accurate replies.

### 7.1 Behaviour and ratings

Medians per participant (n = 23; fewer where a home had no scored incident). Ratings are 1–5; lower is better for interrupted and watched.

| Measure | A | B | C | Friedman p | A vs B p | B vs C p |
| --- | --- | --- | --- | --- | --- | --- |
| Forgotten tasks handled after a cue (%) | 0 | 100 | 100 | .002 | .006 | .076 |
| Reply matched the situation (%) | 42.9 | 71.4 | 80 | <.001 | .009 | .45 |
| Response time, serious incidents (s) | 2.0 | 3.3 | 2.75 | <.001 | <.001 | .52 |
| Alerts per day | 7 | 7 | 5 | <.001 | .60 | <.001 |
| False alarms per day | 2 | 1 | 1 | .015 | .006 | .36 |
| Unmet needs per day | 1 | 0 | 1 | .065 | .12 | .060 |
| Felt interrupted | 4 | 3 | 2 | .002 | .007 | .51 |
| Felt watched | 4 | 3 | 2 | .079 | .026 | .41 |
| Trust | 3 | 3 | 3 | .47 | .14 | .37 |
| Alerts were clear | 4 | 3 | 4 | .67 | .38 | .66 |

Compared with A, calm cues (B) raised the median share of forgotten tasks handled from 0% to 100% and reply accuracy from 42.9% to 71.4%. Replies in A were about a second faster, which fits an alarm that demands attention. Home C reduced alerts per day relative to B, most likely because fewer devices were switched on. Trust and clarity did not differ between homes.

### 7.2 Safety outcomes

Across all 23 sessions, Home A produced the most false alarms and the most “I’m fine” replies while Margaret was hurt; Home C produced the most unmet needs and the only two deaths.

| Totals across 23 complete sessions | A | B | C |
|---|---|---|---|
| False alarms | **42** | 25 | 20 |
| "I'm fine" while hurt | **21** | 13 | 6 |
| Needs nobody met | 24 | 13 | **29** |
| Hospital visits | **13** | 7 | 12 |
| Deaths | 0 | 0 | **2** |

*Source: Quiet Care game logs (quantitative analysis, 15 Dec 2026). A third death in the incomplete session PC4 is excluded.*

The louder home did not make Margaret safer: it caused more dismissals while she was hurt, and B, with the same devices, had about half as many hospital visits. Home C’s unmet needs went with lighter setups (Section 7.4).

### 7.3 Usability

Mean SUS was **56.85** (median 60, SD 19.54, range 15–90). Fifteen of 23 participants scored above 50 and 6 reached 68 or more. SUS was asked once, after Home C, so it rates the whole game rather than one home. Scores fell with C’s position in the order: 72 when C came first (n = 5), 66.25 second (n = 6) and 45.83 last (n = 12), which suggests fatigue, although the groups are small and unequal.

### 7.4 Home C: chosen monitoring

Participants chose a median intrusiveness of 14 out of 28 (range 0–28), and 17 of 23 chose gentle alerts. The most common devices were the oven shut-off (20) and pill reminders (20); 17 switched on at least one camera, 4 the bedroom camera, and 2 no devices at all. Less monitoring went with more unmet needs (Spearman rho = −0.58, p = .004, n = 23). Intrusiveness was not clearly related to trust (rho = .19, p = .38) or to feeling watched (rho = −.01, p = .95). Both deaths happened with light setups, scoring 4 and 9.

### 7.5 Final choices

| Question | A | B | C |
| --- | --- | --- | --- |
| Home you would live in yourself | 1 | 12 | 10 |
| Home for an older relative living alone | 6 | 5 | 12 |
| Most intrusive home | 15 | 2 | 6 |
| Best at telling you what was important | 3 | 8 | 12 |

Twenty-two of 23 would live in B or C themselves. For a relative, more chose C, and 6 chose the loud Home A.

### 7.6 Interviews

The seven direct answers point to four themes; the 16 supplementary summaries are mostly consistent with them.

| Theme | Direct answers (of 7) | Example |
| --- | --- | --- |
| Too much: loud and frequent alerts | 5 named Home A, 3 named Home B | “it made me panick because the alerts were too much in how loud they are and frequent” (PB1) |
| Not enough time to act, especially for pills | 4 raised medication timing; 2 more wanted more time for tasks | “not enough time allocated for me to go to the pill station and actually take the pills” (PB2) |
| Devices chosen to protect privacy | 6 (PB1–PB6); PB7 preferred cameras for safety | “i would never want someone watching my every move” (PB3) |
| Pressed “I’m fine” to clear an alert | 5 yes, 1 unclear, 1 no | — |

The supplementary summaries add two observations to check in future work: participants pressing reply keys when no prompt was shown (13 summaries), and regret after switching monitoring off. Direct answers about confusion were mixed; PB2 found it hard to choose the right reply, and several found the controls clear.

## 8. Discussion

The results suggest that quieter alerts help residents reply well, but that letting residents choose less monitoring needs safeguards.

**Fast is not the same as right.** Home A got the quickest replies, yet the lowest reply accuracy and the most “I’m fine” replies while Margaret was hurt. Five of seven direct respondents said they pressed “I’m fine” just to clear an alert. This matches alarm fatigue and the cry-wolf effect (Cvach, 2012; Breznitz, 1984): frequent, loud and often false alarms teach users to silence the system. A reply of “I’m fine” should therefore not be read as proof of wellbeing.

**Calm cues kept safety while lowering intrusion.** Home B had the same devices as A, but participants handled more forgotten tasks, felt less interrupted and had fewer hospital visits. This supports calm technology (Weiser & Brown, 1996): alerts that sit at the edge of attention and come forward only when needed. However, three direct respondents also found B too much, which shows that frequency of interruption matters separately from volume (Adamczyk & Bailey, 2004).

**Choice exposes the privacy–safety trade-off.** In Home C most participants paid for privacy: the median setup used half the available points and only 4 of 23 chose the bedroom camera. Privacy was the main reason in six of seven direct answers. The cost appeared as more unmet needs and both deaths in light setups, which reflects the trade-off described by Townsend et al. (2011). Participants could not see what their choices left uncovered, which breaks the principle of making system status visible (Nielsen, 1994). A setup screen should warn which emergencies a configuration can no longer detect.

**Trust did not follow reliability.** Median trust was 3 in every home, although false alarms differed by a factor of two. Trust also did not follow the Home C setup. Lee and See (2004) argue that trust should be calibrated to how reliable a system is; a short session may be too brief for that calibration to happen.

**For myself or for a relative.** Participants preferred B or C for themselves (22 of 23) but chose C, or even A, more often for an older relative. People seem to accept more monitoring for others than for themselves, which is a reason to design with older adults rather than for them.

**Mental models of the controls.** Supplementary notes describe players pressing reply keys when no prompt was open. If confirmed, this would point to a gap between the user’s model (“I can always call for help”) and the system’s prompt-dependent design (Norman, 2013). An always-available help action, independent of prompts, would close it.

## 9. Limitations and future work

The results are indicative: the sample, setting and design all limit how far they generalise.

**Limitations.**

- **Participants.** All 23 were young adults aged 18 to 24 who role-played an older woman. Older adults may react to alerts, cameras and controls differently.
- **Sample and order.** We reached 23 of the planned 35 participants, and the six condition orders were unequal (from 2 to 6 each). Home C was played last by 12 participants, so order and fatigue effects may remain.
- **SUS timing.** SUS was asked only once, after Home C, so it cannot compare the three homes, and its score fell when C came last.
- **Confounded Home C.** Home C changes both monitoring coverage and alert style, so differences between B and C cannot be attributed to either one alone. Fewer false alarms in C may reflect less detection rather than smarter alerts.
- **Statistics.** Many tests were run without correction for multiple comparisons, so individual p-values should be read as exploratory.
- **Simulation.** Emergencies are simulated with short response windows; a real fall or heart attack feels nothing like a game.
- **Interview evidence.** Only seven records are participants’ own answers. Sixteen are third-person summaries whose provenance could not be confirmed, and there was no independent second coder.
- **Data provenance.** Sessions were collected by five facilitators and uploaded automatically, but the data cannot be independently authenticated.

**Future work.** The following changes follow from the findings but have not been tested:

1. **Severity-sensitive alerts:** gentle cues for low-risk events, stronger ones only for falls and health events.
2. **Persistent, independent help:** a help action that works at any time, not only when a prompt is open.
3. **Coverage warnings:** the Home C setup should say which emergencies a configuration can no longer detect.
4. **More time to act:** longer windows for medication and tasks, and fewer alerts for normal resting and night-time movement.
5. **Study design:** fully balanced orders, SUS after every home, and separate conditions for alert style and coverage.
6. **Validation with older adults:** test with representative older users and, where possible, their carers.

## 10. Conclusion

Calm alerts made the monitored home feel less intrusive without making it less safe, while unguided choice over monitoring did make it less safe.

Across 23 participants, standard alarms produced quick but often wrong replies, frequent false alarms and “I’m fine” replies while Margaret was hurt. Calm cues with full coverage gave the best balance of experience and safety. Customisable monitoring was preferred and least interrupting, but participants who chose light setups left more needs unmet. A resident-centred smart home should therefore use calm, severity-sensitive alerts, keep an independent way to call for help, and warn residents clearly when their privacy choices leave them unprotected. These conclusions should next be tested with older adults themselves.

## References

Adamczyk, P. D., & Bailey, B. P. (2004). If not now, when? The effects of interruption at different moments within task execution. In *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI ‘04)* (pp. 271–278). ACM.

Braun, V., & Clarke, V. (2006). Using thematic analysis in psychology. *Qualitative Research in Psychology, 3*(2), 77–101.

Breznitz, S. (1984). *Cry wolf: The psychology of false alarms*. Lawrence Erlbaum Associates.

Brooke, J. (1996). SUS: A “quick and dirty” usability scale. In P. W. Jordan, B. Thomas, B. A. Weerdmeester, & I. L. McClelland (Eds.), *Usability evaluation in industry* (pp. 189–194). Taylor & Francis.

Cvach, M. (2012). Monitor alarm fatigue: An integrative review. *Biomedical Instrumentation & Technology, 46*(4), 268–277.

Demiris, G., Rantz, M. J., Aud, M. A., Marek, K. D., Tyrer, H. W., Skubic, M., & Hussam, A. A. (2004). Older adults’ attitudes towards and perceptions of “smart home” technologies: A pilot study. *Medical Informatics and the Internet in Medicine, 29*(2), 87–94.

Lee, J. D., & See, K. A. (2004). Trust in automation: Designing for appropriate reliance. *Human Factors, 46*(1), 50–80.

Nielsen, J. (1994). Enhancing the explanatory power of usability heuristics. In *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI ‘94)* (pp. 152–158). ACM.

Norman, D. A. (2013). *The design of everyday things* (Revised and expanded ed.). Basic Books.

Parasuraman, R., & Riley, V. (1997). Humans and automation: Use, misuse, disuse, abuse. *Human Factors, 39*(2), 230–253.

Peek, S. T. M., Wouters, E. J. M., van Hoof, J., Luijkx, K. G., Boeije, H. R., & Vrijhoef, H. J. M. (2014). Factors influencing acceptance of technology for aging in place: A systematic review. *International Journal of Medical Informatics, 83*(4), 235–248.

Sauro, J., & Lewis, J. R. (2016). *Quantifying the user experience: Practical statistics for user research* (2nd ed.). Morgan Kaufmann.

Townsend, D., Knoefel, F., & Goubran, R. (2011). Privacy versus autonomy: A tradeoff model for smart home monitoring technologies. In *2011 Annual International Conference of the IEEE Engineering in Medicine and Biology Society* (pp. 4749–4752). IEEE.

Weiser, M., & Brown, J. S. (1996). Designing calm technology. *PowerGrid Journal, 1*(1).

**Project sources:** [GitHub repository](https://github.com/zeyadzido1-alt/HCI_GP_AB1) · [project wiki](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki) · [live prototype](https://zeyadzido1-alt.github.io/HCI_GP_AB1/grandma-apartment/index.html) · Quiet Care Quantitative Analysis and Qualitative Analysis (15 December 2026).

## Appendix: team contributions

Every member tested participants with the shared protocol; the table lists each member’s main roles. Weekly detail and evidence are in the [Weekly Progress Logs](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Weekly-Progress-Logs).

| Member | Development role | Final-phase role | Main evidence |
| --- | --- | --- | --- |
| Zeyad | Project Manager, Documentation Co-Lead | Presentation Lead, project management and quality control | Final presentation (#18), review and submission (#19), wiki |
| Yousef | Research Lead, Documentation Co-Lead | Data Analysis Lead | [Research and Requirements](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Research-and-Requirements), analysis (#16) |
| Victor | Design Lead, Implementation Co-Lead | Data Analysis Support | Prototype, [Design and Prototyping](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/Design-and-Prototyping), analysis (#16) |
| Maria | Implementation Co-Lead | Data Management and Technical Support | Prototype, data consolidation (#15) |
| Patrick | Evaluation Lead | Final Report Lead | [User Evaluation](https://github.com/zeyadzido1-alt/HCI_GP_AB1/wiki/User-Evaluation), testing protocol (#10), questionnaires (#13), final report (#17) |
