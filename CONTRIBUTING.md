# Contributing

Peacebank is a founder-led project in local development. The [backlog](docs/backlog.md) lists open questions people can help investigate. A concise description of a problem or a source with a short explanation is enough to start. Git and programming knowledge are optional.

## How to contribute

1. Pick a question or describe a new one. Explain who it affects, what you already know and what would count as a useful result.
2. Share a small draft with the founder through an agreed private channel during local development. Use plain language, date primary sources and flag assumptions. For sensitive material, follow the [security policy](SECURITY.md).
3. Revise with feedback. For a repository change, describe what changed, link the relevant backlog item or decision, and note the checks you ran.

If public participation is approved, use discussions for early ideas, issues for scoped work and pull requests for changes. Maintainers should help turn comments and meeting contributions into reviewable changes so that contributors can participate without using Git. See [governance](docs/governance.md) and the [code of conduct](CODE_OF_CONDUCT.md).

## Before requesting review

- Follow changed relative links and confirm heading references. Read the surrounding pages for consistency.
- Run `git diff --check` for unstaged edits and `git diff --cached --check` for staged edits. These checks cover tracked or staged content. Review new drafts directly.
- Parse changed issue-form YAML and check field IDs and required fields. Run relevant project tests once code exists.
- Keep secrets, real customer data and sensitive reports out of the repository.

## Licensing

Code, original documentation and brand assets each need explicit terms before public release. The founder must approve the licensing and contribution terms before opening public source or accepting public contributions. See the [license comparison](docs/technology.md#licensing).
