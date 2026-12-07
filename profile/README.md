# Puaro Security

**AI secret scanning for GitHub and GitLab pull requests, pushes, full repository scans, and commit history with zero scanning infrastructure.**

[Website](https://puaro.io) · [Features](https://puaro.io/features) · [Integrations](https://puaro.io/integrations) · [Why Puaro](https://puaro.io/why-puaro) · [Methodology](https://puaro.io/methodology) · [Security](https://puaro.io/security) · [Pricing](https://puaro.io/pricing) · [Getting Started](https://puaro.io/docs/getting-started)

## What Puaro Does

Puaro is a cloud hosted DevSecOps platform built by Puaro Security Inc. (Tel Aviv, Israel) that monitors GitHub and GitLab repositories for leaked credentials (API keys, database connection strings, OAuth tokens, and private keys) without customer managed runners or local CLI agents.

Instead of handing developers an unranked list of regular expression matches, Puaro runs a four stage pipeline before surfacing an alert:

1. **Drop obvious noise:** Skips dependency and build output directories (`node_modules`, `vendor`, `dist`), lock files, password hashes, and documented public lookalikes.
2. **Match real credential shapes:** Evaluates code, documentation, package manifests, and Git Notes (`refs/notes/*`) across more than 2,000 credential patterns.
3. **Analyze code structure and AI context:** Parses code across 15 AST language grammars (Abstract Syntax Trees, structured maps of how code is written) and applies semantic AI classification to separate live credentials from test fixtures, mocks, and documentation examples. Each finding carries a severity rating, a calibrated 0 to 100 confidence score, and a short reason in plain English.
4. **Verify live status and trace blast radius:** Runs scheduled read only validity checks across 7 supported providers (GitHub, GitLab, OpenAI, Slack, SendGrid, Stripe, and single line AWS STS `AKIA` pairs), groups duplicate occurrences across files, and generates automated fix pull requests or merge requests.

## Published Benchmark and Open Corpus

In April 2026, Puaro Engineering tested Gitleaks, TruffleHog, GitGuardian, and Puaro across 8 open source repositories (~2.2 million lines of code). On the OpenSSL repository corpus, Puaro raised 15 alerts (2 critical, 3 high) compared with 8,449 from Gitleaks (99.8% fewer alerts on that repository corpus, measuring alert noise rather than recall).

* **Companion dataset and reproduction notes:** [puaro-app/secret-scanner-benchmark](https://github.com/puaro-app/secret-scanner-benchmark)
* **Full benchmark write up:** [Secret Scanner Benchmark Report](https://puaro.io/blog/secret-scanner-benchmark-report-real-numbers)
* **Measurement rules and limits:** [Puaro Methodology](https://puaro.io/methodology)

## Integrations and Workflows

* **Version control:** GitHub App (Cloud and Enterprise Cloud), GitLab.com OAuth, and public HTTPS self managed GitLab instances.
* **Developer workflows:** Pull request check runs, merge request notes, Slack notifications, Jira Cloud ticket delivery, workspace API keys, and SARIF 2.1.0 (Static Analysis Results Interchange Format, a standard JSON format for code security findings).
* **Security and data handling:** Whole repository snapshots are discarded as soon as a scan finishes. Finding metadata and matched lines needed for display and validity checks are encrypted in transit (TLS) and at rest, raw secret values are redacted from Slack and Jira alerts, and uninstalling the GitHub App, disconnecting GitLab, or deleting an organization or account removes findings and scan history at once. Compliance status: SOC 2 (In Progress). Details: [puaro.io/security](https://puaro.io/security).

## Try Puaro on Your Own Repositories

You can connect GitHub or GitLab in about 5 minutes on the Free plan (up to 5 active committers and 10 repositories, with unlimited dashboard seats and no credit card required):

* **Start free:** [app.puaro.io/sign-up](https://app.puaro.io/sign-up)
* **Documentation:** [puaro.io/docs/getting-started](https://puaro.io/docs/getting-started)
* **Questions or security disclosures:** [puaro.io/contact](https://puaro.io/contact) or `info@puaro.io`
