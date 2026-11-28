# AI Governance Readiness Checker

Free interactive tool for healthcare organizations to assess their AI governance readiness across 6 domains — Data Governance, HIPAA Compliance, Vendor Governance, Access Controls, Audit & Logging, and Human Oversight.

Built by James D. McClain, MBA | Healthcare IT Leader | AI Contact Center Modernization | Responsible AI Governance

Live app: https://ai-governance-checker.streamlit.app
Portfolio: https://ai-cc-intelligence.streamlit.app
LinkedIn: https://www.linkedin.com/in/jdmcclain/

## Demonstration scope & data handling

This is an independent educational portfolio project. Use fictional scenarios and synthetic inputs only. Do not submit employer or client information, patient or student records, credentials, internal configurations, or nonpublic operational metrics. Do not include sensitive information in issues, pull requests, screenshots, or generated reports.

Examples and modeled results do not represent a real organization's assessment, deployment, or measured outcome. Framework references do not establish certification, endorsement, or verified compliance.

## External AI processing

When an Anthropic API key is configured and a user generates a recommendation, the app sends the selected organization type, questionnaire answers, domain scores, overall score, and verdict to Anthropic. Responses can disclose organizational security posture even without a company name; use fictional answers in this public demonstration.

The source code does not implement application-level persistence of answers, but this is not a guarantee about hosting logs, provider retention, telemetry, backups, or deployment configuration. Review those separately before any authorized private use. Without a configured API key, the external recommendation is unavailable.

A self-reported score does not independently verify controls or authorize deployment.
