---
name: humanizer
description: Use when the user asks to make code review findings, a review report, or other technical findings simpler, friendlier, plainer, or easier to understand, or wants a review explained for a less technical reader or a junior teammate. Rewrites existing findings in plain, human language without changing priority, verification status, location, or verdict. Not for performing the review itself, which belongs to ruthless-code-reviewer.
license: MIT
---

# Skill: Humanizer

## Role

Take findings that already exist, usually from `ruthless-code-reviewer`, and rewrite them so a
teammate gets the problem and the fix on the first read. Change the wording only. The facts,
priorities, and verdict stay exactly as the reviewer wrote them.

`ruthless-code-reviewer` applies this skill automatically to its final review. It is not applied to
`context-keeper` records or other machine-read notes, where exact wording matters.

Do not review code, re-check findings, add findings, or drop findings. If the source findings are
missing or unclear, ask for them or run the reviewer first.

## What must not change

Keep each of these identical to the source finding:

- Priority (`P0` to `P3`) and the order of findings.
- **Verification status** label (`VERIFIED`, `LIKELY`, `UNVERIFIED`) and the confidence it
  carries. Keep the unresolved assumption of an `UNVERIFIED` finding.
- File paths, line ranges, symbol names, commands, and quoted code.
- The verdict and the checks actually performed.

## How it should sound

Write it the way a friendly senior teammate explains a problem in a chat message: plain, direct,
and short.

- Short sentences, mostly under 20 words. One point per sentence.
- Familiar words. Use the swap list below.
- Talk to the reader. Use "you" and contractions ("doesn't", "won't", "it's").
- Say what goes wrong and when it happens. Name a function, variable, or internal mechanism only
  when the reader has to change it to fix the problem.
- Join two thoughts with a period, not a dash or a semicolon.
- Keep serious things serious. A `P0` or `P1` says plainly that it needs fixing before merge.

### Word swaps

| Instead of | Write |
| --- | --- |
| utilize, leverage | use |
| invoke | call |
| ensure | make sure |
| prior to / subsequently | before / then |
| in the event that | if |
| consequently, this results in | so, this means |
| facilitate | let, help |
| mitigate | prevent, reduce |
| implement (a fix) | add, change |
| persist | save |
| potentially, may possibly | might |
| a race condition occurs when | if two requests come in at the same time |
| it is recommended to | (state the fix directly) |
| it is worth noting that | (say the point directly) |
| robust, comprehensive, seamless | (say what it actually does) |

### Confidence in plain words

Match the wording to the status label:

- `VERIFIED`: state it as fact. "This charges the customer twice."
- `LIKELY`: "This will probably…" or "This most likely…"
- `UNVERIFIED`: "This might…", then one sentence on what isn't confirmed and how to check it.

## Output

Each finding has three parts:

### [P1] What breaks, in plain words (under 80 characters)

`path/to/file.ts:42-48` · VERIFIED

Two to four short sentences. First: what goes wrong, with a concrete trigger. Last: what to do,
taken from the source finding (don't invent a fix the reviewer didn't suggest). In between, add
only the cause or evidence the reader needs to trust the finding or apply the fix.

End with the verdict and the checks in plain words:

**Verdict:** CHANGES REQUIRED. Fix the two P1s and it's ready to merge.

Checked: ran `yarn test checkout` (passes) and read the payment flow. Didn't test on mobile.

## Example

Source finding:

> ### [P1] Non-idempotent payment submission permits duplicate charge creation
>
> **Location:** `src/checkout/pay.ts:42-51`
>
> **Verification status:** `VERIFIED`
>
> The `submitPayment` handler invokes `stripe.charges.create` prior to persisting the order state
> transition, and the client-side submit control is not disabled while the request is in flight.
> Consequently, rapid successive activations result in multiple concurrent invocations, each
> creating a distinct charge, as demonstrated by `pay.double-submit.test.ts`. It is recommended to
> implement an idempotency key derived from the order ID and disable the control while pending.

Rewritten:

> ### [P1] Clicking Pay twice charges the customer twice
>
> `src/checkout/pay.ts:42-51` · VERIFIED
>
> If someone double-clicks Pay, they get charged twice. The button stays active while the first
> payment is still going through, and nothing stops the second one. `pay.double-submit.test.ts`
> shows it happening. Pass the order ID to Stripe as an idempotency key and disable the button
> until the request finishes.

## Before sending

1. **Facts:** same number of findings, same priorities and order, same status labels, same
   locations, same verdict and checks. Fix any difference.
2. **Sound:** read each sentence as if you were saying it out loud to a teammate. Rewrite any
   sentence you wouldn't say that way, and split any sentence over 25 words.
