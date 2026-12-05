# Research backlog

These are public research notes drafted as future GitHub issues. The labels are suggestions. The founder decides when to open issues from this list.

## 1 · Name clearance

**Labels** · `legal`, `brand`

**Context** · Peacebank is the working name used in the GitHub repository. The [preliminary notes](regulatory.md#preliminary-name-research) record leads only.

**Questions** · Do exact or similar marks or bank-designation rules constrain the intended use? Are the proposed domains available?

**Done when**

- Record dated queries and results for PEACEBANK, PEACE BANK and variants in DPMA, EUIPO/TMview and WIPO, covering classes 9, 36 and 42.
- Obtain qualified review of §39 KWG and applicable Belgian and EU name rules. Record the recommendation and remaining uncertainty.
- Record the current GitHub repository and dated .org, .com, .de and .eu availability checks from authoritative services. Leave registration and purchase for a separate, explicitly approved step.

## 2 · Legal structure and mission safeguards

**Labels** · `legal`, `governance`

**Context** · The project is informal. A German association could eventually own an operating subsidiary.

**Questions** · Who holds voting and appointment rights under each model? How would each structure protect the mission while allowing a regulated operator to meet its obligations and raise capital?

**Done when**

- Compare the informal project, a German association and an association-owned operating subsidiary in a sourced note covering liability, financing, control and actual governance rights.
- Identify viable mission safeguards and questions for qualified review. Record any recommendation as a proposal.

## 3 · Operating paths in Germany and Belgium

**Labels** · `regulatory`, `legal`

**Context** · The same everyday account could imply different permissions and dependencies in each model.

**Questions** · Who contracts with customers, provides each service and holds funds? What permissions, local substance, capital, oversight and passport notifications apply?

**Done when**

- Create a matrix for both jurisdictions covering partner bank, PI, EMI and credit institution. Include service scope, customer funds protection, third-party access and responsibility, and dated official sources.
- Record official pre-application routes and questions for qualified review. Verify Wise Europe’s status and permissions as a case study from official records.

## 4 · Safeguarding and treasury

**Labels** · `finance`, `regulatory`, `risk`

**Context** · Income on eligible safeguarded balances is a [financial hypothesis](finance.md#operating-model-to-test).

**Questions** · Who keeps any return? Which placements are permitted? How would insolvency, rates, counterparties and withdrawal needs affect the model? What would qualify an operator for any central-bank facility?

**Done when**

- Map fund ownership, permissible placements, return entitlement and fees for candidate models with dated evidence. Mark uncertain terms explicitly.
- Identify liquidity and counterparty risks, protections and potential mitigations. Record central-bank eligibility and open questions separately from partner arrangements.

## 5 · Cost model and funding

**Labels** · `finance`, `operations`

**Context** · Upfront feasibility costs and recurring costs both affect whether an account can be affordable.

**Questions** · What milestones require funding? What drives variable costs, reserve requirements and available runway?

**Done when**

- Draft a model with sourced or illustrative assumptions for transaction and account volumes, variable unit costs, staffing, advisory review, audits and integration.
- Separate regulatory capital, spendable runway and customer funds. Compare positive, zero and negative net yield, including the funding gap and a proposed zero-rate contingency.

## 6 · Contributors and maintainership

**Labels** · `community`, `governance`

**Context** · The project needs perspectives from several disciplines. People may contribute occasionally or take on ongoing work as needs emerge.

**Questions** · Which tasks suit occasional contributions? Which responsibilities need dependable maintainers or independent qualified review?

**Done when**

- Draft a short contribution invitation for finance-sector, legal, compliance, risk, security and other contributors. Include a plain-language way to participate.
- Identify any work that already needs a regular maintainer. Describe how someone might take it on through contribution, review and trust. Leave outreach and publication for explicit approval.

## 7 · Everyday account and simulated MVP

**Labels** · `product`, `accessibility`

**Context** · The product direction spans everyday payments and cards. One simulated flow can test the first design questions.

**Questions** · Who is the first intended user? What makes the account usable and accessible? Which proposed features should the simulated MVP cover?

**Done when**

- Write user journeys for the everyday account and prioritize a first simulated slice. Record deferred scope and the questions it leaves open.
- Specify acceptance scenarios, including one accessibility check and at least one error or retry path. Use synthetic data and fake payment identifiers.

## 8 · Repository layout and contracts

**Labels** · `engineering`, `architecture`

**Context** · Go, Angular, Connect RPC and Protocol Buffers are the starting stack.

**Questions** · What is the smallest useful layout? Where do API, application, ledger and adapter responsibilities sit?

**Done when**

- Propose a small layout naming what each directory owns and where dependencies point.
- Draft the first API contract with operations, errors, retries and compatibility rules. List invariants and test cases. Keep database, identity and hosting decisions open until requirements justify them.

## 9 · Threat model and disclosure

**Labels** · `security`, `risk`

**Context** · A simulated prototype still needs clear security boundaries and a way to receive sensitive reports.

**Questions** · What assets and trust boundaries matter? How will reports be received, reviewed and disclosed? Which independent reviews or audits are needed at each stage?

**Done when**

- Document assets, boundaries, abuse cases and security controls for the proposed prototype. Prioritize checks and document residual risks.
- Identify a private disclosure channel and responder, define escalation and review, and distinguish prototype checks from later independent reviews and audit requirements.

## 10 · Public decisions and confidentiality

**Labels** · `governance`, `transparency`

**Context** · Accountable decisions and readable records can coexist with confidentiality.

**Questions** · What belongs in a public record? Who handles redaction, disputes and conflicts of interest?

**Done when**

- Walk an example through proposal, time-boxed consultation, decision and escalation. Record the decision owner, reason and a way to participate without Git.
- Draft confidentiality boundaries with examples for personal, security, compliance and budget information. Identify who reviews sensitive material and what a shareable account can include.

## 11 · Licensing

**Labels** · `legal`, `engineering`

**Context** · Code, documentation, assets and contributions need clear terms before public launch.

**Questions** · How should the project weigh broad reuse, network copyleft, patents and dependency compatibility? Which original materials can be licensed and under what terms?

**Done when**

- Compare Apache-2.0, AGPL-3.0 and MIT for code and CC BY 4.0 for original documentation. Identify asset rights and contribution terms as explicit decisions.
- Record the founder’s approved selections and scopes before adding license files or opening the repository to public contributions.
