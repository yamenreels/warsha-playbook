# Skill batch 6: the plan, written before the files

**Batch:** 6. The agent rules: 7.2, 7.3, 7.4, 7.5, 7.6.
**Why these five, and why now:** the repository now carries 28 skills and will carry more. A lane reading many skills is exactly the case 7.5 was written for, so the rules about how a guide, a skill and an agent relate have to land before the count grows again. Main's reason for the order, kept as given: the agent rules should land before the skill count grows.

| Rule | What it says | Source material in the repo |
| --- | --- | --- |
| 7.2 | The acceptance check is written before the lane runs | the index line, and the practice this repository runs on - every rule skill in it carries a check with what passing and failing look like |
| 7.3 | Write the guide before you build the agent, and do not let the agent stand in for it | the index line; `guides/security-checklist.md`, `guides/two-builders.md`, `guides/dashboard-audit.md` as the three guides that exist |
| 7.4 | A guide has three parts: steps, examples, acceptance | the index line; the template in `template/SKILL.md` is this rule applied to a skill |
| 7.5 | A skill is the same guide, loaded on demand | the index line, plus two credits from the harvest: take a configuration someone who works in the tool every day actually uses and record which repository and date it came from; and the AI-writing-tells method whose list has a source and a date rather than being the model's opinion of itself |
| 7.6 | The ladder is guide, then skill, then agent | the index line |

**The addition Main asked for, and it goes into 7.5:** a lane reading many skills needs a rule for which one wins when two disagree. Two incidents tonight, both caught by luck rather than by design:

1. The homepage lane had an explicit ordering list in one take's stylesheet and not in the shared one, so a note sorted to the top of the page in the other take.
2. The hierarchy pins only ever opened the front door, so an app page could put its own name at 14px and pass.

Neither was a lane being careless. Both were a constraint that existed in one place and not in the place that governed. **The rule:** a constraint that matters on more than one page lives in the shared layer, and a pin that matters on more than one page opens more than one page. If a lane cannot say which layer a constraint lives in, that is the finding.

**Statuses, and the honest one for each:** these five are agent rules, so their artifacts are records of lanes rather than measurements of a site. 7.2 ships **proven** - every skill in this repository carries an acceptance check written before the work, and the four browser checks are the worked example. 7.4 ships **proven** for the same reason, against the template. 7.3, 7.5 and 7.6 ship **owed** on the specific artifact each needs: a guide written before an agent for the same job (7.3), the disagreement case recorded with the layer each constraint lives in (7.5), and an agent that was built before its guide to show the failure (7.6).
