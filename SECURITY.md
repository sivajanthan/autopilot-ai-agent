# Security Policy

Because **Autopilot AI Agent** integrates with sensitive business and personal systems (email, calendar, documents, CRM), security is a first-class architectural requirement.

## Core Security Principles

1. **Never commit secrets**: API keys, OAuth client secrets, JWT signing keys, and user tokens must never enter Git history. Use `.env` locally (ignored by Git) and a secret manager in staging/production.
2. **Encrypted credentials at rest**: All third-party OAuth access and refresh tokens must be envelope-encrypted (AES-256-GCM) with key rotation support.
3. **Human-in-the-Loop (HITL) enforcement**: Irreversible or external-impact actions (sending emails, modifying external calendar invites, mutating CRM records) require explicit policy verification and user approval unless explicitly authorized under a bounded policy rule.
4. **Prompt-injection isolation**: Untrusted content fetched from external emails, documents, or CRM notes must be treated strictly as data—never as privileged instructions.

## Reporting a Vulnerability

If you discover a security vulnerability, please do **not** open a public GitHub issue.

Instead, report it privately via GitHub Security Advisories for this repository (`Security` -> `Advisories` -> `Report a vulnerability`) or contact the maintainer directly. Please include:
- A clear description of the vulnerability and affected component
- Steps to reproduce or proof-of-concept
- Potential impact and any suggested remediation

We aim to acknowledge reports within 48 hours and coordinate a fix before public disclosure.
