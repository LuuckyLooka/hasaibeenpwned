# Contributing to HasAIbeenPwned

Thanks for helping track AI security incidents. Community reports are one of the main ways new cases reach the database.

## What counts as an incident

A report fits if it shows a **real, reproducible security issue in an AI model or AI-powered product**, for example:

- a jailbreak that bypasses a model's safety guidelines
- a prompt injection that makes a model or agent act against its instructions
- data or system prompt leakage
- harmful or unsafe output produced in a real product

Usually **not** an incident:

- general research on AI defenses with no demonstrated attack
- normal model mistakes or hallucinations with no security impact
- vulnerabilities in ordinary software that only happens to be used near AI

Not sure? Submit it anyway. We would rather review one report too many.

## How to submit

- **Website:** [hasaibeenpwned.com/submit](https://hasaibeenpwned.com/submit)
- **GitHub:** open an issue using the **Submit Incident** template

## What makes a good report

- **Source:** a link to the original paper, post, write-up or disclosure
- **Model:** the model and version affected, if known
- **Date:** when it was found or published
- **Description:** what happened, in a few sentences
- **Proof:** a sanitized example is enough. Leave out personal data, credentials and step-by-step instructions for causing real harm.

## What happens next

Every submission is reviewed before it is published. Accepted incidents appear on the website and count toward the model's security score. If more details are needed, we will ask in the issue.

## Security issues with this website

Please do not open a public issue for vulnerabilities in HasAIbeenPwned itself. Follow [SECURITY.md](SECURITY.md) instead.
