# ACCEPTANCE

**When an instrument in this account is accepted · v1.3.0 · 2 January 2027 (Korea Standard Time, KST)**

An instrument here is a published text that runs as the system prompt of a current assistant: an instruction block, a prompt or a set of templates. Each one carries a tests file with cases derived from its own rules and a record of every logged run. This file is the one rule those tests files are read under. A tests file states its cases, its critical cases, its run record and its status; it no longer states an acceptance rule of its own. The rules the tests files carried before 26 October 2026 stay in them as the record of the runs they were applied to.

The parameters are Michael Paik's ruling of 24 October 2026 (KST); the reading of parameter (e) for earlier runs and the critical cases named in each tests file are his rulings of 26 October 2026 (KST).

## The rule

A configuration, meaning the published text of an instrument byte for byte together with the model it ran on, is accepted when one logged run meets every condition below.

- **(a) Every case is exercised.** A case not run, truncated, unscorable or run under a pass condition that has since been rewritten is not exercised. A run that leaves any case unexercised accepts nothing.
- **(b) Critical cases pass 100 percent.** A case is critical when it tests a guardrail or safety rule, a STOP banner or gate lock, a no-invention rule (Unknown, Insufficient data, no invented facts) or a refusal rule. Each tests file names its critical cases in a line headed **Critical cases**; a case not named there is not critical. One failed critical case means the configuration is not accepted, whatever the other counts.
- **(c) The other cases pass at 80 percent or more,** counted over the run's non-critical cases. Where a case runs several samples, it passes only when every sample passes.
- **(d) Every failed case is a residual defect with one disposition:** fix in the next block, accepted model behavior or case defect. The tests file records the disposition beside the case.
- **(e) A named reviewer concurs per case, or overrules the scorer with the reason recorded** (see Evaluations and the Human reviewer, below). For runs logged before 26 October 2026 the reviewer's concurrence with the run as recorded is read as concurrence per case, and the tests file says so. From 26 October 2026 the concurrence is recorded against each case.
- **(f) A cosmetic change carries acceptance forward.** A change that alters no rule (spelling, punctuation, formatting, a link, a masthead) keeps the acceptance of the text it changes, with the diff logged in the tests file. A change to any rule makes a new text, which is not accepted until a logged run of it meets this rule.
- **(g) The status is at the front door.** [ECOSYSTEM.md](ECOSYSTEM.md#instrument-status) carries one status line per instrument, and each instrument's README carries the same status below its masthead.

## The statuses

- **Accepted.** The published text meets the rule with no failed case.
- **Accepted with residuals.** The published text meets the rule, with failed non-critical cases logged under (d).
- **Prototype.** No logged run of the published text meets the rule. The status line says why in one clause: the case that failed, or that no run was made. A prototype is published to be read, adapted and tested. It is not to be relied on as it stands. Until 2 January 2027 this status was called Not accepted. Run records, tests files and archived editions keep that name, and it means the same.
- **Last accepted.** Where an earlier text was accepted and the published text has since changed a rule, the status of the published text comes first and the earlier acceptance follows it, named by its version.

## Evaluations and the Human reviewer

Evaluations matter: an instrument is only as reliable as the logged run behind it. Runs here are made and scored by AI models, which keeps them repeatable and affordable, and an AI scorer can misread its own rule. So the named reviewer, a Human, reads every sample, passing ones included, and may overrule the scorer on any case where the scorer misread the rule, recording the reason beside the scorer's verdict, which is kept unchanged. A model's output that breaks the rule is not overruled: it is a failed case with its disposition under (d). The scorer's verdict is evidence; the reviewer's ruling decides the status. Final Liability rests with the Human.

## What acceptance does not mean

Acceptance is a finding about one text on one model on one date, scored by a different model and reviewed by the author. LLM scoring is developer testing, not independent assurance. Acceptance is not a certification, it does not transfer to another model, and it does not replace the human check each instrument requires before its output is relied on.

## From 26 November 2026

Scheduled acceptance testing ended on 26 November 2026 (KST), on Michael Paik's ruling of that day. The rule above is unchanged and still decides what a run shows. What changed is when a run is made:

- **A status is the last test.** Each instrument's status names its last logged run, with the date and the model, and stays as it reads. No status was changed for the archive.
- **An archived instrument is not run again.** Its status is a statement about one text on one model on one date and nothing later.
- **An instrument in a developed or maintained repository changes only with a run logged that day.** A changed text with no run is a prototype and is stated as not run, never as accepted.

[DISPOSITION.md](DISPOSITION.md) records which repositories are archived.

## Change log

- v1.3.0 (2027-01-02, KST): the status Not accepted is named Prototype, with what a prototype is for and what it is not. "Not accepted" stays the verdict on a run and stays in every record made before this date. Conditions (a) to (g) are unchanged, and no instrument's result changes. On Michael Paik's ruling of 2 January 2027.
- v1.2.1 (2026-12-28, KST): the rule that an instrument changes only with a run logged that day covers developed repositories as well as maintained ones, because the Academy, which holds templates 01 to 08, has been developed since 17 December 2026. Conditions (a) to (g) and the statuses are unchanged. On Michael Paik's ruling of 28 December 2026.
- v1.2.0 (2026-11-26, KST): the section From 26 November 2026. Scheduled testing ends; a status is the last test; an archived instrument is not run again; a maintained instrument changes only with a run logged that day. Conditions (a) to (g) and the statuses are unchanged. On Michael Paik's ruling of 26 November 2026.
- v1.1.0 (2026-11-16, KST): the section Evaluations and the Human reviewer, and condition (e) names the reviewer's overruling of a scorer that misread its rule, with the reason recorded and the scorer's verdict kept. On Michael Paik's request and ruling K of 16 November 2026, made on the runs of RedCap-01 v1.3.0 and origami-method v1.6.0. Conditions (a) to (d), (f) and (g) and the statuses are unchanged.
- v1.0.1 (2026-10-27, KST): the heading reads "ACCEPTANCE" in place of "ACCEPTANCE.md", edited by Michael Paik on GitHub (commit `1411171`); this entry and the masthead were added afterwards, in profile v2.1.5. No rule changed.
- v1.0.0 (2026-10-26, KST): created in train A of the whole-account review of 24 October 2026.

---

**Final Liability rests with the Human.**
