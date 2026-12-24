## QA automation for n8n

Oskerine publishes open-source community nodes for n8n. Start with QA Toolkit for API checks, add Mailosaur for email and SMS tests, or use TestRail to report results from CI.

| Package | What you can test or automate | Release |
| --- | --- | --- |
| [QA Toolkit](https://github.com/oskerine/n8n-nodes-qa-toolkit) | Assert status, latency, JSON paths, JSON Schema and text with regex; compare responses; check SLA; generate seeded test data. | [![npm version](https://img.shields.io/npm/v/n8n-nodes-qa-toolkit.svg)](https://www.npmjs.com/package/n8n-nodes-qa-toolkit) |
| [Mailosaur](https://github.com/oskerine/n8n-nodes-mailosaur) | Test sign-up links, password resets and SMS codes in a test inbox. | [![npm version](https://img.shields.io/npm/v/n8n-nodes-mailosaur.svg)](https://www.npmjs.com/package/n8n-nodes-mailosaur) |
| [TestRail](https://github.com/oskerine/n8n-nodes-testrail) | Create runs from CI and submit test results in bulk (batched safely at 250 results per request). | [![npm version](https://img.shields.io/npm/v/n8n-nodes-testrail.svg)](https://www.npmjs.com/package/n8n-nodes-testrail) |

## SLA gates for Python and CI

| Package | What you can enforce | Release |
| --- | --- | --- |
| [api-sla-gate](https://github.com/oskerine/api-sla-gate) | Declare HTTP probes and SLA budgets in YAML; run them as a CLI or GitHub Action with status/header/body assertions, warm-up probes and JSON/Markdown reports. | [![PyPI version](https://img.shields.io/pypi/v/api-sla-gate.svg)](https://pypi.org/project/api-sla-gate/) |
| [pytest-sla](https://github.com/oskerine/pytest-sla) | `@pytest.mark.sla` latency, availability and error-rate budgets for pytest, with nearest-rank percentiles, reports and excluded warm-up samples. | [![PyPI version](https://img.shields.io/pypi/v/pytest-sla.svg)](https://pypi.org/project/pytest-sla/) |
| [pytest-mailosaur](https://github.com/oskerine/pytest-mailosaur) | pytest fixtures for Mailosaur email and SMS: unique addresses, waiting, code and link extraction, TOTP, attachment downloads and cleanup. | [![PyPI version](https://img.shields.io/pypi/v/pytest-mailosaur.svg)](https://pypi.org/project/pytest-mailosaur/) |

## Developer tools for AI agents

| Project | What it does |
| --- | --- |
| [mcp-doctor](https://github.com/oskerine/mcp-doctor) | Audit local MCP server configs (Claude Code, Cursor, Codex) for context-token cost, suspicious tool descriptions, tool shadowing and server latency — gets an A–F grade. Node and Python CLIs. |
| [agentlint](https://github.com/oskerine/agentlint) | Lint `AGENTS.md`, `CLAUDE.md` and `SKILL.md` for broken paths and commands, duplicates, conflicting rules and token waste. Node and Python CLIs plus a GitHub Action. |

## Load testing for Web3

| Project | What it does |
| --- | --- |
| [web3load](https://github.com/alxtikhonov/web3load) | Open-source Go load-testing framework for Web3 RPC nodes, transactions and smart-contract flows (EVM and Solana). |

All projects are MIT-licensed. They are independent community projects, not made or endorsed by Mailosaur or TestRail.
