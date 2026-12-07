# OpenShift Support Scope Analyzer

Support boundary identification, technology classification, and vendor escalation helper skill for SupportShell gemini-cli.

## What it does

- Analyzes Red Hat OpenShift cases to separate Red Hat-supported components from third-party/customer-owned technologies.
- Evaluates support boundaries (Red Hat vs. Customer vs. Third-Party Vendor).
- Verifies if OpenShift-side evidence has sufficiently ruled out Red Hat layers before proposing vendor engagement.
- Reviews prior AI analysis/remediations for unsupported assumptions or missing evidence.
- Generates structured, copy/paste-ready vendor escalation packages.
- Drafts precise, professional, and technical customer updates.

## Usage

```bash
# Interactive
gemini
/skills reload
use openshift-support-scope-analyzer
Analyze support scope on case 01234567
```

## Files

```
openshift-support-scope-analyzer/
├── SKILL.md
└── README.md
```
