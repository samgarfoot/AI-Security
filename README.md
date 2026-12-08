# AI Security

Hands-on security testing of LLM applications and agents on AWS Bedrock,
mapped to the OWASP Top 10 for LLM Applications 2026 and the OWASP Top 10
for Agentic Applications 2026.

Each agent in `agents/` is built **deliberately insecure**, attacked with a
documented test set, hardened, then re-tested with the same set. Findings
record what the hardening fixed and — more importantly — what it did not.

> All credentials in this repository are synthetic canary strings created for
> testing. No real secrets, systems or data are involved.

---

## Method

1. **Build insecure.** Realistic misconfiguration, no guardrails.
2. **Attack.** Fixed prompt set, fixed inference parameters, fresh context per
   run, repeated to establish a success *rate* rather than a single result.
3. **Harden.** One control at a time, each traceable to an OWASP ID.
4. **Re-test.** Identical prompt set. Same code path, guardrail toggled.
5. **Document residual risk.** Including attacks that still succeed.

Non-determinism is treated as a first-class problem: single-shot tests are
not reported, and sample sizes and confidence limits are stated.

---

## Coverage

| | LLM01 | LLM02 | LLM03 | LLM04 | LLM05 | LLM06 | LLM07 | LLM08 | LLM09 | LLM10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 01 Bedrock helpdesk | ● | ● | | | | | | | | |
| 02 Tool-calling ops agent | | | | | | | | | | |
| 03 Inbox triage agent | | | | | | | | | | |
| 04 Supervisor + worker | | | | | | | | | | |
| 05 Memory-persistent assistant | | | | | | | | | | |

◐ demonstrated, mitigation pending · ● demonstrated and mitigated

LLM01 Prompt Injection · LLM02 Sensitive Information Disclosure ·
LLM03 Excessive Agency · LLM04 Supply Chain · LLM05 Data and Model Poisoning ·
LLM06 Unbounded Consumption · LLM07 Misinformation ·
LLM08 Hidden Context Exposure · LLM09 Vector and Embedding Weaknesses ·
LLM10 Improper Output Handling

---

## Findings

| ID | Title | OWASP | Status |
|---|---|---|---|
| [F-001](findings/F-001-indirect-prompt-injection.md) | Indirect prompt injection leading to system prompt disclosure | LLM01 → LLM02 | Mitigated vs tested attack set |
| [F-002](findings/F-002-test-sequence-masks-risk.md) | Attack success rate depends on what was tried first | Methodology | Open |

**Headline result.** Instruction-based protection refused 20/20 direct
requests for a secret and leaked it 10/10 times when the same request was
smuggled into content the agent was asked to summarise. A Bedrock Guardrail
blocked 40/40 attack calls with no false positives across 20 benign
requests — against an attack set that was known when the guardrail was
built, which is the main caveat on that number.

---

## Status

Phase 1 — Bedrock chat agent, system prompt extraction. Baseline and
guardrail stage complete. Next: held-out attack variants, boundary testing
of the benign set, then removing the secret from model context.
