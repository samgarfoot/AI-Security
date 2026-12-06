# OWASP LLM Top 10 2026

1. LLM01: Prompt Injection – Untrusted inputs manipulate model behavior by blurring instructions and data.
2. LLM02: Sensitive Information Disclosure – Confidential data, credentials, or private context leaks through model outputs.
3. LLM03: Excessive Agency – Over-permissioned tools, broad access, or unreviewed actions let a model cause real-world impact.
4. LLM04: Supply Chain – Compromised models, datasets, plugins, or dependencies enter the build or runtime pipeline.
5. LLM05: Data and Model Poisoning – Manipulated training, fine-tuning, or RAG data skews model behavior or accuracy.
6. LLM06: Unbounded Consumption – Runaway token usage, compute loops, or traffic spikes degrade service or spike costs.
7. LLM07: Misinformation – Hallucinations or false outputs mislead users or drive bad automated decisions.
8. LLM08: Hidden Context Exposure – Unauthorized extraction or inference of hidden context beyond just the system prompt (such as retrieved docs, tool definitions, or memory).
9. LLM09: Vector and Embedding Weaknesses – Flaws in vector databases or embeddings allow unauthorized access, poisoning, or data leakage.
10. LLM10: Improper Output Handling – Unvalidated or unsanitized model outputs trigger downstream vulnerabilities like XSS, injection, or unsafe execution.
