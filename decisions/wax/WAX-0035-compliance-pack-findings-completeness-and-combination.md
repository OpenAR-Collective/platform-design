---
id: WAX-0035
title: "Compliance Pack Findings, Completeness, and Combination"
status: Proposed
version: 0.1
area: wax
date: 2026-12-28
supersedes: none
license: CC-BY-4.0
---

# Wax Design Decision 35: Compliance Pack Findings, Completeness, and Combination

## Decision

Every Compliance Pack will record a finding on each subject of a list that the domain layer publishes, and a pack will count as complete for its jurisdiction only when no subject on the list is left unresearched. A finding says that the jurisdiction has rules on the subject, that someone researched it and found none, or that no one has researched it yet. When the packs of more than one jurisdiction govern the same record, every rule of every one of them applies, and an action must satisfy all of them, so the stricter rule controls. A rule of a child jurisdiction stands in for its parent's rule only where the parent's rule says that it gives way, and never because the child's rule says so. Where two rules cannot both be met and neither gives way, the platform does not guess: it holds the record for a person. Each answer that the platform gives names the rules it applied and the jurisdictions they came from.

## Where This Decision Sits

[Wax Design Decision 8](WAX-0008-extensibility-construct-nomenclature.md) defines the Compliance Pack, the jurisdiction tree with its marks, the coverage check, and the rule record. It says that a pack declares whether it is complete and that a state's pack layers on its country's pack, and it leaves open what complete means and how the layers combine. This decision answers both. It holds for any domain, names no jurisdiction, and states no rule of law. The domain layer supplies the list of subjects, as [HiveAR Design Decision 13](../hivear/HIVE-0013-compliance-coverage-for-collections.md) does for collections.

## Findings

A pack that is silent on a subject could mean two things: that the jurisdiction has no rule, or that no one looked. The first lets work go ahead under the parent's rules alone, and the second should not. A finding tells them apart.

> **FINDINGS**
>
> **Has rules**: the jurisdiction has rules on the subject, and the pack carries them.
>
> **Researched, none found**: someone read the sources that the finding names and found no rule on the subject. The parent's rules apply alone. The finding describes the research and does not promise that no rule exists.
>
> **Not yet researched**: no one has looked, or the research did not reach an answer. A subject that a pack leaves out counts as not yet researched.

A finding is a pack value like any other. It has a stable identifier and a rule record, it names the sources that were read and the date they were read, and it states whether someone with compliance standing has verified it. When a mechanism defines a cautious treatment for an unclear rule, as [HiveAR Design Decision 11](../hivear/HIVE-0011-collector-licensing.md) does for licensing, a pack can record the subject as having rules and mark the rule unclear.

A domain can ask for findings separately for each class of record that it names, because one jurisdiction may treat two kinds of record under different rules. A pack is then complete for each class on its own.

## What Complete Means

A pack is complete for its jurisdiction, or for one class of record in it, when every subject on the domain's list has a finding of rules or of none found. Any other pack is partial: it applies the values it has and covers nothing, as Wax Design Decision 8 provides. The platform works this out from the findings, so a pack that declares itself complete while a subject is not yet researched is treated as partial. An organization that finishes the research can record the missing findings in its own instance, and the instance is then complete by the organization's own revision.

Complete does not mean verified. A complete pack whose findings no one with compliance standing has reviewed covers its jurisdiction, and every unverified value and finding in it stays flagged.

The parent's mark "checked, nothing to add" rests on the same list. A parent marks a child that way only when every subject was researched for the child and none was found.

The list of subjects has a version, and a pack names the version that it was completed against. When a domain adds a subject, a complete pack stays complete against its own version, so that a longer list never halts work overnight, and the registry of [Wax Design Decision 10](WAX-0010-module-registry.md) shows which subjects the pack has yet to answer.

## Rules With No Mechanism

Research may find a rule that nothing in the core or a Module can carry out. The pack records the rule in its rule record and marks it not enforced. The platform shows the organization every rule of its installed packs that is not enforced, so that people can follow it by hand, and the list of them shows contributors which mechanisms are missing. A rule that is not enforced never counts as a gap in the research, and it is never shown as though the platform were applying it.

## How Rules Combine

The ordinary case needs no choice. The platform checks every rule that governs a record, whichever pack it came from, and an action goes ahead only when all of them permit it. No pack has to know what another one says.

> **COMBINATION METHODS**
>
> **All apply**: the default. Each rule is checked on its own, and the action must satisfy every one. Where a mechanism needs one value, such as how long to wait, it declares which direction is stricter and takes the strictest value.
>
> **Side by side**: each rule asks for something of its own, such as a statement that a letter must carry, and all of them are supplied.
>
> **Gives way**: the parent's rule says that a child's rule on the same subject stands in for it, and cites the source that says so. The child's rule then governs in the parent's place, even where it is looser.

The mechanism declares whether its rules all apply or are supplied side by side, because that depends on what the mechanism does and not on any law. Only a parent's rule can give way, because whether a national rule yields to a state's is a statement of law about the national rule. A pack for a state that has a looser rule than its country's therefore changes nothing by itself: both are checked, and the stricter one controls. A rule that gives way is flagged until someone with compliance standing verifies it, and until then both rules apply.

A rule gives way only to the packs of its own children, at any depth, and never to a sibling's. When a record is governed by two states and one of them has a rule that stands in for the national one, the national rule still applies through the other state.

An organization's own rules join the check like any others and can only add to it.

## When Rules Conflict

Two rules conflict when no action can satisfy both, such as two required wordings of the same statement on one notice. The platform never picks one. It holds the record for a person and names both rules.

- **A parent and a child**: the organization decides which rule it follows and records who decided, when, and why. The decision applies to every record on which the same two rules meet, and it ends when either rule changes.
- **Two jurisdictions of which neither contains the other**: the record is held until its facts settle which one governs, such as a confirmed address. Choosing one of two possible states would only be a guess about where a person is.

## The Evidence

Every check that applies a pack's rule records the rules that it read, the version of each, the jurisdiction each came from, and the one that controlled. Where a child's rule stood in for its parent's, or an organization's decision settled a conflict, the record names that as well. The organization can then show, for any past action, which rules applied and why.

## Alternatives Considered

**The most local rule always wins.** This is simple, and it would drop a national protection whenever a state wrote a looser rule. Whether it may do so is a question of law that the platform must not answer by default.

**Each state's pack repeats the national rules it keeps.** Every pack would then stand alone, and one national change would have to be made in every copy. The copies would drift apart.

**A person decides every overlap.** Most overlaps need no decision, because an action that satisfies the stricter rule satisfies both. Asking each time would bury the few real conflicts.

**A pack's publisher simply declares it complete.** Two publishers would mean two different things by the word. A shared list gives it one meaning that the platform can check.

## Implementation Phasing

**Wax v1 (MVP):** Every governing rule is checked and an action must satisfy all of them, with the rules and their jurisdictions recorded, wherever a mechanism already reads pack values.

**Wax v2:** Findings, the domain's versioned list of subjects, completeness worked out from the findings, the not enforced mark and its list, rules that give way, and the hold and recorded decision for a conflict, all with the pack pipeline and the coverage check of Wax Design Decision 8.

**Breaking change risk: LOW.** Findings and combination settings are pack data. The part to get right from the start is the evidence, because the rules behind a past action cannot be reconstructed later.

## Implications For Contributors

A Compliance Pack states a finding for every subject on its domain's list, and a finding names what was read and when. A subject with no finding is not yet researched, and nobody writes "none found" for a subject that they did not research.

A mechanism that reads pack values accepts any number of governing rules at once, declares how they combine, and declares which direction is stricter where it needs one value. It never assumes that one jurisdiction governs a record.

No pack says that its own rule overrides its parent's. Only the parent's rule can say that it gives way, with its source.

No code picks a winner between two rules that cannot both be met.

A rule that nothing can enforce is recorded and marked not enforced. It is never left out without a word.
