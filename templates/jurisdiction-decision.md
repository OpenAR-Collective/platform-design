# Template: The Rules of One Jurisdiction

Use this template for a decision that states the collection rules of one state, province, or local place, as the content of its Compliance Pack. Every jurisdiction answers the same questions, so that two of them can be compared and a gap is easy to see.

## How to use it

1. Copy the block below into a new file in the folder of the country's module family, such as `decisions/modules/united-states/`. Name the file with the next free number in the family, such as `MOD-US-0007-new-york.md`.
2. Replace everything in angle brackets.
3. Answer every row of the findings table. "Not yet researched" is an honest answer and a useful one. Write "none found" only for a subject that you researched, and say what you read.
4. Write one section for each subject that has rules.
5. Add a line for the decision to INDEX.md, and run `python3 scripts/validate.py`.

You do not have to finish. A decision with six subjects answered and the rest marked "not yet researched" can be merged, and the pack stays partial until someone answers the rest.

## Rules for the content

- **Cite the source.** Name the statute, regulation, or case with its section, and the date you read it. A regulator's web page is guidance and not law, so say which one you read.
- **Flag every rule.** Write "(needs verification)" after each statement of law. Only someone with compliance standing removes the flag, and the decision records who and when.
- **Say which debts it reaches.** Consumer and commercial debts have separate findings. A rule about one says nothing about the other.
- **State common facts once.** Where most rules share a definition of the debts and people they reach, a legal force, or an effective date, say so once under a heading such as What the Rules Reach, and leave those fields out of an entry unless it differs.
- **State the rule and not the advice.** Say what the law requires in plain words. Do not say what an agency should do about it.
- **Leave out court procedure.** Filing formats, court deadlines, and fee schedules belong to the legal module's Boilerplate Pack.
- **Do not repeat the national rules.** State only what this jurisdiction adds or changes. Both apply, and the stricter one controls.
- **Leave conflicts open.** Where a rule here cannot be met together with the national one, describe the conflict. Do not pick a winner.
- **Name no products or vendors.**

## The template

```markdown
---
id: MOD-<COUNTRY>-<number>
title: "<Jurisdiction>"
status: Proposed
version: 0.1
area: module:<country folder>
date: <YYYY-MM-DD>
supersedes: none
license: CC-BY-4.0
---

# <Country> Module Design Decision <number>: <Jurisdiction>

## Decision

The Compliance Pack <identifier, such as compliance.us.ny> will carry the rules
of <jurisdiction> on the subjects below, as read on <date>. The pack is
<complete or partial> for consumer debts and <complete or partial> for
commercial debts. Every value is a research finding that needs verification by
someone with compliance standing, is educational reference material, and is not
legal advice.

## Where This Decision Sits

<The parent's pack, the related decisions of this family, and any local places
that have decisions of their own.>

## Findings

Each row is one subject on the list of HiveAR Design Decision 13, version 1.
Every finding is one of: has rules, none found, or not yet researched.

| Subject | Consumer debts | Commercial debts | Sources read |
| --- | --- | --- | --- |
| Licensing | | | |
| Contact times and places | | | |
| Contact frequency | | | |
| Permission and channels | | | |
| Requests to stop | | | |
| Other people | | | |
| Notices | | | |
| Required and forbidden statements | | | |
| Language and accessible formats | | | |
| Disputes and proof of the debt | | | |
| Payment application | | | |
| Interest, fees, and charges | | | |
| Payment plans and settlements | | | |
| Old debts | | | |
| Credit reporting | | | |
| Lawsuits and judgments | | | |
| Protected circumstances | | | |
| Particular kinds of debt | | | |
| Sale and transfer of debt | | | |
| Records and recordings | | | |
| Privacy and data security | | | |
| Local rules | | | |

## <Subject>

> **<Short name of the rule>**
>
> **Rule**: <what it says, in plain words> (needs verification).
>
> **Source**: <authority, section, and date read>.
>
> **Legal force**: <statute, regulation, case, or guidance>.
>
> **Effective**: <date, or "in force when read">.
>
> **Debts and people it reaches**: <consumer or commercial, and any limits>.
>
> **Values**: <the hours, counts, days, amounts, or wording a pack would hold>.
>
> **Mechanism**: <the decision that carries it out, or "not enforced">.
>
> **Compared with the parent's rule**: <stricter, looser, in addition, or in
> conflict>.

<Repeat for each rule, and add a section for each subject that has rules.>

## Local Places

<Each county, city, or other place with rules of its own, with its code and its
mark: has its own pack, checked with nothing to add, or not yet researched.>

## Status of the Content

> **Read by**: <name or credit line, and date>.
>
> **Verified by**: <name, standing, and date, or "not yet verified">.
>
> **Pending changes**: <bills, rules, or cases that could change a value, or
> "not tracked">.

## Implementation Phasing

<What applies at setup in v1, and what waits for the pack pipeline in v2.>

## Implications For Contributors

<Anything that a mechanism must be able to do before these rules can be
enforced.>
```
