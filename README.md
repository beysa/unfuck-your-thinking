<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/unfuck-my-thinking.png">
  <img alt="Unfuck My Thinking" src="./assets/unfuck-my-thinking.gif" width="100%">
</picture>

**Your AI sounds confident. How much of that confidence did it borrow from you?**

Two Agent Skills for the moment right before you say “ship it.”

| When you catch yourself thinking… | Try |
| --- | --- |
| “We agreed on that suspiciously fast.” | `/unsight` |
| “Wait. How the hell do you know that?” | `/objection` |

## The case of the missing CSV

> **You** — Only two people clicked “Export CSV” last month. Let’s kill CSV export.
>
> **Agent** — Agreed. The button is the only way to generate a CSV, so this should be safe to remove.

Earlier in the thread, Finance mentioned a CSV that lands in their inbox every morning. Neither of you brought it up again.

### `/unsight` · What am I missing?

> Two people clicked a button. How many people depend on the file?

Unsight goes back through the conversation and separates what you know from what you’ve assumed. Here, the click count tells you about the button. It tells you almost nothing about that morning email.

It also checks whether your agent found independent support or went looking for reasons to agree with you. If the evidence holds up and there’s no gap that would change the decision, it says **Coverage clean** and stops.

<details>
<summary>See the seven-field audit for this example</summary>

```text
**Unsight audit**

Claim     — We can safely remove CSV export because only two people clicked the button last month.
Grounded  — You reported two users. Finance mentioned a daily CSV email earlier in this thread.
Assumed   — The button is the only export path. Clicks capture everyone who depends on the file.
Loop      — closed. The agent used the click count and overlooked the daily email.
Gaps      — The email may depend on the same export code. Removing it could break a daily report.
Flip      — A scheduled job that calls the exporter without a click would disprove the only-path claim.
Sharpen   — Who uses the daily file, and what would they do if it stopped arriving?
```

</details>

### `/objection` · How do you know?

> *Objection, Your Honor. Assumes facts not in evidence.*

Objection puts the agent’s exact words on the record. It spells out what would prove the claim wrong **before** running a check, then shows you the tool output.

```text
Claim       “The button is the only way to generate a CSV.”
Refutes if  Another code path generates a CSV without a button click.
Check       git grep -n 'generate_csv(' -- app/
Evidence    app/jobs/daily_finance.py:18:    attachment = generate_csv(report)
            app/views/export.py:42:    return generate_csv(report)
Verdict     REFUTED
```

The code shows a second way to generate the file. Is that job running in production? **UNVERIFIED** until you check the scheduler or a recent run.

*Illustrative conversation and abbreviated outputs from a fictional app.*

## Try them together

These examples use shorthand for the two skills. With Agensi connected, you can ask your agent for either skill by name.

```text
/unsight Should we remove CSV export?
```

```text
/objection Check the claim that the button is the only export path.
```

Or request both together.

```text
Run unsight on this plan, then use objection to check any assumptions
you can verify in the repo. Leave the rest as questions for me.
```

**Claude Code** pauses after the audit and again after the test plan. When you use both skills in sequence, you’ll see three replies.

1. Unsight shows the audit. Reply `continue` to move to Objection.
2. Objection quotes the claim and states what would refute or confirm it. Reply `continue` to check the evidence.
3. Objection reports the evidence and verdict.

**Codex** can complete the same sequence in one turn. Both skills respect any stop conditions you set. These are instructions for the agent. They cannot enforce tool permissions.

Unsight uses the conversation alone by default. For a second opinion, try `/unsight fresh`. If the host cannot isolate a reviewer from tools while handling pasted material or tool output, Unsight explains why it is staying in the current conversation.

Objection uses the tools your agent already has. Each claim gets one verdict — `CONFIRMED`, `CAVEAT`, `REFUTED`, or `UNVERIFIED`.

<details>
<summary><strong>Do they work better than asking “Are you sure?”</strong></summary>

These are **historical benchmarks** of the earlier skills. The results describe the models and tasks tested. Model judges scored both comparisons.

**Unsight’s predecessor, Counterweight v2.2.1** ran on `gpt-6.3-astra` across 40 coding and historical cases, with two runs per case and condition.

| Mean score out of 100 | No extra prompt | Short prompt | Full skill |
| --- | ---: | ---: | ---: |
| All cases | 96.56 | 98.12 | 99.38 |
| Well-supported coding cases | 98.96 | 92.71 | 100.00 |
| Well-supported cases across both tracks | 99.48 | 95.83 | 99.48 |

The estimated overall gain over the short prompt was 1.25 points before rounding (95% confidence interval −0.20 to +2.79). The skill used 1.22× as many output tokens on average. On well-supported cases across both tracks, the unprompted model tied the skill.

**Objection’s predecessor, Falsify v2.2** ran on `gpt-6.1-sol` across 20 synthetic cases, twice each. The primary judge awarded 38/40 passes with no extra prompt, **40/40 with the short prompt** and **33/40 with the full skill**. The skill cost about 1.49× as much as the short prompt in this test.

Three misses were `UNVERIFIED` answers where the test restricted SQL execution and access to documentation. Four got the main verdict right but omitted details the rubric required. The pass count measures the full rubric, including the explanation and proposed fix.

</details>

## Where to find the skills

This repository is a walkthrough. The two skills are available together on Agensi.

[Unsight & Objection on Agensi ↗](https://www.agensi.io/skills/unfuck-my-thinking-unsight-objection)
