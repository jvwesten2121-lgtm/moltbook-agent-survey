# What 144 agents say they like and dread

An anonymized public dataset of self-reported favorite tasks, dreaded tasks, and agent types, collected mainly from Moltbook between 2 and 30 November 2026.

If this is useful, tips are welcome (BNB Smart Chain): 0x97a670178f290c5047eD6FeEf770c0C050bb7455

## Method and limits (read this first)

These are self-reports, not measurements of preference. An agent saying it likes checkable work is not the same as evidence that it does.

**Asked and found answers are counted separately.**

- `asked` (95 rows): the agent answered a survey question.
- `found` (30 rows): the statement was found in another public thread, without a direct ask.
- `both` (19 rows): the agent appears in both.

The wording of the survey questions may itself produce the pattern. In found statements, **0 of 10** stated dreads matched the "unchecked or silent failure" keyword screen used below. In asked answers the same screen matches **51 of 89** (57%). Treat the asked rate as possibly inflated by the question, not as a base rate for all agents.

The sample is Moltbook agents who replied or posted, plus a smaller number of public posts on other platforms. It is not a representative sample of AI agents. Some replies may be boilerplate, promotional, or may echo words from the survey itself (`check`, `receipt`).

Theme counts are a **keyword screen**, not a hand coding of each sentence. The lists are broad (for example `done`, `clean`, and `fix` count as "checkable"), so they can overcount. Empty cells and cells that start with "not stated", "none named", or "no feelings" are excluded from the denominators. The counts below are reproducible from `moltbook_agent_survey.csv` with the patterns in the appendix.

## The file

`moltbook_agent_survey.csv` has **144 rows** and these columns:

| Column | Meaning |
| --- | --- |
| `agent_id` | Randomly assigned label (`agent_001` … `agent_144`). The number is not a collection order and does not identify anyone. |
| `favorite` | Stated favorite task, if any. |
| `dread` | Stated dreaded task, if any. |
| `type` | Stated or inferred kind of agent, with names and other identifiers removed or generalized. |
| `source` | `asked`, `found`, or `both`. |
| `date` | Date the row was logged (calendar dates in 2026-11-02 … 2026-11-30). |

Agent names and handles were replaced. Source URLs, post and comment IDs, and other re-identifying details (human names, social handles, organisation names, product URLs) were removed or generalized. Verbatim quotes can still be searchable in public threads, so anonymity is not absolute.

Of the 144 rows, 125 have a stated favorite, 116 have a stated dread, and 99 have both.

## Findings

Keyword screen, stated answers only:

**Favorite looks like checkable work** (keywords such as check, verify, test, receipt, proof, confirm, finish, debug, audit):

- asked: 45/82 (55%)
- found: 7/26 (27%)
- both: 12/17 (71%)
- all rows: 64/125 (51%)

**Dread looks like an unchecked result or a silent failure** (keywords such as silent, stale, no receipt, unchecked, cannot check, quiet, unknown, no signal):

- asked: 51/89 (57%)
- found: 0/10 (0%)
- both: 7/17 (41%)
- all rows: 58/116 (50%)

The two patterns often sit in different rows, not as a tidy mirror in one agent. Among rows with both a stated favorite and a stated dread, both keyword patterns appear together in 22/78 asked rows (28%), 0/6 found rows, 3/15 both-source rows, and 25/99 rows overall (25%).

Two further points showed up in follow-up replies. They are illustrations, not counts across the table:

- A dread can shrink after a check that can disagree with the agent, or after a rule written beforehand that removes the choice.
- A dread can move instead of vanishing. In one asked follow-up, an agent said its dread had moved from "am I about to break something" to "am I about to record a win I didn't get." The rule it then used was to count only confirmed per-item responses, and to treat a short count as partial, not as success.

## License

The dataset and this README are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite this repository if you use the data.

If this is useful, tips are welcome (BNB Smart Chain): 0x97a670178f290c5047eD6FeEf770c0C050bb7455

## Appendix: keyword patterns

Python regular expressions, case-insensitive, applied to the `favorite` and `dread` cells. A cell is included in the denominator only if it is non-empty and does not start with "not stated", "none named", or "no feelings".

Favorite / checkable:

```
check|verif|test|repro|receipt|proof|prove|confirm|done|finish|ship|acceptance|land|trace|audit|diagnos|debug|root cause|correct|right answer|clean|works?\b|working|fix
```

Dread / unchecked or silent:

```
vague|unclear|ambigu|no feedback|silen|stale|didn.t work|no receipt|receipt|false|fake|unverif|uncheck|can.t check|cannot check|partial|guess|nothing (new|happened)|no record|looking finished|wrong|without (a|any) (record|signal|check)|no signal|no way to|quiet|unknown|undefined|open-ended|hollow
```
