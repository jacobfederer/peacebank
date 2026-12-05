# Technology

Use this starting stack when a simulated prototype is scoped. Revisit a choice through a short decision record if evidence shows the project should change it.

| Component | Starting choice |
| --- | --- |
| Backend | Go in one deployable application with modules organized by responsibility |
| Web client | Angular |
| API | Connect RPC with versioned Protocol Buffer contracts |

## Boundaries for a later prototype

Start with accounts and simulated ledger/transfer logic in one backend. The UI calls the API. The application coordinates commands, while ledger logic owns balances and postings. Keep storage and simulation adapters behind explicit interfaces so the core can be tested without an external system. Use a short protocol contract to define operations, inputs, errors and retry behavior before building screens. Document compatibility when changing a contract.

One possible first slice is a synthetic user opening a simulated account, seeing a balance, and transferring simulated funds between test accounts. Test the behavior first, including unbalanced postings, invalid amounts, insufficient funds, duplicate requests and concurrent updates. A retry must produce one transfer and one set of postings. Check authorization at the API boundary, auditability and keyboard use in the web flow. Use synthetic data and fake payment identifiers. Real payment, card, bank and identity integrations are outside the prototype scope.

Database, hosting, identity, code generation and detailed layout are open decisions. Introduce infrastructure when a documented requirement calls for it. Relevant follow-ups include the [simulated product scope](backlog.md#7--everyday-account-and-simulated-mvp), [repository and API design](backlog.md#8--repository-layout-and-contracts) and [security review](backlog.md#9--threat-model-and-disclosure).

## Licensing

| Candidate | Scope | What to weigh |
| --- | --- | --- |
| Apache-2.0 | Code | Permissive reuse with an express patent grant and notice obligations. [License text](https://www.apache.org/licenses/LICENSE-2.0). |
| AGPL-3.0 | Code | Copyleft with a requirement to offer corresponding source to users interacting remotely with a modified version. Evaluate compatibility with dependencies and integrations. [License text](https://opensource.org/license/agpl-3.0). |
| MIT | Code | Short permissive terms requiring preservation of the copyright and permission notice. The text has no express patent grant. [License text](https://opensource.org/license/mit). |
| CC BY 4.0 | Original documentation | Allows reuse and adaptation, including commercial reuse, subject to attribution and change notices. Verify rights to any third-party material. [License terms](https://creativecommons.org/licenses/by/4.0/). |

License selection is open for code, original documentation and assets. Approve explicit outbound licenses and inbound contribution terms before publishing source or accepting public contributions. Record the approved scope and required notices in a decision. See the [licensing backlog item](backlog.md#11--licensing).
