# RETIREMENT.md

**The custom GPT retirement record · 20 October 2026 (KST)**

**This file, beside [ECOSYSTEM.md](ECOSYSTEM.md) and [DOCTRINE.md](DOCTRINE.md), carries the long form of the retirement once, so that each repository it concerns carries one dated line and a link here instead of a notice of its own.**

## The fact

Seven repositories in this account were published as companions to custom GPTs built by the author on the OpenAI platform. **Each of the seven GPTs was retired on 1 October 2026 (KST) and converted to a private plug-in on the OpenAI platform.** In this record "retired" means that act of the author's on 1 October 2026; OpenAI's own platform retirement of custom GPTs, the date they stopped running, took effect at its standard time of 11 December 2026, 10 AM Pacific (18:00 UTC), with 28 February 2027 for FedRAMP workspaces and affected Enterprise workspaces with a qualifying, approved deferral (see Sources). The plug-ins are private and not publicly listed; no repository mirrors them or makes any claim about what they run. The instructions published in each repository are the text of record, and they suffice for anyone who wants to build their own: paste them as the system prompt, custom instructions or project instructions of any current assistant.

## The seven repositories

| Repository | Former custom GPT | Instructions last verified against the GPT, before the conversion | GPT model as recorded | Now |
| --- | --- | --- | --- | --- |
| [AI-GRC-Copilot](https://github.com/rolldabones/AI-GRC-Copilot) | AI GRC Spellbook Copilot | 15 July 2026 | Unknown (not recorded) | `instructions.md` |
| [Contract-Mechanism-Review-Assistant](https://github.com/rolldabones/Contract-Mechanism-Review-Assistant) | Contract Mechanism Review Assistant | 15 July 2026 | Unknown (not recorded) | `instructions.md` |
| [RedCap-00](https://github.com/rolldabones/RedCap-00) | RedCap-00 | No verification date recorded; last mirrored 15 July 2026 (v1.1.0) | Unknown (not recorded) | `instructions.md`, `reference.md` |
| [RedCap-01](https://github.com/rolldabones/RedCap-01) | RedCap-01 | 14 July 2026 | Unknown (not recorded) | `instructions.md` |
| [AI-Impact-Assessment-Tool](https://github.com/rolldabones/AI-Impact-Assessment-Tool) | AI Impact Assessment Assistant | 13 July 2026 (block v1.2.1, 7,599 characters) | GPT-5.2 Thinking, as stated in the repository | `INSTRUCTIONS.md`, archived edition v1.6.2; its last test is the repository's row in [ECOSYSTEM.md, Instrument status](ECOSYSTEM.md#instrument-status) |
| [origami-method](https://github.com/rolldabones/origami-method) | Origami Workflow Guide | 17 September 2026 (candidate v3.1, 7,890 characters) | Thinking 5.6, as displayed in GPT Builder on 17 September 2026 | `instructions.md` |
| [GRCnext-Copilot](https://github.com/rolldabones/GRCnext-Copilot) | GRCnext™ Copilot | 15 July 2026 (v1 single-prompt configuration) | Unknown (not recorded) | `prompt/GRCnext-Copilot-v2.md` |

A "last verified" date is the last day the published text was checked against the GPT. Nothing after it can be checked by anyone, the author included, so no repository claims more than that date.

## What changed in the repositories

1. **Mirror claims became history.** "Verbatim as deployed" and every sentence of the same kind now read "as last verified on <date>, before the conversion".
2. **The links were struck.** The public `chatgpt.com/g/` addresses no longer appear as live links; the shipped changelogs keep them as history.
3. **The instructions became instruments.** From 1 October 2026 each instruction block is an ordinary instrument of its repository, edited and versioned under that repository's own rule. GPT-only dependencies (conversation starters, capability toggles, attached knowledge files, the builder's character ceiling) were removed or recast so that each block runs on its own; the configuration as last deployed is archived in each repository's CHANGELOG.
4. **Change control has a named successor.** Each GPT configuration is Locked as of 1 October 2026. Every change-control sentence that pointed at the GPT now points at its successor: the published instructions run as a system prompt on any current frontier model, with one logged run recorded in the repository's `tests.md` before a changed block is accepted (from 26 October 2026, a run that meets [ACCEPTANCE.md](ACCEPTANCE.md); each instrument's status is in [ECOSYSTEM.md](ECOSYSTEM.md#instrument-status)) (in GRCnext-Copilot, which has no `tests.md`, the run records live in `tests/prompt-evaluation-cases.md`, under `tests/evaluation-set/` and in `tests/advisory-suite-cases.md`).

## Sources

- OpenAI, *Custom GPT retirement and migration FAQ*, <https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq>, official guidance, read 28 September, 5 October, 18 October and 4 December 2026 (KST). As read on 18 October 2026 it states that custom GPTs "are scheduled to retire on Dec 11, 2026" (Feb 11, 2027 for Enterprise workspaces with an approved deferral), that a migrated GPT "becomes read-only after migration and its creator cannot delete it", that "the GPT's selected model does not carry over", that custom actions do not transfer, that instructions "become a skill within the new plugin" and that knowledge files "are copied into the plugin's reference files". The page shows no calendar date of its last update. As re-read on 4 December 2026 (KST), the standard retirement date is unchanged, 11 December 2026, and FedRAMP workspaces and affected Enterprise workspaces with a qualifying, approved deferral retire on 28 February 2027, a later date the page says does not apply to every workspace; the page again showed no calendar date of its last update. As re-read on 12 December 2026 (KST), the page, marked as updated that day, states that custom GPTs are retiring across all ChatGPT plans, that "the standard retirement time is December 11, 2026 at 10 AM Pacific (18:00 UTC)", that FedRAMP workspaces and affected Enterprise workspaces with a qualifying, approved deferral retire on 28 February 2027, and that once the retirement date for an account or workspace takes effect its custom GPTs are no longer available.
- The account's own maintenance record of the retirement, opened 28 September 2026 and closed 18 October 2026. It is not published; this file is the public record of the retirement.

---

**Final Liability rests with the Human.**
