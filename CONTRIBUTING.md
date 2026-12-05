# Contributing

Peacebank’s documentation and research are public on GitHub. The process for accepting public contributions is still being set up. The [backlog](docs/backlog.md) lists questions you can help investigate. A short observation or a source with a few words of context is enough to start. Git and programming knowledge are optional.

Take on what you have time and energy for. If you need help, more time or a break, tell the people working with you so they can adjust. In reviews, explain your concerns and make room for a different view.

## How to contribute

1. Pick a question or describe a new one. Explain who it affects, what you already know and what would count as a useful result.
2. While contribution terms are being worked out, share a small draft with the founder through an agreed private channel. Use plain language, date primary sources and flag assumptions. For sensitive material, follow the [security policy](SECURITY.md).
3. Revise with feedback. For a repository change, describe what changed, link the relevant backlog item or decision, and note the checks you ran.

Once public contributions open, use GitHub discussions for early ideas, issues for specific tasks and pull requests for changes. Maintainers should help turn comments and meeting contributions into reviewable changes so that contributors can participate without using Git. See [governance](docs/governance.md) and the [code of conduct](CODE_OF_CONDUCT.md).

## Before requesting review

- Follow changed relative links and confirm heading references. Read the surrounding pages for consistency.
- Run `git diff --check` for unstaged edits and `git diff --cached --check` for staged edits. These checks cover tracked or staged content. Review new drafts directly.
- Parse changed issue-form YAML and check field IDs and required fields. Run relevant project tests once code exists.
- Keep secrets, real customer data and sensitive reports out of the repository.

## Licensing

Licensing for code, original documentation and brand assets is still open. The founder will approve those terms before the project makes an open-source release or accepts public contributions. See the [license comparison](docs/technology.md#licensing).
