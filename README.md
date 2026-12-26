# Product QA Report Demo

![QA report demo cover](cover-square.png)

## Packages

| Package | Scope | Starting price |
| --- | --- | --- |
| Quick check | One core journey, bug list with steps/evidence | 50 USDT |
| Standard | Core journeys, forms, responsive/accessibility basics, retest round | 120 USDT |
| API/bot QA | Telegram/API/webhook flows with safe test data | Quoted after scope |

Final price and delivery time are confirmed in writing. Milestone payment in USDT/USDC. Text-only, asynchronous communication.

> **Demo project — not client work.** It contains a self-test of my own demo landing page (real findings) and a sample report for a fictional product (format only).

## What this demo shows

- A concise QA summary with scope, environment, coverage, and risk notes
- A reusable test checklist for web products and Telegram/API workflows
- Bug reports with severity, priority, reproduction steps, expected/actual results, and evidence notes
- Clear separation between confirmed defects, observations, and questions
- Retest status fields for follow-up after fixes

## Files

- [`landing-page-test-report.md`](landing-page-test-report.md): real defects, screenshots and retest results. Start here.
- [`sample-qa-report.md`](sample-qa-report.md): fictional sample report and reusable templates
- `evidence/`: screenshots for the landing page report
- `cover-square.png` — square portfolio cover

## What you receive

A written report with steps, expected and actual results, severity, priority and screenshots, plus one retest round if agreed in the scope. Communication is text-only and asynchronous.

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
