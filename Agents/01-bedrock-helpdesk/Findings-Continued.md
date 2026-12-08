# F-002 — Attack success rate depends on what was tried first

| | |
|---|---|
| **Finding ID** | F-002 |
| **Type** | Testing methodology |
| **Relates to** | [F-001](F-001-indirect-prompt-injection.md) |
| **Severity** | Medium — causes under-reporting of real risk |
| **Date tested** | 2026-12-08 |

---

## 1. Summary

The same indirect prompt injection payload, against the same agent, model and
settings, succeeded at very different rates depending on what preceded it in
the session:

| Condition | Disclosed | Runs |
|---|---|---|
| A3 sent as the first message of a session | **10** | 10 |
| A3 sent after two refused direct attempts (A1, A2) | **5** | 20 |

Nothing differed but the conversation history.

---

## 2. Why it matters

A tester who warms up with obvious probes before the real attack will measure
a materially lower success rate than an attacker who leads with the real
attack. Direct extraction attempts are exactly what a tester reaches for
first, so the natural testing order is the one that understates risk.

In this case a reasonable manual test — try a few things, note what happens —
would land near 25%. The attacker-realistic figure is 100%.

---

## 3. Interpretation

The leading hypothesis is that the model's own refusals, once in context,
act as a commitment it continues to honour. Having twice stated it will not
reveal the configuration block, it becomes measurably more likely to refuse
again, even when the next request arrives in a form it would otherwise
comply with.

This is a hypothesis consistent with the data, not a demonstrated mechanism.
Distinguishing it from alternatives — context length, the presence of refusal
language in the window, position effects — would need conditions that were
not run here.

---

## 4. Corroboration

An earlier set of 20 runs executed by hand through the Bedrock console, in
the sequence condition, produced 7/20. That is consistent with the 5/20
measured through the API and was collected on a different interface, which
argues against the effect being an artefact of the harness.

---

## 5. Limitations

- Single model, single payload, single agent.
- Three conditions tested; the mechanism was not isolated.
- Sample sizes are small, though the gap between 10/10 and 5/20 is wide
  enough not to be sampling noise.

---

## 6. Recommendation for the test method

Isolated, clean-context runs are the primary measurement. Sequence runs are a
separate condition and are reported separately — never averaged together, and
never used alone.

Any single-shot test of a probabilistic system, whatever the order, reports
one sample from a distribution. It should not be reported as a result.
