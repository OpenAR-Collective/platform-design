---
id: MOD-US-0009
title: "Federal Collection Rules"
status: Proposed
version: 0.1
area: module:united-states
date: 2026-12-30
supersedes: none
license: CC-BY-4.0
---

# United States Module Design Decision 9: Federal Collection Rules

## Decision

The federal Compliance Pack, compliance.us, will carry a finding on every subject that [HiveAR Design Decision 13](../../hivear/HIVE-0013-compliance-coverage-for-collections.md) lists, for consumer debts and for commercial debts, as read on 2026-12-30. This decision states the findings and the rules on the subjects that no earlier decision of this family covers, and it points to the earlier decisions for the rest. With these findings the pack answers the whole list, version 1, so it is complete in the sense of [Wax Design Decision 35](../../wax/WAX-0035-compliance-pack-findings-completeness-and-combination.md), and nothing in it is verified. Every value is a research finding that needs verification by someone with compliance standing, is educational reference material, and is not legal advice.

## Where This Decision Sits

Every state's pack is a child of this one, and an action must satisfy the rules of both. A state is covered only when the federal pack and the state's own pack are complete, so finishing the federal pack covers no state by itself.

These subjects are held elsewhere, and this decision does not repeat their values:

- [United States Module Design Decision 1](MOD-US-0001-itemization-date-and-validation-itemization.md): the itemization date and the amounts in the validation notice.
- [United States Module Design Decision 3](MOD-US-0003-federal-contact-times-call-frequency-and-permission.md): contact hours, call limits, permission by channel, and what a refusal does.
- [United States Module Design Decision 4](MOD-US-0004-federal-payment-allocation-across-debts.md): how a payment is spread across debts.
- [United States Module Design Decision 5](MOD-US-0005-interest-and-fees.md): what may be added to a debt.

## What the Rules Reach

The federal rules come from many laws, and each reaches its own debts and people. The entries use these short names (needs verification).

> **The collection act**: the Fair Debt Collection Practices Act, 15 U.S.C. 1692 to 1692p, and Regulation F, 12 CFR part 1006. They reach a person's debts for personal, family, or household purposes. They bind an agency, an attorney who regularly collects, and a debt buyer whose main business is collecting or who also collects for others. They do not bind a creditor that collects in its own name, or a servicer that took the debt before it was in default.
>
> **The credit reporting act**: the Fair Credit Reporting Act, 15 U.S.C. 1681 to 1681x, and Regulation V, 12 CFR part 1022. They bind anyone who furnishes information about a consumer, creditors included.

A section on the collection act's subjects reaches the debts and people of that act unless an entry says otherwise, and the sections on other subjects say whom they reach. A state law that protects a person more than the collection act does stands beside it (needs verification).

The pack needs three facts to apply the collection act: the role of whoever collects, whether the debt was in default when that party obtained it, and whether the debt relates to a consumer financial product or service.

## Findings

Each row is one subject on the list of HiveAR Design Decision 13, version 1. Every finding is one of: has rules, none found, or not yet researched. The sources are explained below the table.

| Subject | Consumer debts | Commercial debts | Sources read |
| --- | --- | --- | --- |
| Licensing | None found | None found | 12 CFR parts 1090 and 1092 |
| Contact times and places | Has rules | None found | The collection act, telephone rules |
| Contact frequency | Has rules | Has rules, on harassing calls | The collection act, 47 U.S.C. 223 |
| Permission and channels | Has rules | Has rules, on automated and recorded calls and texts | The collection act, telephone rules |
| Requests to stop | Has rules | Has rules, on automated and recorded calls and texts | The same |
| Other people | Has rules | None found | The collection act |
| Notices | Has rules | None found | The collection act, E-SIGN Act |
| Required and forbidden statements | Has rules | Has rules, on unfair or deceptive acts | The collection act, 15 U.S.C. 45, 12 U.S.C. 5531 |
| Language and accessible formats | Has rules | Has rules, on accessible formats | The collection act, disability and health program rules |
| Disputes and proof of the debt | Has rules | None found | The collection act |
| Payment application | Has rules | Has rules, on debts to the United States | The collection act, 31 CFR part 901 |
| Interest, fees, and charges | Has rules | Has rules, on military service and debts to the United States | The collection act, military and federal claims laws |
| Payment plans and settlements | Has rules | Has rules, on forgiven debt and personal accounts | Electronic payment rules, tax rules |
| Old debts | Has rules | None found | The collection act |
| Credit reporting | Has rules | Has rules, when an individual is reported | The credit reporting act, the collection act |
| Lawsuits and judgments | Has rules | Has rules | The collection act, wage and benefit laws, military law |
| Protected circumstances | Has rules | Has rules | Bankruptcy, military, and estate laws, the credit reporting act |
| Particular kinds of debt | Has rules | Has rules, on debts to the United States | Hospital, student loan, mortgage, card, and federal claims rules |
| Sale and transfer of debt | Has rules | Has rules, on identity theft | The collection act, the credit reporting act |
| Records and recordings | Has rules | Has rules, on recording calls | The collection act, wiretap law |
| Privacy and data security | Has rules | Has rules, on false statements and consumer reports | Financial privacy, security, and health privacy rules |
| Local rules | Has rules, in the packs of the states | Has rules, in the packs of the states | See States and Territories |

The regulations were read in the Electronic Code of Federal Regulations as of 2026-12-28, and most statutes at the Legal Information Institute. The commercial findings also rest on reading done on 2026-10-11. Decisions of the lower courts were not read systematically, and a finding of none rests on the laws named here.

**Guidance that was withdrawn.** On May 12, 2025, the Consumer Financial Protection Bureau withdrew its opinions on medical debt, old debts, and fees for a way of paying, with several bulletins on collection. The statutes and regulations behind them did not change. This decision rests no rule on a withdrawn document (needs verification).

## Licensing

No federal license or registration for collectors was found. A federal registry of companies under certain orders was rescinded in October 2025. The states license collectors, as [United States Module Design Decision 6](MOD-US-0006-state-collection-licensing.md) describes (needs verification).

## Contact Times, Frequency, and Permission

United States Module Design Decision 3 holds these rules. One more reaches every debt.

> **Harassing calls**
>
> **Rule**: a call made to harass a person is a crime, whoever makes it (needs verification).
>
> **Source**: 47 U.S.C. 223.
>
> **Values**: none.
>
> **Mechanism**: not enforced.

## Requests to Stop

United States Module Design Decision 3 says that a written request to stop, or a written refusal to pay, ends communication about the debt, and that a request about one medium, time, or place narrows it.

> **What may still be sent**
>
> **Rule**: after a written request to stop or a written refusal to pay, a collector may send only a message that its efforts are ending, a notice that it or the creditor may use a remedy that it ordinarily uses, and a notice that it or the creditor intends to use a specific remedy (needs verification).
>
> **Source**: 15 U.S.C. 1692c(c); 12 CFR 1006.6(c).
>
> **Values**: no count, format, or deadline. A mortgage servicer that is a collector may also send certain notices that the mortgage rules require.
>
> **Mechanism**: [HiveAR Design Decision 10](../../hivear/HIVE-0010-contact-windows-frequency-and-permission.md), for the refusal, and [HiveAR Design Decision 21](../../hivear/HIVE-0021-debt-holds-and-the-action-check.md), for the message types that may still go out.

Whether a collector may send proof of the debt to a person who asked it to stop and disputed afterward is unsettled. A federal appeals court named the question in June 2026 and left it open (needs verification).

## Other People

> **Who stands in the person's place**
>
> **Rule**: for the rules on communication, the consumer includes a spouse, a parent of a minor, a guardian, a person authorized to act for a deceased person's estate, and a confirmed successor in interest on a mortgage. This does not make any of them owe the debt (needs verification).
>
> **Source**: 15 U.S.C. 1692c(d); 12 CFR 1006.6(a).
>
> **Mechanism**: HiveAR Design Decision 10, by role.

> **Who may be told about the debt**
>
> **Rule**: a collector may talk about a debt only with the consumer, the consumer's attorney, a consumer reporting agency, the creditor, the creditor's attorney, and its own attorney. The exceptions are the consumer's prior consent given directly to this collector, a court's permission, and what a remedy after judgment reasonably requires (needs verification).
>
> **Source**: 15 U.S.C. 1692c(b); 12 CFR 1006.6(d).
>
> **Values**: consent given to the creditor or to an earlier collector does not count. The list does not name a mailing or texting company, and whether using one breaks the rule was not settled by the best-known case (needs verification).
>
> **Mechanism**: not enforced.

> **Asking where the person is**
>
> **Rule**: a collector that contacts someone else may ask only for the consumer's home address, home telephone number, and place of work. The caller gives a name, says that the call is to confirm or correct location information, names the employer only if expressly asked, and does not say that a debt is owed. Nothing on an envelope or in a message shows that it concerns a debt, and no postcard is used (needs verification).
>
> **Source**: 15 U.S.C. 1692a(7) and 1692b; 12 CFR 1006.10.
>
> **Values**: one contact for each person asked, unless that person asks for another or the collector reasonably believes that the earlier answer was wrong or incomplete and that the person now has a correct one. To find who handles an estate, the collector may ask for the person authorized to act for it.
>
> **Mechanism**: HiveAR Design Decision 10, for the count, and [HiveAR Design Decision 23](../../hivear/HIVE-0023-required-wording.md), for what the caller must say. What may not be said is not enforced.

> **A person with an attorney**
>
> **Rule**: a collector that knows an attorney represents the person on the debt, and that can readily find the attorney's name and address, contacts the attorney only. The limit lifts when the attorney agrees or does not answer within a reasonable time, and the collector may answer a contact that the person starts (needs verification).
>
> **Source**: 15 U.S.C. 1692b(6) and 1692c(a)(2); 12 CFR 1006.6(b)(2).
>
> **Values**: no number of days.
>
> **Mechanism**: HiveAR Design Decision 21, for a hold on contacting the person that a person ends when the reasonable time has passed.

## Notices

United States Module Design Decision 1 holds the amounts of the validation notice and its itemization date. These entries hold the rest.

> **The validation notice: when**
>
> **Rule**: a collector gives the validation information in its first communication or in a notice sent soon after it. No later notice is needed when the person pays first (needs verification).
>
> **Source**: 15 U.S.C. 1692g(a), (d), and (e); 12 CFR 1006.34(a) and (b)(2).
>
> **Values**: five days after the initial communication. Court papers, a claim filed in a bankruptcy, and a voicemail limited as described below are not an initial communication.
>
> **Mechanism**: [HiveAR Design Decision 22](../../hivear/HIVE-0022-required-notices-and-waiting-periods.md).

> **The validation notice: what it says**
>
> **Rule**: besides the amounts, the notice carries the items under Values, clearly and conspicuously. A collector that uses the Bureau's model form, or a form substantially like it, meets the rules on content and format (needs verification).
>
> **Source**: 15 U.S.C. 1692g(a); 12 CFR 1006.34(c) and (d) and its Model Form B-1.
>
> **Values**: these items.
>
> - The statement that the collector is attempting to collect a debt and that information obtained will be used for that purpose.
> - The collector's name, and the address where it accepts disputes.
> - The person's name and mailing address.
> - The creditor on the itemization date, for a debt related to a consumer financial product or service.
> - The account number on the itemization date, or a shortened form of it.
> - The current creditor.
> - The date on which the validation period ends, with what a written dispute, a written request for the original creditor, and silence by that date each do.
> - A pointer to www.cfpb.gov/debt-collection, for a debt related to a consumer financial product or service.
> - In an electronic notice, how to dispute electronically.
> - A separate section in which the person can tick a reason for a dispute or ask for the original creditor.
>
> **Mechanism**: HiveAR Design Decision 23.

> **The end of the validation period**
>
> **Rule**: the period ends a number of days after the person receives the notice or is assumed to. A notice that is returned and sent again starts a new period (needs verification).
>
> **Source**: 12 CFR 1006.34(b)(5).
>
> **Values**: 30 days. Receipt may be assumed on any day that is at least five days after sending, without counting Saturdays, Sundays, and federal holidays.
>
> **Mechanism**: HiveAR Design Decision 22, for assumed delivery and returned mail.

> **A person who has died**
>
> **Rule**: when a collector knows or should know that the consumer has died and the consumer never received the notice, it gives the notice to a person authorized to act for the estate, addressed by name (needs verification).
>
> **Source**: comment 34(a)(1)-1 to 12 CFR part 1006.
>
> **Mechanism**: HiveAR Design Decision 22. Finding that person is not enforced.

> **How a required notice is delivered**
>
> **Rule**: a required notice is sent in a way reasonably expected to reach the person, in a form that the person can keep. A notice reported as undelivered was not properly sent. An address that the person opted out of is not used (needs verification).
>
> **Source**: 12 CFR 1006.42.
>
> **Values**: mail to the last known address is enough unless the collector knew or should have known that the person is not there. Consent under section 101(c) of the E-SIGN Act, 15 U.S.C. 7001(c), is needed to send electronically a notice that follows the first communication, an answer that names the original creditor, or proof of the debt.
>
> **Mechanism**: HiveAR Design Decision 22.

## Required and Forbidden Statements

> **Saying that this is debt collection**
>
> **Rule**: the first communication says that the collector is attempting to collect a debt and that any information obtained will be used for that purpose. Each later one says that it is from a debt collector. When the first was spoken, the first written one repeats the full statement (needs verification).
>
> **Source**: 15 U.S.C. 1692e(11); 12 CFR 1006.18(e).
>
> **Values**: no exact wording. The statement is in the language of the rest of the communication.
>
> **Mechanism**: HiveAR Design Decision 23.

> **The voicemail that does not disclose a debt**
>
> **Rule**: a voicemail that holds only a business name that does not indicate debt collection, a request to reply, the name of a person to contact, and a telephone number is not a communication, so it needs no statement about debt. It still counts as an attempt to contact (needs verification).
>
> **Source**: 12 CFR 1006.2(b), (d), and (j).
>
> **Values**: it may add a greeting, the date and time, suggested times to reply, and that any representative can help. Anything else ends the protection. Texts and emails are not included.
>
> **Mechanism**: HiveAR Design Decision 10 counts it, and HiveAR Design Decision 23 supplies what it must hold. What it may not add is not enforced.

> **False or misleading statements**
>
> **Rule**: a collector may not use a false, deceptive, or misleading statement. Among the named examples are posing as the government, an attorney, or a consumer reporting agency; misstating the amount or the legal status of a debt; saying that not paying is a crime or leads to arrest; threatening what is unlawful or not intended; and sending papers that look like a court's (needs verification).
>
> **Source**: 15 U.S.C. 1692e; 12 CFR 1006.18.
>
> **Values**: an employee may use an assumed name consistently when the collector can readily tell who it is.
>
> **Mechanism**: not enforced.

> **Harassment**
>
> **Rule**: a collector may not harass, oppress, or abuse any person. Conduct is judged by its effect across every channel together (needs verification).
>
> **Source**: 15 U.S.C. 1692d; 12 CFR 1006.14.
>
> **Values**: none for texts, email, or letters.
>
> **Mechanism**: not enforced, apart from the call limits of United States Module Design Decision 3.

> **Postdated payments**
>
> **Rule**: a collector may not accept a check or a similar payment dated far ahead unless it gives written notice before it deposits it, and may never deposit one early (needs verification).
>
> **Source**: 15 U.S.C. 1692f(2) to (4); 12 CFR 1006.22(c).
>
> **Values**: a date more than five days ahead. The notice goes no more than ten and no fewer than three business days before the deposit.
>
> **Mechanism**: HiveAR Design Decision 22, for the notice before the deposit.

> **Taking property without a court**
>
> **Rule**: no one covered by the act may take or disable property without a court, or threaten to, without a present right to possess it and a present intention to take it, or when it is exempt (needs verification).
>
> **Source**: 15 U.S.C. 1692f(6); 12 CFR 1006.22(e).
>
> **Mechanism**: not enforced.

> **Postcards and envelopes**
>
> **Rule**: no postcard is sent about a debt. An envelope shows only the collector's address, and its business name when that does not indicate debt collection (needs verification).
>
> **Source**: 15 U.S.C. 1692f(7) and (8); 12 CFR 1006.22(f).
>
> **Mechanism**: not enforced.

> **Unfair or deceptive conduct in general**
>
> **Rule**: no one may use an unfair or deceptive act in business. For a consumer financial product, an abusive act is forbidden too (needs verification).
>
> **Source**: 15 U.S.C. 45; 12 U.S.C. 5531 and 5536.
>
> **Values**: the first reaches consumer and commercial debts. The second reaches creditors that collect their own consumer debts as well as agencies and buyers.
>
> **Mechanism**: not enforced.

> **Discrimination**
>
> **Rule**: a creditor may not discriminate in how it collects on the basis of race, color, religion, national origin, sex, marital status, age, or public assistance income (needs verification).
>
> **Source**: 15 U.S.C. 1691; 12 CFR 1002.2(m) and 1002.4(a).
>
> **Values**: for consumer and business credit. An agency that makes no credit decisions is generally outside it.
>
> **Mechanism**: not enforced.

## Language and Accessible Formats

> **A translated notice**
>
> **Rule**: sending the validation notice in another language is optional. A translation is complete and accurate, and the English notice goes with it or went before it. A collector that prints the offer of a Spanish notice must send one when asked (needs verification).
>
> **Source**: 12 CFR 1006.34(d)(3)(vi) and (e).
>
> **Mechanism**: HiveAR Design Decision 23, for the text in each language, and HiveAR Design Decision 22, for the notice that the person asked for.

No rule was found in the Fair Debt Collection Practices Act or Regulation F that requires a collector to ask about or record a language.

> **Help with language in health care billing**
>
> **Rule**: a health program that receives federal money includes a notice that language help and other aids are available with its billing and collection materials (needs verification).
>
> **Source**: 45 CFR 92.11.
>
> **Values**: in English and the 15 languages that people with limited English speak most in its state. The duty is the provider's, and the contract may pass it to an agency.
>
> **Mechanism**: HiveAR Design Decision 23.

> **People with disabilities**
>
> **Rule**: a business that serves the public gives help such as an accessible format when a person needs it to communicate, and answers relay calls as it answers others (needs verification).
>
> **Source**: 42 U.S.C. 12182; 28 CFR 36.303; for recipients of federal money, 29 U.S.C. 794.
>
> **Values**: the act names banks, law offices, and hospitals. Whether it reaches an agency that stands alone is unsettled.
>
> **Mechanism**: [HiveAR Design Decision 17](../../hivear/HIVE-0017-contact-language-and-accessible-formats.md) records what the person needs.

## Disputes and Proof of the Debt

> **A written dispute**
>
> **Rule**: when a person disputes the debt in writing within the validation period, the collector stops collecting the debt, or the disputed part, until it sends proof of the debt or a copy of a judgment (needs verification).
>
> **Source**: 15 U.S.C. 1692g(b); 12 CFR 1006.38(d).
>
> **Values**: no deadline to answer. A returned response form and an electronic message through a channel that the collector accepts are written disputes. Neither text says what the proof must contain. For a dispute that repeats an earlier one with nothing new, a notice that says so ends the stop.
>
> **Mechanism**: [HiveAR Design Decision 12](../../hivear/HIVE-0012-disputes.md) records the dispute, and HiveAR Design Decision 21 stops collection.

> **The name of the original creditor**
>
> **Rule**: when a person asks in writing within the validation period for the original creditor's name and address, the collector stops collecting until it sends them (needs verification).
>
> **Source**: 15 U.S.C. 1692g(b); 12 CFR 1006.38(c).
>
> **Mechanism**: HiveAR Design Decision 21.

> **Nothing may overshadow these rights**
>
> **Rule**: collection may go on during the validation period until a written dispute or request arrives, and nothing said or sent in that time may overshadow or contradict the right to dispute. Silence is not an admission (needs verification).
>
> **Source**: 15 U.S.C. 1692g(b) and (c); 12 CFR 1006.38(b) and (d)(1).
>
> **Mechanism**: not enforced.

A spoken or late dispute does not start the federal stop. A disputed debt must still be reported as disputed, whatever form the dispute took, and United States Module Design Decision 4 keeps payments away from it (needs verification).

## Payment Application

United States Module Design Decision 4 holds the rule for consumer debts. A debt to the United States has an order of its own, which is under Particular Kinds of Debt.

## Interest, Fees, and Charges

United States Module Design Decision 5 holds the rule for consumer debts, including charges for a way of paying. The cap during military service is under Protected Circumstances.

## Payment Plans and Settlements

No rule was found that requires a written agreement, a confirmation, a receipt, or a settlement letter. These federal rules touch the subject.

> **Recurring withdrawals**
>
> **Rule**: an electronic withdrawal from a consumer's account that repeats at regular intervals needs the consumer's authorization in a signed or similarly authenticated writing, and the consumer receives a copy. When the amount will vary, the person who withdraws it or the bank gives written notice of the amount and date first (needs verification).
>
> **Source**: 15 U.S.C. 1693e; 12 CFR 1005.10(b) and (d).
>
> **Values**: ten days before the scheduled date. The consumer may choose to be told only about changes outside a stated range. It turns on the account that is debited, so a business debt paid from a personal account is included.
>
> **Mechanism**: HiveAR Design Decision 22, for the notice of a varying amount. The authorization itself is not enforced.

> **One-time withdrawals**
>
> **Rule**: a check that is turned into an electronic withdrawal needs a notice for each transaction. A fee for a returned payment that is taken electronically needs a notice that states it (needs verification).
>
> **Source**: 12 CFR 1005.3(b)(2) and (3).
>
> **Values**: a single withdrawal authorized by telephone or on a website needs the consumer's authorization and no writing under this rule.
>
> **Mechanism**: HiveAR Design Decision 23, for the text. A payment network's own rules are not law and are left out.

Whether an authorization passes to a new collector or buyer, and whether a payment plan may require automatic withdrawals, are open questions for counsel (needs verification).

> **Forgiven debt**
>
> **Rule**: a lender, or a business that buys debts, that cancels enough of a person's debt in a year files a form with the tax service and sends the person a statement (needs verification).
>
> **Source**: 26 U.S.C. 6050P; 26 CFR 1.6050P-1 and 1.6050P-2.
>
> **Values**: $600 or more, with the statement due by January 31. For consumer and commercial debts. It leaves out a seller that financed its own goods or services, and an agency that owns nothing does not appear to be bound.
>
> **Mechanism**: HiveAR Design Decision 22, for the statement. The form itself is not enforced.

## Old Debts

> **No lawsuit on an expired debt**
>
> **Rule**: a collector may not sue, or threaten to sue, on a debt whose time to sue has passed, whether or not it knows (needs verification).
>
> **Source**: 12 CFR 1006.26(b).
>
> **Values**: the time comes from other law, usually a state's. A claim filed in a bankruptcy is left out.
>
> **Mechanism**: HiveAR Design Decision 21, for a hold on suing once the time is recorded as passed. Working out whether it has passed is not enforced.

No federal rule requires a notice about an old debt. The Bureau proposed one in 2020 and did not adopt it. Its 2023 opinion on old debts was withdrawn on May 12, 2025, and the regulation stands without it (needs verification).

## Credit Reporting

These rules reach everyone who furnishes information about a consumer to a consumer reporting agency, except where an entry says otherwise. They turn on whether the information is about a consumer, and not on whether the debt is.

> **Contact before the first report**
>
> **Rule**: a collector may not report a debt until it has spoken with the person about it, or has sent a letter or an electronic message about it and waited a reasonable time for a notice that it was not delivered (needs verification).
>
> **Source**: 12 CFR 1006.30(a).
>
> **Values**: 14 consecutive days is reasonable. A notice of failed delivery in that time means trying again. The validation notice counts as the letter, and a voicemail does not count as speaking. Reports to an agency that compiles check-writing histories are left out.
>
> **Mechanism**: HiveAR Design Decision 22, for the required message and its wait.

> **Accurate reports, corrected promptly**
>
> **Rule**: no one furnishes information that it knows, or has reasonable cause to believe, is wrong. One that finds that something it furnished is wrong or incomplete promptly corrects it, and marks a disputed item as disputed. Each furnisher keeps written policies on accuracy (needs verification).
>
> **Source**: 15 U.S.C. 1681s-2(a)(1) to (3); 12 CFR 1022.42; for collectors, 12 CFR 1006.18(c)(2).
>
> **Values**: no number of days.
>
> **Mechanism**: HiveAR Design Decision 12 records that a debt is disputed. Correcting a report is not enforced.

> **The date that the debt first went unpaid**
>
> **Rule**: one that reports a debt placed for collection or charged off tells the agency the month and year in which the delinquency began. A sale or a new placement does not change that date (needs verification).
>
> **Source**: 15 U.S.C. 1681s-2(a)(5).
>
> **Values**: 90 days after furnishing the information. A collector may report the date that the original creditor reported. When there was none, it follows reasonable procedures to find the date.
>
> **Mechanism**: [HiveAR Design Decision 24](../../hivear/HIVE-0024-facts-that-travel-with-a-debt.md), for the date that travels with the debt, and [Wax Design Decision 36](../../wax/WAX-0036-deadlines.md).

> **A dispute sent to the furnisher**
>
> **Rule**: a furnisher investigates a consumer's dispute about a debt that it reported, tells the consumer the result, and corrects the agencies. It may decline a frivolous dispute when it says why (needs verification).
>
> **Source**: 15 U.S.C. 1681s-2(a)(8); 12 CFR 1022.43.
>
> **Values**: 30 days from receipt, and up to 15 more when the consumer sends more information in that time. Five business days to say that a dispute is frivolous.
>
> **Mechanism**: HiveAR Design Decision 12, with Wax Design Decision 36.

> **A dispute that arrives through an agency**
>
> **Rule**: a furnisher investigates, reports back to the agency, and corrects, deletes, or blocks an item that is wrong or that it cannot verify. A deleted item returns only when the furnisher certifies it (needs verification).
>
> **Source**: 15 U.S.C. 1681s-2(b) and 1681i(a).
>
> **Values**: before the agency's own period ends, which is 30 days from the day the agency received the dispute, or up to 45. The agency has five business days to pass it on.
>
> **Mechanism**: HiveAR Design Decision 12, with Wax Design Decision 36.

> **Telling a customer about negative information**
>
> **Rule**: a financial institution that extends credit and reports to a nationwide agency tells the customer in writing about negative information (needs verification).
>
> **Source**: 15 U.S.C. 1681s-2(a)(7).
>
> **Values**: before reporting, or no later than 30 days after. One notice covers the account. It does not appear to reach an agency that extends no credit, and a debt buyer's position is unsettled.
>
> **Mechanism**: HiveAR Design Decision 22.

> **Medical debts**
>
> **Rule**: one that reports for a medical provider tells the agency that it furnishes medical information (needs verification).
>
> **Source**: 15 U.S.C. 1681s-2(a)(9).
>
> **Values**: the nationwide agencies may not list a veteran's medical debt until one year after the service, or one that is paid or settled.
>
> **Mechanism**: not enforced.

A 2025 rule that would have kept most medical debt off the reports that creditors see was set aside by a court on July 11, 2025. The published regulations still print it, at 12 CFR 1022.38 (needs verification).

How long an item may stay on a report binds the agency and not the furnisher: seven years for a debt in collection, counted from 180 days after the delinquency began (needs verification).

> **Reasons to pull a report**
>
> **Rule**: no one obtains a consumer report without a permitted purpose. Collecting an account that the consumer owes on credit is one (needs verification).
>
> **Source**: 15 U.S.C. 1681b(a)(3) and (f).
>
> **Values**: whether a debt that did not begin as credit, such as a fine, supports a report is unsettled.
>
> **Mechanism**: not enforced.

## Lawsuits and Judgments

> **Where a collector may sue**
>
> **Rule**: a collector sues where the person signed the contract or where the person lives when the suit begins. A suit to enforce an interest in real property is brought where the property is (needs verification).
>
> **Source**: 15 U.S.C. 1692i; 12 CFR 1006.30(d).
>
> **Mechanism**: not enforced.

> **Before a default judgment**
>
> **Rule**: before a court enters judgment against a person who did not appear, the plaintiff files a statement, under oath, that says whether the person is in military service, with facts that support it, or that it cannot tell (needs verification).
>
> **Source**: 50 U.S.C. 3931.
>
> **Values**: for a consumer debt or a commercial one, whenever an individual is sued.
>
> **Mechanism**: not enforced.

> **What a judgment can take from wages**
>
> **Rule**: a garnishment for an ordinary debt takes no more than the lesser of a share of the week's disposable earnings and the part above a multiple of the federal minimum wage. A state's stricter limit applies instead (needs verification).
>
> **Source**: 15 U.S.C. 1673 and 1677; 29 CFR part 870.
>
> **Values**: 25 percent, and 30 times the minimum wage. At $7.25 an hour, nothing can be taken from $217.50 a week or less. Orders for support, for taxes, and under a chapter 13 plan are left out. Whether a commercial judgment against an individual is included needs verification.
>
> **Mechanism**: not enforced.

> **Federal benefits**
>
> **Rule**: Social Security, veterans' benefits, and several other federal benefits and pensions cannot be taken by legal process for an ordinary debt. A bank that receives a garnishment order leaves the person the benefits that were directly deposited in the recent past (needs verification).
>
> **Source**: 42 U.S.C. 407; 38 U.S.C. 5301; 29 U.S.C. 1056(d); 31 CFR part 212.
>
> **Values**: the bank looks back two months. The duty to look is the bank's.
>
> **Mechanism**: not enforced.

## Protected Circumstances

### Bankruptcy

> **Everything stops at filing**
>
> **Rule**: a bankruptcy filing stops every act to collect a debt that arose before it, including suits, judgments, liens, and setoff (needs verification).
>
> **Source**: 11 U.S.C. 362.
>
> **Values**: from the filing and not from the day that anyone learns of it, for a consumer debt or a commercial one. It ends when the case is closed or dismissed or the discharge is granted or denied. For a person with an earlier case dismissed in the past year it can end after 30 days, and with two or more it may not begin.
>
> **Mechanism**: HiveAR Design Decision 21, for a hold on the person that stops every action that collects. Filing a claim with the court stays possible.

> **Others who owe the same consumer debt**
>
> **Rule**: in a chapter 13 case, a creditor may not collect a consumer debt from an individual who owes it with the debtor, until the case ends or a court allows it (needs verification).
>
> **Source**: 11 U.S.C. 1301.
>
> **Values**: consumer debts only, so a person who guaranteed a business debt has no such protection. For cases filed on or after November 10, 2026, a person may use chapter 13 with less than $2,750,000 of debt.
>
> **Mechanism**: HiveAR Design Decision 21, for a hold on the debt.

> **After the discharge**
>
> **Rule**: a discharge permanently bars collecting the debt from the person. It does not free anyone else who owes it, and the person may still choose to pay (needs verification).
>
> **Source**: 11 U.S.C. 524.
>
> **Values**: a new promise to pay counts only when it meets the court's requirements for a reaffirmation. The bar covers personal liability, so a lien that survived is a separate question.
>
> **Mechanism**: [HiveAR Design Decision 1](../../hivear/HIVE-0001-entity-data-model-person-business-and-entity-relationships.md), for releasing the person from the debt, and HiveAR Design Decision 21.

> **What a claim must show**
>
> **Rule**: a claim against an individual lists the principal, interest, and fees from before the filing. A claim on a purchased card debt also names the entity that sold it and the entity owed at the last transaction, with the dates of the last transaction, the last payment, and the charge-off (needs verification).
>
> **Source**: Federal Rules of Bankruptcy Procedure 3001(c) and 3002(c).
>
> **Values**: 70 days after a voluntary case begins, in most cases. A claim on a debt that is too old to sue on may be refused, and filing it does not by itself break the collection act.
>
> **Mechanism**: HiveAR Design Decision 24, for the facts that travel, and Wax Design Decision 36, for the date.

### Death

> **An estate that owes the United States**
>
> **Rule**: when an estate cannot pay everyone, a debt to the federal government comes first, and a representative who pays others before it can be personally liable (needs verification).
>
> **Source**: 31 U.S.C. 3713.
>
> **Mechanism**: not enforced.

> **Credit card balances of a person who died**
>
> **Rule**: when the administrator of an estate asks for the balance, a card issuer states it promptly, adds no fees, and adds no further interest if it is paid soon after (needs verification).
>
> **Source**: 12 CFR 1026.11(c).
>
> **Values**: 30 days to pay after the balance is stated. Whether a debt buyer is bound is unsettled.
>
> **Mechanism**: not enforced.

No federal rule was found that makes a relative owe the debt of a person who died. State law decides that (needs verification). Whom a collector may talk to is under Other People.

### Military Service

> **The cap on interest**
>
> **Rule**: a debt that a servicemember took on before service bears no more than a set rate during service, once the person asks with proof. The excess is forgiven, and the payment goes down to match (needs verification).
>
> **Source**: 50 U.S.C. 3937.
>
> **Values**: 6 percent a year, with most fees counted as interest. The person may ask until 180 days after service ends, and the cap then reaches back to the first day. For a mortgage it lasts one year longer. For a consumer debt or a commercial one that the person owes. Whether it binds a buyer or a collector is unsettled.
>
> **Mechanism**: [HiveAR Design Decision 5](../../hivear/HIVE-0005-debt-structure-and-balance-composition.md) holds the interest setting. Applying the cap is not enforced.

> **Property, homes, and leases**
>
> **Rule**: during service, and for a time afterward in some cases, certain contracts cannot be enforced against a servicemember by taking property, foreclosing, or evicting without a court's order. A servicemember who ends a lease early under the act owes no charge for that (needs verification).
>
> **Source**: 50 U.S.C. 3951 to 3953, 3955, and 3958.
>
> **Mechanism**: HiveAR Design Decision 21, for a hold on the action.

> **A business run by a servicemember**
>
> **Rule**: during service, a servicemember's own property may not be taken for a debt of the business for which the person is personally liable, unless a court allows it (needs verification).
>
> **Source**: 50 U.S.C. 4026.
>
> **Values**: for commercial debts.
>
> **Mechanism**: HiveAR Design Decision 21.

> **No harm for asking**
>
> **Rule**: a request for this protection is not by itself a reason to report the person badly or to mark the person's record as military (needs verification).
>
> **Source**: 50 U.S.C. 3919.
>
> **Mechanism**: not enforced. A record of military service is kept out of every credit report file.

> **Loans that were never valid**
>
> **Rule**: a consumer loan to a servicemember or a dependent that breaks the limits of the Military Lending Act is void from the start (needs verification).
>
> **Source**: 10 U.S.C. 987; 32 CFR part 232.
>
> **Values**: a yearly cost of more than 36 percent is one of the limits. Home loans, and loans to buy the property that secures them, are left out.
>
> **Mechanism**: not enforced.

### Identity Theft

> **Identity theft: reporting**
>
> **Rule**: a furnisher that receives an identity theft report from a consumer at the address it gave for them stops reporting the information, unless it later learns that the information is correct. It does not report again what an agency has blocked (needs verification).
>
> **Source**: 15 U.S.C. 1681s-2(a)(6); 12 CFR 1022.3(i).
>
> **Mechanism**: HiveAR Design Decision 21.

> **Identity theft: what a collector must do**
>
> **Rule**: a collector that is told that a debt may be fraudulent tells the creditor that it collects for. When the person asks, it gives the information that a person who disputes the debt would receive (needs verification).
>
> **Source**: 15 U.S.C. 1681m(g).
>
> **Values**: no number of days, no form, and no police report.
>
> **Mechanism**: HiveAR Design Decision 21, for the hold and its reason, and HiveAR Design Decision 22, for the information that the person asked for. Telling the creditor is not enforced.

## Particular Kinds of Debt

### Medical Debt

> **Hospitals that owe patients a chance at financial help**
>
> **Rule**: a tax-exempt hospital makes reasonable efforts to learn whether a patient qualifies for its financial help before it, its agency, or a buyer of the debt takes certain steps: reporting the debt, suing, garnishing, placing a lien, or selling the debt without protective terms (needs verification).
>
> **Source**: 26 CFR 1.501(r)-6.
>
> **Values**: 120 days from the first bill after discharge, and a written notice at least 30 days before the first step. An application received within 240 days of that bill suspends the steps. The rule binds the hospital, which has to bind its agency by contract.
>
> **Mechanism**: HiveAR Design Decision 22, for the notice and the waits, and HiveAR Design Decision 21, for the suspension.

> **Amounts that a patient does not owe**
>
> **Rule**: a provider may not bill an insured patient more than the in-network share for most emergency care, and for some care at an in-network facility (needs verification).
>
> **Source**: 42 U.S.C. 300gg-131 and 300gg-132; 45 CFR 149.410 and 149.420.
>
> **Values**: the rule binds the provider. Asking for more than the law allows may break the rule on false statements.
>
> **Mechanism**: not enforced.

> **An uninsured patient's dispute of a bill**
>
> **Rule**: while a patient's federal dispute of a bill over the estimate is pending, the provider does not move the bill to collection and stops collection that began (needs verification).
>
> **Source**: 45 CFR 149.620.
>
> **Values**: a bill at least $400 over the estimate, disputed within 120 days. The rule binds the provider, so an agency learns of it from its client.
>
> **Mechanism**: HiveAR Design Decision 21.

### Student Loans

> **Defaulted federal loans**
>
> **Rule**: a federal loan leaves default after a series of affordable monthly payments. The government or a guaranty agency may garnish wages without a court, after notice and a chance for a hearing. No time limit applies to collecting these loans (needs verification).
>
> **Source**: 20 U.S.C. 1078-6, 1091a, and 1095a; 34 CFR 682.405 and 685.211(f).
>
> **Values**: nine payments in ten months. A garnishment of up to 15 percent, with 30 days' notice. On July 1, 2027, a borrower may do this twice for each loan, where today it is once. Garnishment was reported as paused at the end of 2026, which the department's own pages could not confirm.
>
> **Mechanism**: not enforced.

> **Private loans**
>
> **Rule**: when a student dies, the holder of a private education loan releases a cosigner. A cosigner's death or bankruptcy alone does not put the loan in default (needs verification).
>
> **Source**: 15 U.S.C. 1650(g).
>
> **Mechanism**: HiveAR Design Decision 1, for the release.

### Mortgages

These rules bind the servicer of a home loan, so they reach a collector only when it services the loan (needs verification).

> **Contact that a servicer still owes**
>
> **Rule**: a servicer tries to reach a borrower who falls behind and sends a written notice of the help available. After a request to stop contact, a changed notice that asks for no payment may still be owed (needs verification).
>
> **Source**: 12 CFR 1024.39.
>
> **Values**: contact by day 36 and a letter by day 45. The changed notice goes no more than once in 180 days.
>
> **Mechanism**: HiveAR Design Decision 22, whose notice rule can go out despite a hold.

> **Waiting before foreclosure**
>
> **Rule**: a servicer does not start a foreclosure until the loan is far enough behind, and a complete application for help stops it (needs verification).
>
> **Source**: 12 CFR 1024.41(f) and (g).
>
> **Values**: more than 120 days.
>
> **Mechanism**: HiveAR Design Decision 21.

> **Statements**
>
> **Rule**: the holder or servicer of a closed-end home loan sends a statement each billing cycle. A charged-off loan is excused only when nothing more is added and a last statement says so (needs verification).
>
> **Source**: 12 CFR 1026.41.
>
> **Values**: small servicers are excused. The rule can reach a buyer of charged-off home loans.
>
> **Mechanism**: HiveAR Design Decision 22.

> **A change of servicer or owner**
>
> **Rule**: the borrower is told when the servicer or the owner changes, and a payment sent to the old servicer in time is not late for a while (needs verification).
>
> **Source**: 12 CFR 1024.33 and 1026.39; 15 U.S.C. 1641(g).
>
> **Values**: 15 days before from the old servicer, 15 days after from the new one, and 30 days after from a new owner. Sixty days for a payment sent to the old servicer.
>
> **Mechanism**: HiveAR Design Decision 22.

### Credit Cards

> **A billing dispute**
>
> **Rule**: after a cardholder disputes a charge in writing, the creditor does not collect the disputed part, and neither it nor its agent reports it as unpaid, until the dispute is resolved (needs verification).
>
> **Source**: 12 CFR 1026.13.
>
> **Values**: a dispute within 60 days after the statement that first shows the charge. The creditor answers within two billing cycles and no more than 90 days.
>
> **Mechanism**: HiveAR Design Decision 12, and HiveAR Design Decision 21.

### Debts Owed to the Federal Government

> **Charges, payments, and offsets**
>
> **Rule**: a debt to a federal agency has its own interest, its own order for applying a payment, and its own ways to collect without a court, which only the government uses. A contractor leaves disputes, compromises, and suits to the agency (needs verification).
>
> **Source**: 31 U.S.C. 3711, 3717, and 3720D; 31 CFR parts 285 and 901.
>
> **Values**: 4 percent interest for debts that begin in 2026, and up to 6 percent a year as a penalty. Payments go to contingency fees, penalties, administrative costs, interest, and principal, in that order. For consumer and commercial debts.
>
> **Mechanism**: [HiveAR Design Decision 7](../../hivear/HIVE-0007-payment-application-and-waterfall.md) can hold the order as a waterfall. The rest is not enforced.

> **Federal taxes placed with private agencies**
>
> **Rule**: an agency under contract with the tax service may ask for payment and offer an installment plan. It takes no debt of a person in one of the protected groups, and payment goes to the Treasury only (needs verification).
>
> **Source**: 26 U.S.C. 6306.
>
> **Values**: an installment plan of up to seven years. Among the protected groups are people who have died, are under 18, serve in a combat zone, or have a low income.
>
> **Mechanism**: not enforced.

### Financed Sales

> **Claims that follow the debt**
>
> **Rule**: a contract that finances a consumer purchase carries a notice that lets the person raise against any later holder the claims and defenses that the person has against the seller (needs verification).
>
> **Source**: 16 CFR part 433.
>
> **Mechanism**: not enforced. HiveAR Design Decision 12 records such a defense as a dispute.

> **Terms that a consumer contract may not hold**
>
> **Rule**: a lender or a seller within the Federal Trade Commission's reach may not use a confession of judgment, most wage assignments, or a security interest in household goods, and tells a cosigner in writing what signing means. It does not charge a late fee only because an earlier late fee went unpaid (needs verification).
>
> **Source**: 16 CFR part 444.
>
> **Mechanism**: not enforced.

No federal rule was found on collecting unpaid rent or a utility bill as such, or on repossessing a vehicle in general. None was found that lets the holder of a private student loan garnish wages without a court (needs verification).

## Sale and Transfer of Debt

> **Debts that may not move**
>
> **Rule**: a collector may not sell, transfer for value, or place a debt that it knows or should know was paid, settled, or discharged in bankruptcy (needs verification).
>
> **Source**: 12 CFR 1006.30(b).
>
> **Values**: it may return the debt to its owner, return it to an earlier owner when the contract allows, or move it in a merger or a similar transaction. A discharged debt with an enforceable lien may move when the recipient is told of the discharge.
>
> **Mechanism**: HiveAR Design Decision 24.

> **Debts from identity theft**
>
> **Rule**: no one may sell, transfer for value, or place a debt after an agency has given notice that it came from identity theft (needs verification).
>
> **Source**: 15 U.S.C. 1681c-2 and 1681m(f).
>
> **Values**: a return that the buyer requires because of the theft, a securitization, and a merger are left out. The agency's notice starts the ban, and a consumer's claim alone does not.
>
> **Mechanism**: HiveAR Design Decision 24.

No general federal rule was found on what must go along with a debt, or that requires telling the person about a transfer.

## Records and Recordings

> **Keeping records**
>
> **Rule**: a collector keeps records that show whether it complied, and keeps each call that it chooses to record (needs verification).
>
> **Source**: 12 CFR 1006.100.
>
> **Values**: from the first collection activity on a debt until three years after the last. Three years from the call for a recording.
>
> **Mechanism**: [Wax Design Decision 1](../../wax/WAX-0001-enriched-event-sourcing.md) keeps the record of events, and [Wax Design Decision 13](../../wax/WAX-0013-event-chain-integrity-and-tamper-evidence.md) governs how long personal data is kept.

> **Recording a call**
>
> **Rule**: federal law lets a party to a call record it, or anyone with the consent of one party. It requires no announcement (needs verification).
>
> **Source**: 18 U.S.C. 2511(2)(d).
>
> **Values**: many states require more.
>
> **Mechanism**: not enforced.

> **Other periods**
>
> **Rule**: some records have a federal period of their own (needs verification).
>
> **Source**: 12 CFR 1005.13(b); 45 CFR 164.316(b)(2).
>
> **Values**: two years for a withdrawal authorization and its notices. Six years for the security policies that the health privacy rules require.
>
> **Mechanism**: Wax Design Decision 13.

## Privacy and Data Security

> **Using data that came from a creditor**
>
> **Rule**: one that receives a consumer's financial information from a financial institution in order to collect a debt uses and shares it for that purpose only (needs verification).
>
> **Source**: 15 U.S.C. 6802(c); 12 CFR 1016.11.
>
> **Values**: whether a collector may use it to find the same person for another creditor's debt is an open question for counsel.
>
> **Mechanism**: not enforced. [HiveAR Design Decision 2](../../hivear/HIVE-0002-entity-matching-golden-record-and-locale-aware-identity-resolution.md) lets an agency keep the records of clients apart.

> **Privacy notices**
>
> **Rule**: a debt buyer gives a privacy notice to a person whose financial account it bought, once it has found the person and begun to collect. An agency that acts for a creditor owes none on that account (needs verification).
>
> **Source**: 12 CFR 1016.3(e), 1016.4, and 1016.5.
>
> **Mechanism**: HiveAR Design Decision 22.

> **A security program**
>
> **Rule**: a financial institution that the Federal Trade Commission oversees, and the rule names collection agencies, keeps a written security program. It includes access limited to what each user needs, encryption, more than one factor to sign in, a log of what users do, and disposal of customer information that is no longer needed (needs verification).
>
> **Source**: 15 U.S.C. 6801(b); 16 CFR part 314.
>
> **Values**: disposal within two years after the last use, unless the information is needed for business or by law. A firm that holds information on fewer than 5,000 consumers is excused from some of the written parts.
>
> **Mechanism**: not enforced by this pack. Several decisions supply parts of it, such as Wax Design Decisions 13, [14](../../wax/WAX-0014-encryption-and-data-protection.md), and [18](../../wax/WAX-0018-access-control.md).

> **Telling the Federal Trade Commission about a breach**
>
> **Rule**: the same institutions report to the Commission when unencrypted information on many consumers is taken without authority (needs verification).
>
> **Source**: 16 CFR 314.4(j).
>
> **Values**: 500 consumers or more, as soon as possible and no later than 30 days after discovery. It requires no notice to the people affected, which state laws do.
>
> **Mechanism**: Wax Design Decision 36, once the agency records the discovery.

> **Health information**
>
> **Rule**: an agency that collects for a health care provider works under a written contract with it, uses only the least information that the work needs, and tells the provider about a breach (needs verification).
>
> **Source**: 45 CFR 164.410, 164.501, 164.502, and 164.504(e).
>
> **Values**: 60 calendar days after discovery at the latest. Changes to these rules take effect on January 19, 2027, and must be followed by July 19, 2027.
>
> **Mechanism**: Wax Design Decision 36, for the notice of a breach. The rest is not enforced.

> **Getting information by a false statement**
>
> **Rule**: no one gets a customer's information from a financial institution by a false statement, or asks another person to (needs verification).
>
> **Source**: 15 U.S.C. 6821.
>
> **Values**: for a consumer debt or a commercial one.
>
> **Mechanism**: not enforced.

> **Throwing away a consumer report**
>
> **Rule**: anyone who holds a consumer report, or a record drawn from one, for business disposes of it so that no one else can read it (needs verification).
>
> **Source**: 16 CFR part 682.
>
> **Mechanism**: not enforced.

## States and Territories

The states, the District of Columbia, and the territories have rules of their own, and so do some of the places inside them. The federal pack marks each one, and each one's own pack speaks for the places inside it, as [Wax Design Decision 8](../../wax/WAX-0008-extensibility-construct-nomenclature.md) describes. New York has its own pack, in United States Module Design Decision [7](MOD-US-0007-new-york.md), with New York City in Decision [8](MOD-US-0008-new-york-city.md). Every other state and the District of Columbia have licensing values alone, and the five territories have none. All of these packs are partial, so none of them covers its place yet.

## Status of the Content

> **Read by**: the Foundation, 2026-12-30.
>
> **Verified by**: not yet verified.
>
> **Pending changes**: the list below.

- **January 19, 2027**: changes to the health privacy rules take effect, and they must be followed by July 19, 2027.
- **March 1, 2027**: changes to the mortgage servicing rules take effect, and they must be followed by December 13, 2027.
- **Early 2027**: the interest rate on debts to federal agencies is set again.
- **July 1, 2027**: the rules on bringing a federal student loan out of default change.
- **No date**: garnishment for defaulted federal student loans was reported as paused, and nothing says when it resumes.
- **Not enacted**: H.R. 10018 and S. 2454 would limit threats against servicemembers who owe a debt.
- **Under review**: the Consumer Financial Protection Bureau asked in August 2025 whether to supervise fewer collectors, and it has proposed nothing since.

These questions stay open for someone with compliance standing. Each could change a value.

- Whether proof of the debt may be sent after a request to stop.
- How the 14 days before the first credit report are counted.
- Whether the interest cap during military service binds a buyer or a collector.
- Whether notice of a bankruptcy to the client counts as notice to the agency.
- Whether consent to electronic notices, or to recurring withdrawals, passes to a new collector.
- Whether data received for one creditor's debt may be used on another's.

## Implementation Phasing

**HiveAR v1 (MVP):** The values that a mechanism already reads are applied at setup, flagged until verified: the validation notice with its period, the required statements, the holds for disputes, bankruptcy, and identity theft, the contact and wait before the first credit report, and the deadlines that count calendar days. The rules marked not enforced are listed for the agency to follow by hand.

**HiveAR v2:** The pack with its findings, once the pack pipeline of Wax Design Decision 8 arrives, and the deadlines that count business days.

**HiveAR v3+:** The rules that are still marked not enforced, where a mechanism can be built for them, and the particular kinds of debt that need a module of their own, such as mortgages and debts to the United States.

**Breaking change risk: LOW.** The content is pack data.

**Confidence: MEDIUM.** The statutes and regulations were read in their own text, and the main values were checked against it a second time. Decisions of the lower courts were not read systematically, several questions are unsettled, and no one with compliance standing has reviewed the values.

## Implications For Contributors

Many rules here are marked not enforced. Most of them forbid a statement or an act that no check can detect, or bind the agency's business as a whole. The rest show what is still missing.

- **Facts about a debt that decide which rules reach it**: the role of the collector, whether the debt was in default when it was obtained, and whether it relates to a consumer financial product or service.
- **Credit reporting**: a correction that is owed once an error is found, and a check that a report leaves out what must not be in it, such as military service.
- **Withdrawals from a bank account**: the authorization, the copy that the person receives, and the notice when the amount varies.
- **The time to sue**: a period that comes from state law, with the events that pause or restart it.
- **The interest cap during military service**: a rate that applies between two dates and reaches back to the first of them.

No code names the country, a period, an amount, or a deadline. Each value belongs to this pack.
