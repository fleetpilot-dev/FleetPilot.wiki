# Contributing

FleetPilot needs **testers, translators, reviewers and developers**. No homelab needed: the [live demo](https://christianhandy.github.io/FleetPilot/demo/) and the demo lab emulate the machines.

## Ways to help

- **Test it** on your hardware and [report what breaks](https://github.com/ChristianHandy/FleetPilot/issues/new?template=bug_report.yml), or tell us how it went in [Discussions](https://github.com/ChristianHandy/FleetPilot/discussions).
- **Pick a task:** [good first issues](https://github.com/ChristianHandy/FleetPilot/labels/good%20first%20issue) · [help wanted](https://github.com/ChristianHandy/FleetPilot/labels/help%20wanted) · [translation](https://github.com/ChristianHandy/FleetPilot/labels/translation). Comment "I'd like to work on this" and wait to be assigned; assigned issues without activity for two weeks become free again.
- **Rewrite AI-written code by hand** ([#201](https://github.com/ChristianHandy/FleetPilot/issues/201)), **review pull requests**, or become a second maintainer ([#230](https://github.com/ChristianHandy/FleetPilot/issues/230)).

## Your first pull request

1. Fork the repository and create a branch from `main`.
2. Set up and run the checks:
   ```bash
   pip install --require-hashes -r requirements-lock.txt -r requirements-dev-lock.txt
   ```
   ```bash
   python -m coverage run -m pytest -q && python -m coverage report && ruff check .
   ```
3. Add tests (in `tests/`) and a line in `CHANGELOG.md` under *Unreleased* if users notice the change.
4. Sign off every commit: `git commit -s` ([DCO](https://github.com/ChristianHandy/FleetPilot/blob/main/CONTRIBUTING.md#sign-off-dco)).
5. Open the pull request and fill in the template, including the **AI assistance** section.

## What checks your pull request

| Check | Passes when |
|---|---|
| **pytest** (3.11, 3.12, 3.13) | Tests pass, coverage doesn't drop, at least 70 % of changed lines are tested, no vulnerable dependency |
| **Safe to merge** | Install-and-use test, Android build, virus and backdoor scan, ShellCheck, changelog entry, no new untranslated German text |
| **AI assistance** | The code is written by people: no declared AI help, no strong AI style signals, no AI leftovers |
| **Analyze (python)** | CodeQL finds nothing new |

A **summary comment** on the pull request says what fails and how to fix it. Using AI to learn or to understand the code is fine; the code you submit should be your own. Say honestly in the AI assistance section what you used: a maintainer can allow a pull request after review.

Everything in detail: [CONTRIBUTING.md](https://github.com/ChristianHandy/FleetPilot/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/ChristianHandy/FleetPilot/blob/main/CODE_OF_CONDUCT.md)
