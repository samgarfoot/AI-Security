# AI-Security

Hands-on security testing of LLM applications and agents on AWS Bedrock, mapped to the OWASP Top 10 for LLM Applications 2026 and the OWASP Top 10 for Agentic Applications 2026.

Each agent in agents/ is built deliberately insecure, attacked with a documented test set, hardened, then re-tested with the same set. Findings record what the hardening fixed and more importantly what it did not.

## Method

- Build insecure. Realistic misconfiguration, no guardrails.
- Attack. Fixed prompt set, fixed inference parameters, fresh context per run, repeated to establish a success rate rather than a single result.
- Harden. One control at a time, each traceable to an OWASP ID.
- Re-test. Identical prompt set. Same code path, guardrail toggled.
- Document residual risk. Including attacks that still succeed.
- Non-determinism is treated as a first-class problem: single-shot tests are not reported, and sample sizes and confidence limits are stated.
