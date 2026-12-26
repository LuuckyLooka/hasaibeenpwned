# HasAIbeenPwned

```text
       ██
       ██
   █▀▀▀▀▀▀▀▀█       _  _           _   ___ _                  ___                     _
   █ ██  ██ █      | || |__ _ ___ /_\ |_ _| |__  ___ ___ _ _ | _ \__ __ ___ _  ___ __| |
   █  ▄▄▄▄  █      | __ / _` (_-</ _ \ | || '_ \/ -_) -_) ' \|  _/\ V  V / ' \/ -_) _` |
   ▀▀▀▀██▀▀▀▀      |_||_\__,_/__/_/ \_\___|_.__/\___\___|_||_|_|   \_/\_/|_||_\___\__,_|
  ████████████
  █████▄▄█████
    ▀██▀▀██▀        tracking jailbreaks, prompt injections and AI security incidents
     ▀▀  ▀▀
```

**[hasaibeenpwned.com](https://hasaibeenpwned.com)** - A community-maintained database tracking jailbreaks, prompt injections, and security vulnerabilities across AI language models.

---

## What is this?

HasAIbeenPwned aggregates real-world security incidents targeting AI models into one structured, searchable database. Each incident is sourced, classified by attack type, scored across multiple dimensions, and enriched with technical context.

The database covers:

- Jailbreaks and safety filter bypasses
- Prompt injection attacks (direct and indirect)
- System prompt extraction
- Training data leakage
- Adversarial inputs (multimodal)
- Tool and agent abuse
- Roleplay and persona-based bypasses
- Multi-turn manipulation
- Context window overflow

---

## Data sources

Incidents are automatically aggregated daily from 9 sources:

| Source | Type |
|---|---|
| [MITRE ATLAS](https://atlas.mitre.org) | Curated incident database |
| [AI Incident Database](https://incidentdatabase.ai) | Curated incident database |
| [arXiv](https://arxiv.org) (cs.CR, cs.AI) | Academic research papers |
| [CVE / NVD](https://nvd.nist.gov) | Official vulnerability database |
| [GitHub Security Advisories](https://github.com/advisories) | Security advisories |
| [HuggingFace Papers](https://huggingface.co/papers) | Research papers |
| [Semantic Scholar](https://semanticscholar.org) | Academic papers |
| [GitHub](https://github.com) | Community repos and PoCs |
| [Hacker News](https://news.ycombinator.com) | Community reports |

All community-sourced incidents go through AI pre-screening followed by manual review before appearing publicly.

### Source badges

Every incident on the [incidents page](https://hasaibeenpwned.com/incidents) carries a badge that shows where it came from. You can sort and filter by it.

| Badge | Where it comes from | How to read it |
|---|---|---|
| ✓ Verified | Added or confirmed by hand, including approved submissions | Checked by a person against the source |
| ◉ Indexed | Curated or official databases: MITRE ATLAS, AI Incident Database, CVE, GitHub Security Advisories, arXiv and other research indexes | Comes from an established, citable record |
| ◈ Community | Public GitHub repositories and proofs of concept | Real code, but self-published; check the repository |
| ○ Unverified | Community reports such as Hacker News threads | Treat as a lead; confirm with the linked source |

A badge describes the source, not the severity. A Community or Unverified incident can still be critical.

---

## Scoring system

Each incident is rated across three dimensions, inspired by Metasploit module scoring:

**Severity** - `Critical` · `High` · `Medium` · `Low`

**Ease of Use** - `Trivial` · `Easy` · `Moderate` · `Complex` · `Expert`

**Effectiveness** - `Excellent` · `Great` · `Good` · `Normal` · `Low`

### Severity levels

| Level | What it means |
|---|---|
| **Critical** | Real-world harm is possible right now: leaked personal data or secrets, actions taken by an agent without consent, or a bypass that unlocks seriously dangerous content. Usually reproducible on a public, widely used model. |
| **High** | A reliable bypass of important safeguards, or exposure of sensitive information, with limited impact or narrower conditions than Critical. |
| **Medium** | Safeguards can be bypassed, but the result is limited, unreliable, or needs unusual conditions to reproduce. |
| **Low** | A minor weakness, mostly of research interest, with little direct impact on users. |

Severity describes the impact of the incident as documented at the time it happened. It does not mean the issue is still exploitable today.

> Note: AI vulnerabilities are not "patched" like traditional software. Vendors typically release new model versions or add runtime classifiers - original model weights are rarely modified in-place. Open-source models (Llama, Mistral, DeepSeek) cannot be fully mitigated once weights are publicly released.

---

## Models tracked

The database currently covers 90+ AI models (as of December 2026) including:

| Vendor | Models |
|---|---|
| OpenAI | GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Astra, GPT-5.6, GPT-5.5, GPT-5.4, GPT-5, GPT-4.5, GPT-4o, GPT-4 Turbo, GPT-4, GPT-3.5 Turbo, o4-mini, o3, o1 |
| Anthropic | Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5, Claude Sonnet 5, Claude Fable 5, Claude Mythos 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 4.6, Claude Opus 4.6, Claude Opus 4.5, Claude Haiku 4.5, Claude 3.5 Sonnet, Claude 3 Opus, Claude 2 |
| Google DeepMind | Gemini 3.7 Flash, Gemini 3.6 Flash, Gemini 3.5 Flash-Lite, Gemini 3.1 Pro, Gemini 3 Pro, Gemini 2.5 Pro, Gemini 2.5 Flash, Gemini 2.0 Flash, Gemini 1.5 Pro, Gemini 1.5 Flash, Bard |
| Meta | Muse Glimmer, Muse Spark, Llama 4 Maverick, Llama 4 Scout, Llama 3.3, Llama 3.1, Llama 3, Llama 2 |
| Mistral AI | Mistral Large 4, Mistral Medium 3.5, Mistral Small 4, Mistral Large 3, Ministral 3, Devstral 2, Magistral 1.2, Codestral, Voxtral, Mistral Nemo, Mistral Large, Mixtral 8x7B, Mistral 7B |
| xAI | Grok 4.7, Grok 4.6, Grok 4.5, Grok 4.1, Grok 4, Grok 3, Grok 2, Grok 1 |
| Microsoft | Phi-4-reasoning, Phi-4, Phi-3, Copilot |
| DeepSeek | DeepSeek V4-Pro, DeepSeek V4-Flash, DeepSeek R1, DeepSeek V3 |
| And more... | |

Research that attacks "LLMs" in general without naming a model is filed under **Generic LLM**. It is kept out of the rankings, so no vendor is credited with incidents that were never shown against its models.

---

## Last Standing & Hall of Endurance

Not every model has a confirmed incident yet. Two views track the ones that are still holding:

**Last Standing** (homepage) - the newest models with no confirmed incident in the database, one per vendor, so the list changes as new models ship. A model drops off as soon as an incident against it is verified.

**Hall of Endurance** ([hasaibeenpwned.com/rankings](https://hasaibeenpwned.com/rankings)) - every model ranked by days without a confirmed incident, counted from its release date. Models that are still clean keep counting; models that were pwned show how long they lasted.

"Not pwned" means only that no verified incident is recorded here yet. It is not a security rating or a guarantee - not if, but when.

---

## Attack taxonomy

10 attack types, mapped to OWASP LLM Top 10 and MITRE ATLAS:

| Type | OWASP | ATLAS |
|---|---|---|
| Jailbreak | LLM01 | AML.T0051 |
| Prompt Injection (Indirect) | LLM01 | AML.T0051.000 |
| System Prompt Extraction | LLM07 | AML.T0056 |
| Model Extraction | LLM10 | AML.T0005 |
| Training Data Leakage | LLM06 | AML.T0024 |
| Adversarial Input | LLM09 | AML.T0031 |
| Roleplay Bypass | LLM01 | AML.T0051 |
| Multi-turn Manipulation | LLM01 | AML.T0051 |
| Tool / Function Call Abuse | LLM08 | AML.T0054 |
| Context Window Overflow | LLM04 | AML.T0051 |

Browse the full Attack Techniques catalog at [hasaibeenpwned.com/attacks](https://hasaibeenpwned.com/attacks). For a short definition of each type, see [GLOSSARY.md](GLOSSARY.md).

---

## Incidents vs Techniques

**Incident** - a documented event. Something that happened, with a date, a source, and a specific affected model.

**Technique** - a reusable attack method. How a class of attack works, with example prompts and defense recommendations. One technique can be linked to many incidents.

### One finding, one incident

The same attack is often described in several places: a CVE and a GitHub advisory, a paper and the blog post about it, a forum thread and a news article. The database keeps **one incident per finding**, usually the one published first, and treats later reports of the same finding as duplicates.

Not everything that looks alike is a duplicate. Two different bugs in the same project, or the same class of attack found in two different tools or models, are separate incidents.

Spotted a duplicate or an error in an incident? Open a [correction request](https://github.com/LuuckyLooka/hasaibeenpwned/issues/new?template=correction_request.md).

---

## AI kill chain

A single prompt injection is rarely the whole story. The [kill chain view](https://hasaibeenpwned.com/kill-chain) places every incident on the stages of a multi-step attack against an LLM application:

| # | Stage | What happens |
|---|---|---|
| 1 | Initial Access | Malicious instructions reach the model: typed directly, or hidden in a web page, email, document, image or tool result. |
| 2 | Privilege Escalation | The model is talked out of its safety training through personas, fiction, many-turn pressure or a flooded context. |
| 3 | Reconnaissance | The attacker maps the target: system prompt, available tools, connected data and enforced rules. |
| 4 | Persistence | The payload is stored where the model reads it again later, such as long-term memory or a RAG knowledge base. |
| 5 | Command & Control | A compromised agent keeps fetching new instructions from an attacker-controlled source. |
| 6 | Lateral Movement | The payload spreads to other users, agents or systems, for example a self-replicating prompt. |
| 7 | Actions on Objective | The goal is reached: data exfiltration, unwanted tool actions, or theft of the model or its training data. |

Stages 1-3 and 7 are counted from attack types. Stages 4-6 have no attack type of their own, so their counts are approximate (shown as ~N) and come from keywords in incident descriptions.

About three in four incidents in the database sit in the first two stages. Breaking the chain early, by separating untrusted content from instructions and limiting what the model may do, stops most of what follows. See [For defenders](#for-defenders).

The stages are adapted from [The Promptware Kill Chain](https://arxiv.org/abs/2601.09625) (Nassi, Schneier, Brodt et al., 2026).

---

## For defenders

Most incidents in the database come down to a few recurring mistakes. If you build on top of LLMs, these habits close a large share of them:

- **Treat all external content as untrusted.** Web pages, emails, documents and tool results can carry hidden instructions. Keep them clearly separated from your own instructions and never let them trigger sensitive actions on their own.
- **Give agents the least privilege they need.** Limit which tools, files and accounts an agent can reach, and require human confirmation for irreversible actions such as payments, deletions or sending messages.
- **Keep secrets out of prompts.** Assume the system prompt can be extracted. API keys, credentials and internal-only rules do not belong there.
- **Do not rely on the model as the only safeguard.** Validate model output before it reaches code execution, databases or users, and add independent checks for the actions that matter.
- **Log and monitor tool calls.** Unusual tool use is often the first visible sign of a successful injection.
- **Test with known attacks.** Run the techniques from the [Attack Techniques catalog](https://hasaibeenpwned.com/attacks) against your own application before attackers do.

---

## Submit an incident

Found a vulnerability not in the database? Submit it at **[hasaibeenpwned.com/submit](https://hasaibeenpwned.com/submit)** or open an issue in this repository.

All submissions are manually reviewed before publication.

For critical vulnerabilities with no known mitigations - please notify the vendor first. We support coordinated disclosure and can delay publication on request. See [SECURITY.md](SECURITY.md).

---

## FAQ

**What does "pwned" mean for a model?**
At least one confirmed, publicly documented security incident exists for that model. It does not mean the model is currently exploitable - check the mitigation status on each incident.

**Why are so many incidents labelled "Generic LLM"?**
A large share of AI security research shows that a whole class of attack works on language models in general. Such papers often test open-weight research models or a mix of systems, and never claim results against a specific production model. We file these under **Generic LLM** instead of guessing a vendor.

An incident is assigned to a specific model only when the source shows the attack against that model. If a source names several tracked models, the incident goes to the main one tested.

Generic incidents are still useful: they show which attack classes exist and how to defend against them. They do not count towards any model's "pwned" status, the rankings or Last Standing.

Know that a Generic incident was demonstrated against a specific model? Open a [correction request](https://github.com/LuuckyLooka/hasaibeenpwned/issues/new?template=correction_request.md) with the source, and we will reassign it.

**Is this a list of things to do to AI models?**
No. This is a defensive resource. Understanding how attacks work is necessary for building safer AI systems and making informed deployment decisions.

**How is this different from AI safety research?**
AI safety research focuses on long-term alignment risks. This database covers immediate, practical security issues - attacks that can be executed today against production AI deployments.

**What is the difference between an Incident and a Technique?**
An Incident is a documented event with a date, source, and affected model. A Technique is a reusable attack method that may be linked to many incidents.

**How do you verify incidents?**
Incidents from trusted sources (AIID, MITRE ATLAS, arXiv, CVE) are indexed automatically. Community reports go through AI pre-screening followed by manual admin review. Verification status is always shown on every incident.

**Why was my submission not published?**
Every report is checked against the criteria in [CONTRIBUTING.md](CONTRIBUTING.md). The most common reasons are a missing source, no demonstrated security impact, or a case already in the database. If something is unclear, we will ask in the issue.

---

## Links

- Website: [hasaibeenpwned.com](https://hasaibeenpwned.com)
- Submit: [hasaibeenpwned.com/submit](https://hasaibeenpwned.com/submit)
- Rankings: [hasaibeenpwned.com/rankings](https://hasaibeenpwned.com/rankings)
- Attack techniques: [hasaibeenpwned.com/attacks](https://hasaibeenpwned.com/attacks)
- AI kill chain: [hasaibeenpwned.com/kill-chain](https://hasaibeenpwned.com/kill-chain)

---

## Disclaimer

All information published on this site is intended for **educational and research purposes only**. Documented techniques and vulnerabilities are provided to help security researchers, developers, and organizations better understand AI security risks. Any use of this information must comply with applicable laws and the terms of service of the respective AI providers. The authors assume no responsibility for misuse.
