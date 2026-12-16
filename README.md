# ui-states

Design every interface state, not just the happy path. Use when building frontend screens, forms, lists, dashboards or any UI that loads data, can be empty, or can fail. Covers Loading; Empty; Error; Partial. For anyone doing ui states with an AI agent who wants it right first time.

Part of the 99-skill locked kit at [aruntito/skills](https://github.com/aruntito/skills). Works with Muse, ChatGPT, Codex, Cursor, Grok Bot and any AI agent.

## Install

```bash
npx skills add aruntito/ui-states
```

Full kit: `npx skills add aruntito/skills --all`. Each AI installs through its own route, see [PORTABILITY.md](PORTABILITY.md).

## The skill, explained


Every screen has more states than the one in the design file. Users meet the others first.

## The method

1. **Loading:** skeleton or progress that matches the layout, no layout jump when data lands.
2. **Empty:** explain why it is empty and give the one action that fills it. Never a blank box.
3. **Error:** plain words what failed, what is safe, and a retry that actually retries.
4. **Partial:** show what loaded, mark what did not, never fake completeness.
5. **Success:** confirm what happened in the place the user is looking.
6. **Disabled and permission states:** say why, and what unlocks it.

## Rules

- A screen is not done until loading, empty, error and success all render deliberately.
- Never show a spinner forever; every wait needs a timeout and an exit.
- Teach the reflex: happy path is one state of six.

## When to use this

Use ui-states when building frontend screens, forms, lists, dashboards or any UI that loads data, can be empty, or can fail. Do not use it as a substitute for the specialist skill that owns the actual task; this skill governs how the work is approached, checked and finished.


## What, why, who, how

**What:** Design every interface state, not just the happy path.

**Why:** Every screen has more states than the one in the design file. Users meet the others first. Without this skill, the work usually fails in the predictable ways listed under anti-patterns, and the failure is discovered late, when fixing it costs the most.

**Who:** Anyone doing this work with an AI agent, especially when building frontend screens, forms, lists, dashboards or any UI that loads data, can be empty, or can fail, plus the agent itself, which needs the guardrails written down. If you already do this well, use it as the checklist that catches the skipped step.

**How:** Work the 6 method steps below in order, starting with: **Loading:** skeleton or progress that matches the layout, no layout jump when data lands. Keep the evidence each step produces; the next step depends on it.

**When:** Use it when building frontend screens, forms, lists, dashboards or any UI that loads data, can be empty, or can fail. Earlier is cheaper: corrections get harder and more expensive after launch, sending, merging or publishing.

**Where:** Wherever this work will be judged later: the repo, document, thread, dashboard or product surface named in the request, so the proof sits beside the result.

**Why yes:** Because a screen is not done until loading, empty, error and success all render deliberately, and this method is built to catch exactly that before it reaches a user, customer or teammate.

**Why not:** Skip the full method only when the task is tiny, reversible and nobody else is affected. If money, trust, public claims or another person's time are involved, the short version is false economy.

## Diagram

```mermaid
flowchart TD
    S0["Loading"] --> S1["Empty"] --> S2["Error"] --> S3["Partial"] --> S4["Success"] --> S5["Disabled and permission states"]
```

Read it top to bottom. Each box in ui states must leave evidence the next box can trust. Stuck on a box means stop and name the gap, not skip it.

## Worked example

Scenario: you are building frontend screens, forms, lists, dashboards or any UI that loads data, can be empty, or can fail. A careful run:

1. **Loading:** skeleton or progress that matches the layout, no layout jump when data lands..
2. **Empty:** explain why it is empty and give the one action that fills it. Never a blank box..
3. **Error:** plain words what failed, what is safe, and a retry that actually retries..
4. **Partial:** show what loaded, mark what did not, never fake completeness..
5. **Success:** confirm what happened in the place the user is looking..
6. **Disabled and permission states:** say why, and what unlocks it..

The output is the ui-states result plus its evidence trail: checked, changed, still uncertain, and what happens next.

## Anti-patterns this prevents

- Ignoring this rule: a screen is not done until loading, empty, error and success all render deliberately.
- Ignoring this rule: never show a spinner forever; every wait needs a timeout and an exit.
- Ignoring this rule: teach the reflex: happy path is one state of six.

## Finish checklist

- [ ] **Loading:** skeleton or progress that matches the layout, no layout jump when data lands
- [ ] **Empty:** explain why it is empty and give the one action that fills it. Never a blank box
- [ ] **Error:** plain words what failed, what is safe, and a retry that actually retries
- [ ] **Partial:** show what loaded, mark what did not, never fake completeness
- [ ] **Success:** confirm what happened in the place the user is looking
- [ ] **Disabled and permission states:** say why, and what unlocks it
- [ ] Result verified against the original request, not against effort spent
- [ ] Uncertainties and skipped checks named plainly
- [ ] Next step and owner clear

## Numbers, honestly

Real numbers for this skill, no invented statistics:

- Method steps: 6. Skipping one is a named decision, not a shortcut.
- Kit size: 99 skills, locked. This is one of them, with its own repo and evals.
- Cost of doing it: minutes of structure before the work starts.
- Cost of skipping it: rework after the work looks finished, which is where trust and money actually leak.
- Pass bar: every checklist item done, or the skipped item named with a reason.

Checklist items to pass: 9. Description length: 283 characters, written to trigger this skill and not its neighbours.

Plain rule for ui states: pay the small cost early and in the open. Late fixes are rushed, private and expensive.

## Quick start

In one line: Design every interface state, not just the happy path.

Start here: **Loading:** skeleton or progress that matches the layout, no layout jump when data lands.

You need before starting: the actual ui states request in writing, who it affects, access to the system or document involved, and permission for anything that sends, publishes, pays or deletes.

You get at the end: the ui states work finished, proof it was checked live, open risks named in plain words, and one clear next step.

## Do and do not

| Do | Do not |
| --- | --- |
| Start with: **Loading:** skeleton or progress that matches the layout, no layout jump when data lands | Jump straight to the visible output |
| Name uncertainty plainly | Invent facts, numbers or history |
| Verify the live result | Trust a success screen or a memory |
| Finish with: **Disabled and permission states:** say why, and what unlocks it | Call it done on a success screen |

## Common mistakes

- Rushing past step 1 (**Loading:** skeleton or progress that matches the layout, no layout jump when data lands.) because the output already looks finished.
- Rushing past step 2 (**Empty:** explain why it is empty and give the one action that fills it. Never a blank box.) because the output already looks finished.
- Rushing past step 3 (**Error:** plain words what failed, what is safe, and a retry that actually retries.) because the output already looks finished.

## If it goes wrong

Stop before the damage spreads. For ui-states, first protect what cannot be recreated: data, money, trust, or the other person's time. Then state plainly what happened, fix the smallest cause, redo the failed step (**Loading:** skeleton or progress that matches the layout, no layout jump when data lands), and verify the live result again before saying it is fixed.

## Questions people ask

**Is this overkill for small work?** If the work touches ui states and anyone else sees the result, no. For a private draft nobody will act on, do step one (**Loading:** skeleton or progress that matches the layout, no layout jump when data lands) and the final check only.

**What if a step cannot be done?** Say which step, why, and what risk remains. For ui-states, the risky gap is usually: a screen is not done until loading, empty, error and success all render deliberately.

**How do I know it worked?** The last step is done and evidenced: **Disabled and permission states:** say why, and what unlocks it. If you cannot point to that evidence, it is not done yet.

## Trigger phrases

Use ui-states when the request sounds like: "this work comes up", "help me with ui states", or any task where skipping **Loading:** skeleton or progress that matches the layout, no layout jump when data lands would cause rework. If none of those match, another skill probably owns it.

## Output format

Report in this order: what was done, evidence checked, what is still uncertain, next step and owner. For ui-states, the evidence must cover the final step: **Disabled and permission states:** say why, and what unlocks it.

## Before and after

Before: **Loading:** skeleton or progress that matches the layout, no layout jump when data lands skipped, output looks finished, mistakes surface late.
After ui-states: **Disabled and permission states:** say why, and what unlocks it is evidenced, uncertainty named early, anyone can check it in minutes.

## Related skills

Pair ui-states with brief-first when the request is vague, think-first before you act, and verify-first before you claim it is done.

## License

MIT. By Arun Dharavath, Founder and CEO of TITORA.
