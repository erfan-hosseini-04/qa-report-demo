# Product QA Report Demo

![QA report demo cover](cover-square.png)

> **Demo project — not client work.** The product, test session, findings, and evidence notes in this folder are fictional examples created to demonstrate a structured QA deliverable.

## What this demo shows

- A concise QA summary with scope, environment, coverage, and risk notes
- A reusable test checklist for web products and Telegram/API workflows
- Bug reports with severity, priority, reproduction steps, expected/actual results, and evidence notes
- Clear separation between confirmed defects, observations, and questions
- Retest status fields for follow-up after fixes

## Files

- [`sample-qa-report.md`](sample-qa-report.md) — complete fictional sample report and templates
- `cover-square.png` — square portfolio cover

## Typical QA scope

- Core user journeys and happy paths
- Form validation, empty states, and error handling
- Responsive layout and basic accessibility checks
- Authentication/session behavior where test access is provided
- API/webhook behavior using safe test data
- Regression checklist after fixes

## Safety boundaries

QA work should use test accounts and test data. It should not request production passwords, private keys, wallet seed phrases, full API keys, or real customer data. Security auditing, penetration testing, smart-contract auditing, and load testing require a separate specialist scope.

## License

MIT — see [LICENSE](LICENSE).
