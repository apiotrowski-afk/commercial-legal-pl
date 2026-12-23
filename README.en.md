[🇵🇱 PL ←](./README.md) | 🇬🇧 EN

# Polish Commercial Legal

**An example of how Claude can work with Polish contracts.**
It can serve as a starting point for what practical AI tools for lawyers should look like.

Built on the practice of our law firm (**Kancelaria Radców Prawnych Żurawska Piotrowski i Wspólnicy**, Zurawska Piotrowski Law Firm, [ktzr.pl](https://ktzr.pl)), primarily on B2B, IP and IT contracts.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Jurisdiction](https://img.shields.io/badge/Law-Poland-red)](https://github.com/apiotrowski-afk/commercial-legal-pl)
[![Status](https://img.shields.io/badge/Status-v0.8_(early)-yellow)](https://github.com/apiotrowski-afk/commercial-legal-pl)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-orange)](https://claude.ai)

> ⚠️ **Disclaimer:** This skill does not replace legal advice; it is an operational tool for a lawyer's work, and every specific matter requires individual review by a qualified person.

## What this is

A Claude skill for **drafting and reviewing contracts under Polish civil law**, focused on B2B contracts, IP and IT. The skill loads on demand; Claude reaches for it when the conversation involves Polish contracts, drafting clauses, or reviewing a contract a client has just signed (or is about to).

The materials are written in Polish and focus on Polish legal terminology, legislation and case law. This English README exists so you can decide whether it is worth a closer look.

## Why we are publishing this

There is plenty of talk about AI in Polish Legaltech, especially at conferences and in social media posts. There are far fewer working implementations that actually help in the daily practice of a law firm.

We believe the best tools come not from conference presentations or consulting PoCs, but from daily use. We build something for ourselves, use it, refine it as we go, and then share it with others.

So we decided to start with something concrete: drafting B2B, IP and IT contracts, which we wrapped in a Claude skill and put out in the open — not as a *"production tool of our firm"*, but as an example of one possible approach, open to feedback, forks and discussion.

It may give someone:
- an idea on how to build a skill of their own for another area of law or another firm
- a starting point for the conversation *"what should claude-for-legal look like in Polish"*, because for now the Anthropic ecosystem is mostly US/UK common law

If you want to engage (issues, PRs, comments, forks, your own version for another field), all contributions are welcome.

## What to know before you start

A few honest caveats to avoid disappointment:

- **This is a selected, generalized subset intended for publication.** It does not include case files or client profiles; materials covered by the professional secrecy of a Polish radca prawny (art. 3 of the Act on Legal Counsels) are not published. **What you see here are examples, not "the one right way."**

- **The skill is only as good as your own work with it.** *Garbage in, garbage out* applies here especially. The best results come from iterating against your own practice: you add your own clauses to `references/baza-klauzul/`, your own rules to `references/zlote-reguly.md`, your own workflows. Our set is a starting point.

- **This is not a universal template.** One firm, one set of design choices. If your practice is different, fork it and adapt.

- **The scope is limited** to B2B, IP and IT contracts. No criminal law, no administrative law, no tax, no family, no court procedure.

- **The skill is not yet in `claude-plugins-community`.** For now you install straight from our repo.

## What is inside

The skill has six main layers:

| Layer | What's in it | File |
|---|---|---|
| **Core rules** | 12 operational rules shared by all workflows: citing statutes from the source, a gate before any final document, lawyer/layperson mode, contract text treated as material rather than instructions, a mandatory-law gate, validation of quotes from the document, compute before you judge | `references/rdzen-ktzr.md` |
| **Golden Rules** | 12 rules for drafting Polish contracts: control of definitions, structure, language | `references/zlote-reguly.md` |
| **Editorial style** | Concrete style patterns from practice (when to use *"W przypadku"* instead of *"Jeżeli"*, consistent names for the parties in each type of relationship, typography) | `references/style-redakcyjny.md` |
| **Clause taxonomy** | 7 categories of contract language — Polish adaptation of Adams' MSCD framework | `references/kategorie-klauzul.md` |
| **Clause base** | 24 topic files with sample clauses by category (parties, subject matter, IP, liability, termination, GDPR, settlement, AI policy, employee monitoring, framework agreement, code created with AI tools, etc.), plus a glossary of reusable definitions (`references/slownik-pojec.md`); generic IT patterns + our reference clauses | `references/baza-klauzul/` |
| **Knowledge base** | 17 topic files covering legal analysis, practical guidance and selected case law: maintenance, copyright and the test for copyright protection, GDPR and legal bases, liability cap, image rights, interpretation of declarations of intent, terms of service (Polish e-services act / DSA), open source copyleft, AI policy, selected AI Act requirements for providers | `references/baza-wiedzy/` |

Add to this `references/essentialia-mapowanie.md` (essential terms for the contract types covered), `references/checklist-15.md` (a 15-point completeness check) and `references/legal-design.md` (visual layer for outgoing documents), plus `normy-bezwzglednie.md` (catalogue of typical breaches of mandatory law and assessment of the combined effect of clauses), `matematyka-kontraktowa.md` (computing penalties, caps and deadlines), `checklist-dpa-art28.md` (requirements for a data processing agreement under art. 28 GDPR) and `format-checklist.md`.

The skill ships with **10 operational workflows** in `workflows/`: quick triage (GREEN/YELLOW/RED), full contract analysis, risk audit, contract generation, terms-of-service generation, clause editing, consistency check, devil's advocate review, client onboarding, and firm configuration (creates a local `practice-profile.md`, meant for local use only; a `.gitignore` entry is there to prevent it from being committed by accident). Each workflow points to the reference files it relies on.

## Tests and examples

- **[`examples/testowe-akta/`](./examples/testowe-akta/)** — 3 fictitious contracts (NDA, IT body leasing, SaaS with DPA) with a list of risks to detect, so you can try the skill without client data.
- **[`examples/benchmark/`](./examples/benchmark/)** — a benchmark on fictitious contracts with deliberately seeded defects: method ([`METODA-v2.md`](./examples/benchmark/METODA-v2.md); `METODA-v3-propozycja.md` is only a proposal), manifests of expected findings, criteria, judge scripts and measurement results. Used for evaluation and regression checks. The test contracts themselves are not published in the repository.
- **[`prompt-standalone.md`](./prompt-standalone.md)** — a trimmed-down version to paste into a chat, no installation (no clause base, no MCP). Results depend on the model.

## Related open-source tools from the same firm

- **[legal-cite-pl](https://github.com/apiotrowski-afk/legal-cite-pl)** — an MCP server that fetches the text of a cited Polish/EU provision from official sources (Sejm ELI / EUR-Lex) and reports amendments after the date of the consolidated text. It does not guarantee that the wording is the one applicable to a given matter — the version and date must be checked. With it connected, the skill's instructions require checking cited provisions against the source rather than relying on the model's memory.
- **[okf-legal](https://github.com/apiotrowski-afk/okf-legal)** — a legal-domain profile over Google's Open Knowledge Format: a sub-document unit ("directed reason"), typed relations carrying direction, and rules for how models should use the source material. This skill's clause structure (frontmatter, `risk_level`, `mandatory_for`) is one of the two independent systems the profile was distilled from.
- **[krs-verify](https://github.com/apiotrowski-afk/krs-verify)** — verification of entities registered in the Polish National Court Register (KRS). Before a final document the skill provides for checking party details (`verify_entity()` or manually); parties outside KRS, e.g. sole traders in CEIDG, need another source.
- **[anon-legal-pl](https://github.com/apiotrowski-afk/anon-legal-pl)** — local pseudonymization of case files (PESEL/NIP, case numbers) on Presidio.
- **[kancelaria-dms](https://github.com/apiotrowski-afk/kancelaria-dms)** — a DMS/CRM for a law firm (Google Workspace).

## How to use this

```bash
# Fastest — installs from the repo via the `skills` tool (see its docs for supported environments):
npx skills add apiotrowski-afk/commercial-legal-pl

# Or clone manually into your Claude Code skills directory:
git clone https://github.com/apiotrowski-afk/commercial-legal-pl.git \
  ~/.claude/skills/commercial-legal-pl
```

Once installed and enabled, Claude can pick the skill up when a task involves Polish contracts. In Claude.ai, add it in the settings (Skills section); the current path and package format are in Anthropic's documentation.

No installation: paste [`prompt-standalone.md`](./prompt-standalone.md) into a conversation with a model that accepts long instructions; results depend on the model.

### First use

- *"A client received a contract from a counterparty. Help me analyse it and identify the risks."* — intended workflow: `workflows/pelna-analiza.md`, or `workflows/triage-szybki.md` for a more standard contract.
- *"I need an NDA for a startup (parties, term, contractual penalty PLN 50,000)."* — intended workflow: `workflows/generator-umow.md` plus the relevant files from `baza-klauzul/`.
- *"Here is my liability clause. What can be improved?"* — intended workflow: `workflows/popraw-fragment.md` plus `style-redakcyjny.md` and the relevant knowledge-base files.

Detailed installation instructions in the [Polish README](./README.md).

## What's next

New modules are published as they become ready; the (non-binding) goal is roughly one a week. Next in line (order may change):

- IP in apps built with AI, next part: licensing models and trade secrets (the creative-contribution test, assurances and third-party claims are already in module 24)
- consistency across a client's document set: whether the privacy policy, DPA, AI register and contracts contradict each other
- edits as tracked changes in a Word file
- circumvention test — an extension of the current counterparty review: a counterparty who has already signed and looks for a loophole in performance, plus an attack on terms applied to many customers
- extending the existing framework and maintenance templates into a complete IT/AI package (framework agreement, service terms, order form, SLA)

Longer term: submission to `claude-plugins-community`, more clause areas (financial sector, e-commerce), a template adaptable to other civil-law jurisdictions.

## License

Apache 2.0. Use it, fork it, adapt it. We only ask that you preserve the attribution to KTZR Law Firm in the NOTICE file, for those who care about provenance and want to know where the patterns came from.

## Contact

- Website: [ktzr.pl](https://ktzr.pl)
- Email: a.piotrowski@ktzr.pl
- GitHub: [@apiotrowski-afk](https://github.com/apiotrowski-afk)

---

*The skill is in active development. Things will change. Issues and PRs welcome.*
