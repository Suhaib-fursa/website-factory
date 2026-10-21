# Salla Knowledge Library

This library preserves verified knowledge that the website-production workflow can reuse across client projects.

It supports theme research, editor audits, reference-website design, Salla implementation, visual testing, troubleshooting, and continuous improvement.

## Library sections

- `official-documentation/` — official Salla documentation and source index.
- `themes/` — theme-specific capabilities, limitations, and research records.
- `verified-procedures/` — tested, repeatable instructions for using Salla and its editor.
- `experiments/` — controlled tests, screenshots, failures, and potential workarounds.
- `lessons-learned/` — confirmed improvements and reusable lessons from completed work.

## Evidence rules

- Prefer official Salla documentation for platform requirements.
- Record the theme name and version whenever available.
- Distinguish documented facts, direct observations, tested results, inferences, and unknowns.
- Record source URLs and the date checked for important findings.
- Do not claim that a procedure works unless its result has been verified in the relevant environment.
- Keep theme-specific findings separate from general Salla knowledge.
- Never store passwords, API keys, authentication tokens, or confidential customer information.

## Reuse and maintenance

Before starting a task, inspect the relevant knowledge files and reuse applicable verified procedures.

After a task, record useful findings, corrections, and newly verified procedures in the appropriate section.

When findings conflict, investigate differences in theme, version, store, or environment instead of silently overwriting existing knowledge.

The library is a shared source of truth, not proof that an AI has automatically learned or tested its contents. Each AI session must be given access to the relevant files and instructed to use them.
