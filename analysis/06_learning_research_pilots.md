# Learning research pilots

**Status: proposed.** A paper or a promising tutor prompt can earn a trial, not a change to `learn`. Follow the [existing learn loop and amendment rule](05_learn_loop.md). The first 20 resolved predictions remain the baseline; keep pilot scores separate.

## What is worth borrowing?

| Source | Useful difference from `learn` | Decision |
| --- | --- | --- |
| [siv2r/socratic-tutor](https://github.com/siv2r/socratic-tutor) | A short hint ladder makes the next step explicit when the learner is stuck. `learn` already diagnoses gaps and can show a worked step. | Test a **bounded** version of the current gap path, not more questions. Do not import the hooks or session flags. |
| [Arrowheadahp/socratic-tutor](https://github.com/Arrowheadahp/socratic-tutor/blob/main/SKILL.md) | Its teach-back asks for a rule in the learner’s words, a consequence, and a boundary. `learn` already uses fresh Expert cases and cold review. | Later option: test a structured teach-back instead of a normal end-of-decision question, not in addition to it. Do not add a new graduation checklist. |
| [OctavianTocan/teach](https://github.com/OctavianTocan/teach/blob/main/SKILL.md) | It turns a coding session into a quiz. That is useful when reviewing a handoff, but it overlaps with `learn`’s code-based review. | No integration for now. An immediate recap is not proof of independent use a week later. |

These repositories are examples of tutor designs, not evidence that their prompts improve learning. Do not install or copy any of them for this pilot.

## What the papers support

- [Kornell, Hays & Bjork (2009), *Unsuccessful Retrieval Attempts Enhance Subsequent Learning*](https://pubmed.ncbi.nlm.nih.gov/19586265/): attempting an answer before seeing it helped later memory in their experiments. Keep the first guess and the corrective feedback. This does not tell us how many hints a developer needs.
- [Butler (2010), *Repeated Testing Produces Superior Transfer of Learning Relative to Repeated Studying*](https://pubmed.ncbi.nlm.nih.gov/20804289/): practice tests on prose improved performance on new questions a week later versus restudying. That motivates testing a new case after a delay, but does not establish the effect for architecture practice.
- [Shen & Tamkin (2026), *How AI Impacts Skill Formation*](https://arxiv.org/abs/2601.20245) (preprint): in a randomized study with 52 developers learning a new Python library, the AI-assisted group averaged 50% on the immediate quiz versus 67% without AI. The randomized comparison is AI access versus no access; different ways of using AI were observed, not independently assigned. It is a reason to measure unassisted performance, not proof that Socratic tutoring or this pilot works.

## Pilot A: a shorter path out of getting stuck

**Question:** Can a capped hint path reduce stalled turns without hurting the learner’s ability to use the idea unassisted a week later?

- **Baseline:** use the current [Find the gap](../skills/learn/SKILL.md#find-the-gap) path unchanged.
- **Trial:** after the first guess and normal constraint prompt, if the learner is stuck, ask one diagnostic question. If needed, give one clue about what to look at, without naming the solution. If still stuck, show the missing step in a tiny worked example, then ask for one fresh prediction. If the learner asks for the answer, honor the current reveal rule rather than insisting on more hints.
- **Keep fixed:** predict before reveal, one task per turn, same evidence standard and access to feedback. Check the design against a test or the code; say “not measured” when appropriate. A valid alternative design is not marked wrong for being different from the implementation.

### Example card (fictional)

**Practice:** An order is saved, but the phone times out before it sees the response. It retries. What keeps this from creating two orders?

**Diagnostic:** What does the phone actually know after the timeout?

**Clue if needed:** What information could stay the same across both attempts?

**Worked step if needed:** In a mock note-taking service, two requests with the same operation ID can point to the same saved note. The service needs a durable way to recognize the operation, including when requests overlap.

**Delayed check, kept out of the teaching prompt:** A job worker sends a receipt, crashes before acknowledging the job, and gets the job again. What could duplicate the effect, and how would you test your safeguard? Accept alternatives if they name the relevant guarantees and limits. A local “sent” flag alone does not remove the crash window around an external send.

For a real pilot, have someone else prepare alternate unseen cards. The example above is public and is not a scored holdout.

### How to review it

1. Use the current baseline first. Then prepare six pairs of new, comparably difficult learning decisions and unseen transfer prompts. Avoid teaching both sides of a pair with the same underlying mechanism, which would give away the second case. Across pairs balance domains, assign one case per pair to each path by coin flip, and alternate which path goes first. Keep prior familiarity and the usual first guess recorded. Include only cases where the learner gets stuck at the common gate; keep unpaired outcomes separate.
2. At **7 days ± 2 days**, before notes, hints or AI feedback, give one novel case for each practice case. Score the first answer with a rubric written before the session: one point for the failure mechanism, one for a safeguard that fits the constraints, and one for a check that could falsify it. Write the score without the condition label where practical. Note missing or exposed checks instead of replacing them after seeing the results.
3. Track turns from the stuck point to independent fresh prediction or reveal, plus whether a reveal was needed. Compare paired transfer scores first and stalled turns second. Keep pilot records local and use generic labels only; do not commit learner answers or private project details.

**Decision after six scored pairs:** If the trial has no lower total delayed score, no more zero-score checks, and at least one fewer median turn to resolve the stuck point, it earns a second small trial on fresh cases. If delayed scores worsen, keep the existing behaviour. If the data are incomplete or the tradeoff is unclear, call it inconclusive. These are screening rules, not a statistical claim or grounds to ship. Amend the skill only after actual logged failures and owner review.

## Reuse this for the next finding

Record the original link, who was studied and on what task, the comparison and outcome timing, what `learn` already does, one candidate difference, a delayed unassisted check, and a stop rule. Prefer one experiment at a time. An enjoyable lesson, a higher confidence number, or a faster AI-assisted task is not a substitute for using the idea alone.
