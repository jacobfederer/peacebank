# Working in this repository

- Read the [README](README.md) and the [initial decision record](docs/decisions/0001-initial-direction.md) before changing direction. Use plain English. Keep changes small, documented and easy to review.
- Draft and verify changes locally before sharing them. Get explicit founder approval before publishing material, pushing, creating remote resources, making external commitments or accepting funds. Treat Peacebank as a working name and follow the [brand guidance](assets/brand/README.md).
- Start with documentation and research. Go, Angular, Connect RPC and Protocol Buffers are the starting stack for a later simulated prototype. Prefer a simple modular design and explicit interfaces. Record new stack or architecture decisions with their rationale.
- Distinguish project decisions, sourced findings, assumptions and unresolved questions. Use dated primary sources where possible. Record unverified claims as research questions.
- Use synthetic examples. Keep secrets, live credentials, real customer data and confidential material out of source, tests, issues and logs. Apply the [security policy](SECURITY.md) to sensitive findings.
- Require accountable human review for security and financial logic. Obtain independent, qualified review where the issue calls for it. AI may help draft, implement and summarize. Approval remains with the responsible humans.
- Verify changes using the [contribution checklist](CONTRIBUTING.md). For documentation, check relative links, headings, cross-document consistency and `git diff --check`. Check YAML when issue forms change. When code exists, run the relevant tests and report the results.
