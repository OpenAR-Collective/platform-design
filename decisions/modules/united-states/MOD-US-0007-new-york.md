---
id: MOD-US-0007
title: "New York"
status: Proposed
version: 0.2
area: module:united-states
date: 2026-12-30
supersedes: none
license: CC-BY-4.0
---

# United States Module Design Decision 7: New York

## Decision

The Compliance Pack compliance.us.ny will carry the rules of the State of New York on the subjects below, as read on 2026-12-29. The pack is partial for consumer debts and partial for commercial debts, because the search of the state's counties, cities, towns, and villages for rules of their own is not finished. Every other subject has a finding. Every value is a research finding that needs verification by someone with compliance standing, is educational reference material, and is not legal advice.

## Where This Decision Sits

The state's pack is a child of the federal pack, compliance.us, and under [Wax Design Decision 35](../../wax/WAX-0035-compliance-pack-findings-completeness-and-combination.md) an action must satisfy the rules of both. The federal values that this decision compares against are those of United States Module Design Decisions [1](MOD-US-0001-itemization-date-and-validation-itemization.md), [3](MOD-US-0003-federal-contact-times-call-frequency-and-permission.md), [4](MOD-US-0004-federal-payment-allocation-across-debts.md), [5](MOD-US-0005-interest-and-fees.md), and [9](MOD-US-0009-federal-collection-rules.md). The rules of New York City are in [United States Module Design Decision 8](MOD-US-0008-new-york-city.md), and they apply on top of these.

## What the Rules Reach

New York has several laws on collection, and each defines its debts and its people differently. A mechanism that applies these rules has to know the kind of debt, who extended the credit, whether a lawsuit is pending, and whether there is a judgment. The entries below use these short names (needs verification).

> **Part 1**: 23 NYCRR Part 1, a regulation of the Department of Financial Services. It reaches third-party collectors and debt buyers, for debts from credit extended to a natural person for personal, family, or household purposes. It leaves out debt from credit that a seller gave directly to a consumer only to buy from that seller, which the department's published answers say can include medical services, cars, and retail installment contracts. It also leaves out a debt that was not in default when the collector obtained it, court papers, communications in a pending collection lawsuit, and collecting on a money judgment.
>
> **Article 29-H**: General Business Law 600 to 603, a statute. It reaches a natural person's defaulted obligation from credit for personal, family, or household purposes. Section 601 binds the creditor, including one collecting its own debts, an assignee for value, and their agent. A violation of section 601 is a misdemeanor, and the attorney general or a district attorney may sue.
>
> **Consumer credit transaction**: the term that the court rules use for credit extended to an individual primarily for personal, family, or household purposes. It is narrower than a consumer debt. Which rent, tuition, utility, and medical debts are inside it needs verification.
>
> **General laws**: statutes that reach any business and any debt, such as General Business Law 349 and Penal Law 190.50.

Unless an entry says otherwise, a rule was in force when read, reaches the debts and people of its short name, reaches consumer debts only, and is not yet verified.

## Findings

Each row is one subject on the list of HiveAR Design Decision 13, version 1. Every finding is one of: has rules, none found, or not yet researched. The sources are explained below the table.

| Subject | Consumer debts | Commercial debts | Sources read |
| --- | --- | --- | --- |
| Licensing | None found | None found | Article 29-H, Part 1, a pending bill |
| Contact times and places | Has rules, with no fixed hours | None found | Article 29-H, Part 1, telemarketing and penal law |
| Contact frequency | Has rules, with no fixed count | None found | The same |
| Permission and channels | Has rules | Has rules, on recorded-voice calls | Part 1, article 29-H, General Business Law 399-p |
| Requests to stop | None found | None found | Part 1, General Business Law 600 to 604-ff |
| Other people | Has rules | None found | Article 29-H, Part 1 |
| Notices | Has rules | None found | Part 1, General Business Law 601-b, chapter 570 of 2026 |
| Required and forbidden statements | Has rules | Has rules | Article 29-H, General Business Law 349, Penal Law 190.50 |
| Language and accessible formats | Has rules on formats, none found on language | None found | General Business Law 601-b, Part 1 |
| Disputes and proof of the debt | Has rules | None found | Part 1, chapter 570 of 2026 |
| Payment application | Has rules, all narrow | None found | Personal Property Law 410 and 413, Banking Law 719 |
| Interest, fees, and charges | Has rules | Has rules | Court rules, usury and contract statutes |
| Payment plans and settlements | Has rules | None found | Part 1, Public Health Law 2807-k, Public Service Law 37 |
| Old debts | Has rules | Has rules | Court rules, General Obligations Law, Part 1 |
| Credit reporting | Has rules | None found | Public Health Law 4925 to 4927, General Business Law 380-j |
| Lawsuits and judgments | Has rules | Has rules | Court rules |
| Protected circumstances | Has rules | Has rules, on death and military service | General Business Law 604 to 604-gg, Military Law, estate law |
| Particular kinds of debt | Has rules | Has rules, on debts to state agencies and construction contracts | Public health, utility, and finance statutes |
| Sale and transfer of debt | Has rules | Has rules | Judiciary Law 489, commercial code |
| Records and recordings | Has rules | Has rules, on recording calls | Penal Law 250.00 and 250.05, Part 1 |
| Privacy and data security | Has rules | Has rules | General Business Law 899-aa, 899-bb, 399-ddd, and 399-h |
| Local rules | Not yet researched | Not yet researched | See Local Places |

All sources were read on 2026-12-29. The statutes on contact, disputes, recordings, and privacy were read in a republished copy of the state's text dated 2026-12-26. The statutes on money, lawsuits, and protected circumstances were read on the State Senate's site. The regulations were read at the Legal Information Institute, which updates them each quarter. Bills were read in the legislature's official files. Case law was not researched, except where an entry names a case, and a finding of none for commercial debts rests on the laws named here.

**A rule that is widely reported and was not found to be law.** The Department of Financial Services proposed to amend Part 1 in December 2021 and revised the proposal in December 2022. Many published summaries describe its limits on calls and electronic contact as though they were in force. The regulation as read shows only the text of 2014 and 2015, and no adoption was found (needs verification).

## Licensing

No statewide license, registration, or bond for collectors was found, which agrees with [United States Module Design Decision 6](MOD-US-0006-state-collection-licensing.md). Cities may require their own, as Local Places describes. A bill to license consumer debt collectors is under Pending Changes.

## Contact Times and Places

> **Unusual hours**
>
> **Rule**: a creditor or its agent may not contact the debtor, or a member of the debtor's family or household, at such unusual hours, so often, or in such a way as can reasonably be expected to abuse or harass (needs verification).
>
> **Source**: General Business Law 601(6), article 29-H.
>
> **Values**: none. The statute names no hours.
>
> **Mechanism**: [HiveAR Design Decision 10](../../hivear/HIVE-0010-contact-windows-frequency-and-permission.md) has no value to apply. Not enforced.
>
> **Compared with the parent's rule**: in addition, because it reaches creditors collecting their own debts. It names no hours, so the federal window is the only fixed one.

## Contact Frequency

The rule under Contact Times and Places also covers how often a person is contacted, and it states no count. The federal limit is the only fixed one outside New York City. A person who makes a telephone call with intent to harass and with no purpose of legitimate communication commits a crime under Penal Law 240.30, whatever the debt. From November 1, 2027, part of that section extends to texts, email, and other electronic messages (needs verification). Neither gives a pack a value.

## Permission and Channels

> **Written consent for email**
>
> **Rule**: a collector may write to a person by email only after three things: it has mailed the initial disclosures under Notices, the person has given it an email account and affirmed that the employer does not own or furnish it, and the person has consented in writing to email from this collector about a specific debt. Before that, it may email only to ask for the affirmation and the consent (needs verification).
>
> **Source**: 23 NYCRR 1.6, Part 1.
>
> **Values**: permission is required for email. A grant is written, names one debt, and is given to this collector, with the affirmation. An electronic signature counts as writing. A grant given to the creditor or to an earlier collector does not appear to count (needs verification).
>
> **Mechanism**: HiveAR Design Decision 10 for the grant and its evidence, and [HiveAR Design Decision 22](../../hivear/HIVE-0022-required-notices-and-waiting-periods.md) for holding email until the disclosures are mailed.
>
> **Compared with the parent's rule**: stricter. The federal rule accepts other ways to clear an address, and none of them satisfies this rule by itself.

> **No collecting through social media**
>
> **Rule**: a creditor or its agent may not use a social media platform as a means to collect from a debtor (needs verification).
>
> **Source**: General Business Law 601(12), article 29-H, in force since December 2024.
>
> **Values**: the channel is forbidden. A service is not a social media platform merely because it offers email or direct messages.
>
> **Mechanism**: HiveAR Design Decision 10, as a forbidden channel.
>
> **Compared with the parent's rule**: stricter. The federal rule forbids what others can see, and this rule has no exception for a private message.

> **Recorded-voice calls**
>
> **Rule**: a call placed by a device that dials stored numbers and plays a recorded message says at the start what the call is about and for whom it is made, says at the end that party's address and telephone number, and disconnects when either side hangs up. The statements are required only where no other law prohibits them (needs verification).
>
> **Source**: General Business Law 399-p, a statute.
>
> **Debts and people it reaches**: any person using such a device, for consumer and commercial debts. Whether it reaches collection calls at all is unsettled and needs verification.
>
> **Mechanism**: [HiveAR Design Decision 23](../../hivear/HIVE-0023-required-wording.md), for the statements at the start and the end. Disconnecting the call is not enforced.
>
> **Compared with the parent's rule**: in addition. Saying what the call is about can disclose a debt to someone else, which federal law may forbid.

No state rule was found that requires permission for texts, letters, visits, or calls dialed by hand.

## Requests to Stop

No general state rule was found, so the federal rule stands alone. Three other events stop collection under state law: a request for proof, a claim of identity theft, and a claim of coerced debt. Each is under its own subject.

## Other People

> **The employer**
>
> **Rule**: a creditor or its agent may not tell the debtor's employer about a debt, or threaten to, before final judgment. Carrying out a wage assignment that the debtor agreed to is allowed (needs verification).
>
> **Source**: General Business Law 601(4), article 29-H.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition. It reaches creditors and forbids the threat as well.

> **Family members**
>
> **Rule**: a creditor or a collection agency may not misrepresent that a person must pay a family member's debt (needs verification).
>
> **Source**: General Business Law 601-a, a statute with civil penalties.
>
> **Mechanism**: not enforced. Who owes a debt is recorded under [HiveAR Design Decision 1](../../hivear/HIVE-0001-entity-data-model-person-business-and-entity-relationships.md).
>
> **Compared with the parent's rule**: in addition, mainly because it reaches creditors.

## Notices

> **The initial disclosures**
>
> **Rule**: within five days after the first communication, unless the first communication carried it or the debt is paid, a collector gives a clear written notice of what collectors are forbidden to do and of the income that a judgment may not reach (needs verification).
>
> **Source**: 23 NYCRR 1.2(a), Part 1.
>
> **Values**: five days. The first part says that debt collectors, in accordance with the Fair Debt Collection Practices Act, 15 U.S.C. section 1692 et seq., are prohibited from engaging in abusive, deceptive, and unfair debt collection efforts, including but not limited to the use or threat of violence, the use of obscene or profane language, and repeated phone calls made with the intent to annoy, abuse, or harass. The second part is the statement below.
>
> **Mechanism**: HiveAR Design Decision 22, for sending the notice on time, and HiveAR Design Decision 23, for its wording.
>
> **Compared with the parent's rule**: in addition, on the same five days as the federal validation notice.

The regulation requires this statement here and in the confirmation of a payment plan or settlement.

> If a creditor or debt collector receives a money judgment against you in court, state and federal laws may prevent the following types of income from being taken to pay the debt:
>
> 1. Supplemental security income, (SSI);
> 2. Social security;
> 3. Public assistance (welfare);
> 4. Spousal support, maintenance (alimony) or child support;
> 5. Unemployment benefits;
> 6. Disability benefits;
> 7. Workers' compensation benefits;
> 8. Public or private pensions;
> 9. Veterans' benefits;
> 10. Federal student loans, federal student grants, and federal work study funds; and
> 11. Ninety percent of your wages or salary earned in the last sixty days.

> **The itemization of a charged-off debt**
>
> **Rule**: within the same five days, for a debt that the original creditor charged off, the collector also gives the original creditor's name and an itemized accounting (needs verification).
>
> **Source**: 23 NYCRR 1.2(b), Part 1.
>
> **Values**: four amounts: the total due at charge-off, the interest added since, the other charges and fees added since, and the payments made since.
>
> **Mechanism**: [HiveAR Design Decision 5](../../hivear/HIVE-0005-debt-structure-and-balance-composition.md) for the amounts, and HiveAR Design Decision 22 for sending the notice on time.
>
> **Compared with the parent's rule**: in addition. The federal itemization may start from any of five dates, and this one always starts at charge-off, so using the charge-off date lets one itemization serve both.

> **Private education loans, from June 2027**
>
> **Rule**: in its first collection communication or within five days after it, and again on request, a creditor or collector gives a borrower or cosigner the owner's name, the original creditor's name and account number, the amount owed at default or the amount that would bring the loan current, every transaction, the whole contract, and a statement of the right to ask for everything the creditor holds (needs verification).
>
> **Source**: General Business Law 1205, added by chapter 570 of 2026.
>
> **Effective**: the 180th day after December 19, 2026, which is about June 17, 2027 (needs verification).
>
> **Mechanism**: HiveAR Design Decision 22, for the notice and its deadline. A person gathers the contract and the list of transactions.
>
> **Compared with the parent's rule**: stricter, because none of it waits for a dispute.

## Required and Forbidden Statements

> **What a creditor may not say or do**
>
> **Rule**: a creditor or its agent may not pose as law enforcement or a state agency; claim a fee or cost that it knows is not justly due; give out credit information that it knows or should know is false; report a debt that it knows is disputed without saying so; threaten an action that it does not take in the usual course of business; claim a right that it knows or should know does not exist; or send anything that looks like court papers or falsely appears to come from a government or a lawyer (needs verification).
>
> **Source**: General Business Law 601(1) to (3), (5), and (7) to (9), article 29-H.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: similar in substance, and in addition because it reaches creditors collecting their own debts.

> **Papers that imitate a court's**
>
> **Rule**: no one may send a document that imitates a summons, a complaint, a court order, or a government form in order to enforce a claim for money or property (needs verification).
>
> **Source**: Penal Law 190.50, a statute.
>
> **Debts and people it reaches**: any person and any claim, consumer or commercial.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition, and it reaches commercial debts.

> **Unfair, deceptive, or abusive acts**
>
> **Rule**: unfair, deceptive, and abusive acts in any business are unlawful. The attorney general enforces all three, and a private person may sue only over a deceptive one (needs verification).
>
> **Source**: General Business Law 349, a statute. The words unfair and abusive were added with effect from February 17, 2026.
>
> **Debts and people it reaches**: any business. Whether the attorney general's power now protects commercial debtors needs verification.
>
> **Mechanism**: not enforced. The rule is a standard and gives a pack no value.
>
> **Compared with the parent's rule**: in addition.

## Language and Accessible Formats

> **The offer of another format**
>
> **Rule**: each initial communication tells the debtor clearly that communications are available in another format that can reasonably be provided, such as large print, Braille, or audio, and gives a business telephone number to ask for one. The sender chooses the formats it offers (needs verification).
>
> **Source**: General Business Law 601-b, a statute.
>
> **Debts and people it reaches**: creditors, debt buyers, and collectors, for consumer debts, including debts that Part 1 leaves out. Whether it applies to a first contact by telephone needs verification.
>
> **Mechanism**: [HiveAR Design Decision 17](../../hivear/HIVE-0017-contact-language-and-accessible-formats.md) records the format that a person asks for. HiveAR Design Decision 23 puts the statement in the first communication.
>
> **Compared with the parent's rule**: in addition.

No state rule was found that requires a collector to ask about, record, or use a language.

## Disputes and Proof of the Debt

> **Proof of a charged-off debt**
>
> **Rule**: when a person disputes a charged-off debt, by speaking or in writing, the collector tells the person how to ask for proof, or treats the dispute as the request. Once proof is requested, the collector provides it in writing and stops collecting until it does. It does so once while it has the debt (needs verification).
>
> **Source**: 23 NYCRR 1.4, Part 1.
>
> **Values**: instructions within 14 days of a spoken dispute, with an effort to explain them in the same conversation, or within 21 days of receiving a written one. Proof within 60 days of the request. There is no limit on how long after the first notice a person may dispute. The proof consists of the signed contract or application, or a document given to the person while the account was active when there is none; the charge-off statement; the complete chain of title with the date of each transfer; and the records of any earlier settlement. For revolving credit, the most recent statement that shows a purchase, a payment, or a balance transfer stands in for the contract.
>
> **Mechanism**: [HiveAR Design Decision 12](../../hivear/HIVE-0012-disputes.md) records the dispute, and [Debt Purchase Module Design Decision 1](../debt-purchase/MOD-PURCHASE-0001-chain-of-title-and-ownership-transitions.md) holds the chain of title. [HiveAR Design Decision 21](../../hivear/HIVE-0021-debt-holds-and-the-action-check.md) stops collection until the proof is sent, and [Wax Design Decision 36](../../wax/WAX-0036-deadlines.md) keeps the deadlines.
>
> **Compared with the parent's rule**: stricter in what must be shown, in accepting a spoken dispute, and in having no 30-day limit. The federal stop begins with a written dispute, and this one begins with a request for proof, so both apply. The department's published answers say that collection may resume once late proof is given, and that being late is still a violation.

> **Private education loans, from June 2027**
>
> **Rule**: a creditor or collector may not try to collect a private education loan at all unless it holds a list of 17 items, and it sends any of them to the borrower or cosigner on request (needs verification).
>
> **Source**: General Business Law 1206, added by chapter 570 of 2026.
>
> **Effective**: about June 17, 2027, as under Notices.
>
> **Values**: 15 days to answer a request. The items include the full contract, every transaction, the itemized interest and fees, every collection letter since the loan began, a log of collection attempts and copies of settlement offers for the last 12 months, and an unbroken chain of assignments.
>
> **Mechanism**: HiveAR Design Decision 21, for a hold that ends when the list of items is complete, and Wax Design Decision 36, for the time to answer a request.
>
> **Compared with the parent's rule**: stricter. It is a condition on starting and does not wait for a dispute.

## Payment Application

No general state rule was found on how a payment is divided. Three narrow ones were.

> **Narrow rules on applying payments**
>
> **Rule**: when a later purchase is added to a retail installment contract for goods with the same seller, later payments are divided among the purchases by their original cash prices. When a store card buyer raises a claim about a purchase, payments are treated as covering service charges first and then other charges in the order they were entered, to measure how much is still owed. A student loan servicer may not misapply a payment (needs verification).
>
> **Source**: Personal Property Law 410(3) and 413, and Banking Law 719(3), statutes.
>
> **Mechanism**: [HiveAR Design Decision 7](../../hivear/HIVE-0007-payment-application-and-waterfall.md). A division by original cash price is not enforced.
>
> **Compared with the parent's rule**: in addition. The first can conflict with the federal rule when the person directs the payment differently.

## Interest, Fees, and Charges

> **Interest on judgments and accrued claims**
>
> **Rule**: interest is 2 percent a year on a judgment or an accrued claim in an action on a consumer debt with a natural person as the defendant, and 9 percent a year otherwise, unless another statute sets a rate. In an action for breach of contract, interest also runs from the earliest date on which the claim existed (needs verification).
>
> **Source**: Civil Practice Law and Rules 5001, 5003, and 5004, statutes. The 2 percent rate took effect on April 30, 2022 and also applies to what was unpaid then on older judgments.
>
> **Debts and people it reaches**: consumer and commercial. The consumer rate reaches any natural person's personal, family, or household debt, whether or not credit was extended.
>
> **Values**: 2 percent and 9 percent.
>
> **Mechanism**: HiveAR Design Decision 5, for the interest setting and its rate.
>
> **Compared with the parent's rule**: in addition. A federal court rejected a challenge to the consumer rate in September 2025, and whether that ruling was appealed was not confirmed.

> **Usury**
>
> **Rule**: a loan to a person may not carry more than 16 percent a year, and charging more than 25 percent without authority is a crime. A corporation may raise only the 25 percent limit. Loans of $250,000 or more are free of the first limit, except loans secured by a one- or two-family home, and loans of $2,500,000 or more are free of both (needs verification).
>
> **Source**: General Obligations Law 5-501, 5-511, and 5-521, Banking Law 14-a, and Penal Law 190.40, statutes.
>
> **Debts and people it reaches**: loans, consumer and commercial. Federal law may displace the limit for a loan made by a bank.
>
> **Mechanism**: HiveAR Design Decision 5, as a cap on a rate.
>
> **Compared with the parent's rule**: in addition.

> **Fees by kind of contract**
>
> **Rule**: no one may knowingly claim a collection fee, a lawyer's fee, or a court cost that is not justly due. Some contracts have limits of their own, listed under Values. When a consumer contract gives the creditor its legal fees, the consumer who wins has the same right (needs verification).
>
> **Source**: General Business Law 601(2); Personal Property Law 302(7), 402(6) and (6-a), and 413(5); General Obligations Law 5-327 and 5-328; and Real Property Law 234 and 238-a, statutes.
>
> **Values**:
>
> - Motor vehicle installment contracts: a late charge only after 10 days in default, and a lawyer's fee of at most 15 percent of the amount due.
> - Other installment contracts for goods: one late charge for each payment after 10 days, and no lawyer's fee.
> - Store card agreements: a lawyer's fee of at most 20 percent of the amount due, and no other collection charge.
> - A returned check: $20 at most, for consumer and commercial debts. Rent has its own rule: the actual cost or $20, whichever is greater, and only when the lease provides for it.
> - Late rent: nothing until five days late, then $50 or 5 percent of the monthly rent, whichever is less. Some cooperatives may charge more.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: stricter, because these limit what an agreement could otherwise authorize.

> **Charges for a way of paying**
>
> **Rule**: a business may not charge a consumer extra for paying by mail or for a paper statement. A seller that adds a surcharge for a credit card posts the full card price and adds no more than the card company charges it (needs verification).
>
> **Source**: General Business Law 399-zzz and 518, statutes.
>
> **Debts and people it reaches**: the first reaches consumers. The second reaches any seller in a sales transaction, and whether it reaches a payment on an existing debt needs verification.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition. No state law was found that authorizes a collector to charge for a way of paying.

> **Late charges on residential gas and electricity**
>
> **Rule**: a late charge has a limit, none is allowed while a complaint about the bill is pending, and no other charge for late payment or collection may be added (needs verification).
>
> **Source**: Public Service Law 42, a statute.
>
> **Values**: 1.5 percent a month on the unpaid balance.
>
> **Mechanism**: HiveAR Design Decision 5 for the rate. The rest is not enforced.
>
> **Compared with the parent's rule**: stricter.

## Payment Plans and Settlements

> **Confirmation, accounting, and satisfaction**
>
> **Rule**: a collector confirms a payment plan or a settlement in writing with its material terms and the statement about protected income under Notices. It gives an accounting while payments are being made. When a payment satisfies the debt, it sends a written confirmation that names the original creditor and the account number (needs verification).
>
> **Source**: 23 NYCRR 1.5, Part 1.
>
> **Values**: 5 business days after the agreement for the confirmation, at least once a quarter for the accounting, and 20 business days after the payment for the satisfaction.
>
> **Mechanism**: HiveAR Design Decision 22, for the confirmations and their deadlines, and HiveAR Design Decision 23, for the statement about protected income. The quarterly accounting is not enforced.
>
> **Compared with the parent's rule**: in addition.

> **Hospital installment plans**
>
> **Rule**: a payment plan under a hospital's financial aid policy has a limit on the monthly payment and on interest, and may not raise the rate after a missed payment (needs verification).
>
> **Source**: Public Health Law 2807-k(9-a)(d), a statute.
>
> **Debts and people it reaches**: general hospitals, and the agencies that collect for them.
>
> **Values**: 5 percent of the patient's gross monthly income, and 2 percent interest.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: stricter.

A utility must also offer a payment agreement before it cuts off residential service, under Public Service Law 37 (needs verification).

## Old Debts

Each row gives the years allowed to start a lawsuit on one kind of debt, as read in the source it names. Every row needs verification.

| Debt | Years | Source |
| --- | --- | --- |
| A consumer credit transaction, with the consumer as the defendant | 3 | Civil Practice Law and Rules 214-i |
| Medical debt, when a hospital or a health care professional sues | 3, from the treatment | Civil Practice Law and Rules 213-d |
| Contracts in general, commercial debts included | 6 | Civil Practice Law and Rules 213(2) |
| A sale of goods | 4, from the breach | Uniform Commercial Code 2-725 |
| A money judgment | 20 | Civil Practice Law and Rules 211(b) |

> **More about the time to sue**
>
> **Rule**: a claim that arose outside the state must also be timely where it arose, unless it arose in favor of a resident of the state. The time does not run for 18 months after the death of the person who owes, or during military service (needs verification).
>
> **Source**: Civil Practice Law and Rules 202 and 210(b), and Military Law 308, statutes.
>
> **Debts and people it reaches**: consumer and commercial.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition. Federal law sets no period and forbids a collector to sue on an expired consumer debt.

> **What restarts the time**
>
> **Rule**: once the time has run on a consumer credit transaction, no payment, promise, or other act restarts it. For other debts, a signed written acknowledgment or promise can, and a payment may under case law that was not read (needs verification).
>
> **Source**: Civil Practice Law and Rules 214-i, in force since April 7, 2022, and General Obligations Law 17-101 and 17-103, statutes.
>
> **Debts and people it reaches**: the first rule reaches consumer credit transactions, and the second reaches every other debt, commercial debts included. How the first applies to a time that ran out before April 2022 needs verification.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: stricter for consumer credit.

> **The notice before a payment on an old debt**
>
> **Rule**: a collector keeps reasonable procedures to work out whether the time to sue has run. When it knows or has reason to know that it may have, it gives a clear notice before it accepts a payment, in the same medium in which it will take the payment (needs verification).
>
> **Source**: 23 NYCRR 1.3, Part 1.
>
> **Values**: the notice makes five points: the collector believes the time may have run, suing would violate federal law, the person may be able to stop a lawsuit by telling the court, the person need not admit or promise to pay, and a payment or an admission may restart the time.
>
> **Mechanism**: HiveAR Design Decision 22, for the notice before a payment, and HiveAR Design Decision 23, for its two texts. Working out whether the time has run is not enforced.
>
> **Compared with the parent's rule**: in addition, because the federal rule requires no notice.

**Two texts are needed.** The regulation's model text says that a payment may restart the time. For a consumer credit transaction, that is no longer so. The department published replacement wording for those debts in a letter of April 7, 2022, which is guidance. The pack holds both texts and chooses by the kind of debt. New York City requires a statement of its own, which United States Module Design Decision 8 describes.

## Credit Reporting

> **Medical debt is not reported**
>
> **Rule**: a hospital, a health care professional, or an ambulance service may not furnish a medical debt to a consumer reporting agency, and must put the same ban in its contract with anyone who collects or buys the debt. Any part of a medical debt that is furnished is void. A reporting agency may not include it (needs verification).
>
> **Source**: Public Health Law 4925 to 4927 and General Business Law 380-j, statutes.
>
> **Values**: no reporting. A card or plan offered specifically for health care counts as medical debt, and an ordinary credit card does not.
>
> **Mechanism**: HiveAR Design Decision 21, for a hold on reporting that rests on the kind of debt.
>
> **Compared with the parent's rule**: stricter. A federal agency said in 2025 that federal law preempts state laws of this kind, courts elsewhere have disagreed with one another, and no case about New York's law was found.

> **How long an item stays**
>
> **Rule**: a reporting agency drops a debt placed for collection or charged off after a number of years, and sooner when it was paid (needs verification).
>
> **Source**: General Business Law 380-j(f), a statute that binds reporting agencies and not collectors.
>
> **Values**: 7 years, or 5 when paid.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: stricter for paid debts, with the same doubt about preemption.

Corrections that a collector must send after identity theft or coerced debt are under Protected Circumstances.

## Lawsuits and Judgments

Court forms, filing formats, and fees belong to the legal module's Boilerplate Pack. These entries hold what a collector must have, show, or do for the debtor.

> **What a collector must be able to show**
>
> **Rule**: a complaint on a consumer credit transaction attaches the contract or, for a revolving account, the charge-off statement. It states the original creditor, the last four digits of the account number, the last payment, an itemized amount, the last statement balance, and every owner with the date of each transfer. A buyer that seeks a default judgment files affidavits from the original creditor, from each later seller, and from its own witness on the chain of title (needs verification).
>
> **Source**: Civil Practice Law and Rules 3016(j) and 3215(f) and (j), statutes, for lawsuits started on or after May 7, 2022.
>
> **Debts and people it reaches**: consumer credit transactions, and any plaintiff. The affidavits also cover medical debt when someone other than the provider sues.
>
> **Mechanism**: Debt Purchase Module Design Decision 1 for the chain, HiveAR Design Decision 5 for the amounts, and HiveAR Design Decision 21 for a hold on suing until the papers are on record.
>
> **Compared with the parent's rule**: in addition.

> **A second mailing before a default judgment**
>
> **Rule**: before a default judgment against a natural person on a contract, the plaintiff mails another copy of the summons in an envelope that does not show that it concerns a debt (needs verification).
>
> **Source**: Civil Practice Law and Rules 3215(g)(3), a statute.
>
> **Debts and people it reaches**: any natural person, so it covers a person sued on a business debt or a guaranty.
>
> **Values**: at least 20 days before the judgment.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition.

> **Confession of judgment**
>
> **Rule**: a confession may be filed only in the county where the defendant lived when it was signed or when it is filed, within three years, and never after the defendant's death. A confession signed before default on a small consumer installment purchase is void (needs verification).
>
> **Source**: Civil Practice Law and Rules 3201 and 3218, statutes.
>
> **Debts and people it reaches**: consumer and commercial.
>
> **Values**: three years. The small purchase is one of $1,500 or less.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition.

> **What a judgment cannot reach**
>
> **Rule**: part of a natural person's wages, bank account, vehicle, and home is protected, whatever kind of debt led to the judgment (needs verification).
>
> **Source**: Civil Practice Law and Rules 5205, 5206, 5222, and 5231, statutes, and the Department of Financial Services' table of April 1, 2024.
>
> **Debts and people it reaches**: natural persons, for consumer and commercial debts.
>
> **Values**: these amounts, most of which the department adjusts next on April 1, 2027.
>
> - Wages: a creditor takes at most 10 percent of gross pay and never more than 25 percent of disposable pay. It takes nothing in a week when disposable pay is at or below 30 times the hourly minimum wage, state or federal, whichever is higher.
> - Any natural person's bank account: 240 times the same hourly minimum wage.
> - A bank account that received certain protected payments by direct deposit in the last 45 days: $3,425.
> - A vehicle: $5,500, or $13,625 when it is equipped for a disability.
> - A home: $204,825, $170,700, or $102,400, by county.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: stricter than the federal limit on wages, and in addition otherwise.

> **Restraining a bank account**
>
> **Rule**: a creditor sends the bank an exemption notice and claim forms with a restraint on a natural person's account. The debtor may claim an exemption, and the creditor that objects must show a reasonable belief that the money is not protected (needs verification).
>
> **Source**: Civil Practice Law and Rules 5222 and 5222-a, statutes.
>
> **Debts and people it reaches**: natural persons, for consumer and commercial debts.
>
> **Values**: two restraints a year on an account, 20 days for the claim, and 8 days for the objection.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition.

> **Satisfaction of a judgment**
>
> **Rule**: a creditor that has been paid signs and files a satisfaction and mails a copy to the debtor (needs verification).
>
> **Source**: Civil Practice Law and Rules 5020, a statute.
>
> **Debts and people it reaches**: every judgment, consumer and commercial.
>
> **Values**: the copy within 10 days of filing. A penalty applies when full satisfaction is not filed within 20 days of full payment.
>
> **Mechanism**: Wax Design Decision 36, for the filing, and HiveAR Design Decision 22, for the copy to the debtor.
>
> **Compared with the parent's rule**: in addition.

A lender must also send a set notice at least 90 days before it sues on a home loan, under Real Property Actions and Proceedings Law 1304, whose full text was not transcribed (needs verification).

## Protected Circumstances

> **Coerced debt**
>
> **Rule**: when a person states that a debt was incurred because someone close to them, a trafficker, or a caregiver threatened, forced, or manipulated them, and gives documents that support it, the creditor stops collecting, tells the credit bureaus that the debt is disputed, reviews the claim, and answers in writing. It resumes only on a good faith finding, and the person may ask it to reconsider. If it stops for good, it has the reporting deleted and, when it collects for another, tells the original creditor (needs verification).
>
> **Source**: General Business Law 604-aa to 604-gg, a statute with private and public remedies.
>
> **Effective**: June 17, 2026, for debts incurred on or after that date.
>
> **Debts and people it reaches**: consumer debts, by any creditor, buyer, or collector. Debts secured by real property are left out, and those secured by personal property are partly left out.
>
> **Values**: 10 business days to stop and to tell the bureaus, 30 business days for the review, and 5 business days to send the answer. The person then has 30 days to ask for reconsideration, and the creditor has 30 days to finish it.
>
> **Contact during and after the review**: the creditor does not contact the person accused, directly or indirectly. It uses only the contact details given with the claim. It gives the claim and those details to no one, a joint account holder included, without written permission.
>
> **Mechanism**: HiveAR Design Decision 10 can hold a refusal and a permission for a contact point. HiveAR Design Decision 21 stops collection, Wax Design Decision 36 keeps the deadlines, HiveAR Design Decision 22 and HiveAR Design Decision 23 supply the notice, and [HiveAR Design Decision 24](../../hivear/HIVE-0024-facts-that-travel-with-a-debt.md) keeps the claim out of what is passed on. Keeping the claim from other people on the same debt is not enforced.
>
> **Compared with the parent's rule**: in addition. No federal rule of this kind is known.

When a person says that a debt is coerced and sends no documents, or too few, the statute requires a written notice with this text.

> UNDER NEW YORK GENERAL BUSINESS LAW 604-BB, YOU HAVE THE RIGHT TO DISPUTE DEBT THAT YOU BELIEVE IS COERCED DEBT. A DEBT IS "COERCED" WHEN IT IS INCURRED IN A CONSUMER'S NAME BECAUSE OF THREATS, INTIMIDATION, OR FORCE BY ANOTHER PERSON.
>
> TO DISPUTE COERCED DEBT, YOU MUST SUBMIT A "NOTICE OF COERCED DEBT" IN WRITING. THE "NOTICE OF COERCED DEBT" MUST INCLUDE TWO DOCUMENTS:
>
> 1 - A SWORN OR NOTARIZED STATEMENT BY YOU, THE ALLEGED DEBTOR, UNDER PENALTY OF PERJURY, STATING THAT A CERTAIN DEBT OR PORTION OF A DEBT BEING COLLECTED IS COERCED DEBT.
>
> 2 - "ADEQUATE DOCUMENTATION OF COERCED DEBT"
>
> TO PROVIDE "ADEQUATE DOCUMENTATION OF COERCED DEBT," YOU ARE REQUIRED TO PROVIDE ONLY ONE OF THE FOLLOWING DOCUMENTS, BUT YOU MAY PROVIDE MORE THAN ONE.
>
> 1 - A POLICE REPORT
>
> 2 - A COPY OF AN OFFICIAL VALID REPORT FILED BY YOU WITH A FEDERAL, STATE OR LOCAL LAW ENFORCEMENT AGENCY
>
> 3 - A COURT ORDER FINDING THAT THE DEBT WAS COERCED
>
> 4 - A NOTARIZED STATEMENT FROM A "QUALIFIED THIRD PARTY" THAT YOU REPORTED THE COERCED DEBT TO.
>
> EXAMPLES OF "QUALIFIED THIRD PARTIES" INCLUDE SOCIAL WORKERS AND ATTORNEYS; DOCTORS, NURSES, AND THERAPISTS; EMPLOYEES FROM GOVERNMENT OR NON-PROFIT AGENCIES THAT WORK WITH SURVIVORS OF VIOLENCE; MEMBERS OF THE CLERGY; AND LAW ENFORCEMENT OFFICERS.
>
> NO MATTER WHICH FORM OF "ADEQUATE DOCUMENTATION OF COERCED DEBT" YOU PROVIDE, IT MUST IDENTIFY THE PARTICULAR DEBT, STATE THAT IT IS COERCED DEBT, AND DESCRIBE THE CIRCUMSTANCES THAT CAUSED THE DEBT TO BE INCURRED.
>
> TO DISPUTE DEBT THAT YOU BELIEVE IS COERCED DEBT, PLEASE SEND THE REQUIRED DOCUMENTS TO (DESIGNATED ADDRESS). AFTER RECEIVING YOUR NOTICE OF COERCED DEBT, WE WILL INVESTIGATE YOUR CLAIM AND RESPOND IN WRITING WITHIN 35 BUSINESS DAYS. FOR MORE INFORMATION, PLEASE CALL (DESIGNATED PHONE NUMBER).

> **Identity theft**
>
> **Rule**: when a creditor receives a police report or a signed federal identity theft report together with the person's written statement, it stops collecting and reviews the claim. It resumes only on a good faith finding that it sends to the person in writing with its basis. A spoken claim is answered by saying that it must be in writing. If the creditor stops for good, it has the adverse reporting deleted and tells the original creditor (needs verification).
>
> **Source**: General Business Law 604 to 604-b, statutes.
>
> **Debts and people it reaches**: consumer debts, by creditors and debt buyers. Whether it binds an agency that does not own the debt needs verification.
>
> **Values**: 5 business days for the deletion and the notice to the original creditor. No deadline is stated for the review.
>
> **Mechanism**: HiveAR Design Decision 21, for the stop, and Wax Design Decision 36, for the deletion and the notice to the original creditor.
>
> **Compared with the parent's rule**: in addition to federal credit reporting law.

> **Death**
>
> **Rule**: a claim against an estate is written and delivered to the person who administers it. After a person who owes a judgment dies, it is enforced only with a court's leave. The misstatements about family members under Other People are also forbidden (needs verification).
>
> **Source**: Surrogate's Court Procedure Act 1802, 1803, and 1811, and Civil Practice Law and Rules 5208, statutes.
>
> **Debts and people it reaches**: a natural person's debts, consumer and commercial.
>
> **Values**: an administrator who pays others in good faith is not liable for a claim first presented more than seven months after appointment.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition.

> **Military service**
>
> **Rule**: interest, fees included, is capped during service on what a person owed before active service, unless a court finds that the service does not affect the ability to pay. Lawsuits and collection on a judgment can be paused, and goods bought on installments before service are repossessed only through a court (needs verification).
>
> **Source**: Military Law 301 to 323-a, statutes.
>
> **Debts and people it reaches**: consumer and commercial debts of a person on federal active duty, or on state active duty that a governor ordered.
>
> **Values**: 6 percent a year.
>
> **Mechanism**: HiveAR Design Decision 5, for the interest rate, and HiveAR Design Decision 21, for a pause in a lawsuit or in collection on a judgment. The rest is not enforced.
>
> **Compared with the parent's rule**: wider in who it covers, because the federal law does not reach all state active duty.

No general rule on hardship was found.

## Particular Kinds of Debt

> **Hospital debt before collection**
>
> **Rule**: a general hospital waits before it sends a debt to collection or sues, gives the patient written notice first, and does neither while a complete application for financial aid is undecided. It does not sue a patient whose income is below a set level, and it does not sell the debt except to a buyer that will cancel it. An agency follows the hospital's aid policy, tells patients how to apply, and needs the hospital's written consent before it sues (needs verification).
>
> **Source**: Public Health Law 2807-k(9) and (9-a), a statute.
>
> **Debts and people it reaches**: every general hospital, and the agencies that collect for it.
>
> **Values**: 180 days after the first bill that follows the service, 30 days of notice before referral, and 400 percent of the federal poverty level.
>
> **Mechanism**: HiveAR Design Decision 21, for the hold while an application is open and the hold on suing without consent, HiveAR Design Decision 22, for the notice before referral, and HiveAR Design Decision 24, for the limit on selling. The income level is not enforced.
>
> **Compared with the parent's rule**: stricter, and it reaches every general hospital.

> **Medical debt after a judgment**
>
> **Rule**: a hospital or a health care professional that wins a judgment on a medical debt may not place a lien on the patient's main home or take wages (needs verification).
>
> **Source**: Civil Practice Law and Rules 5201(b) and 5231(b), statutes.
>
> **Debts and people it reaches**: lawsuits that the provider brought. Whether it protects a patient sued by a buyer needs verification.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: stricter.

> **Bills that a patient does not owe**
>
> **Rule**: a patient is not billed more than the in-network share for an emergency or surprise bill, for a workers' compensation claim, for a sexual assault examination, or for a facility fee without the required notice (needs verification).
>
> **Source**: Financial Services Law 606, Workers' Compensation Law 13-f, and Public Health Law 2805-i and 2830, statutes.
>
> **Debts and people it reaches**: health care providers, and collectors because they may collect only what is owed.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition to the federal law on surprise bills.

> **Private education loans, from June 2027**
>
> **Rule**: a cosigner is released when the borrower dies or when the cosigner becomes totally and permanently disabled, and a loan is accelerated only for a payment default. The rules on the first communication and on the records to hold are under Notices and under Disputes and Proof of the Debt (needs verification).
>
> **Source**: General Business Law 1203 and 1204, added by chapter 570 of 2026.
>
> **Effective**: about June 17, 2027.
>
> **Mechanism**: HiveAR Design Decision 1, for releasing a person from a debt. The rest is not enforced.
>
> **Compared with the parent's rule**: stricter.

> **Debts owed to a state agency**
>
> **Rule**: a state agency may add a collection fee after a time, and none to a student's debt (needs verification).
>
> **Source**: State Finance Law 18, a statute.
>
> **Debts and people it reaches**: people and businesses that owe a state agency, taxes excepted.
>
> **Values**: 90 days, and at most 22 percent of the debt and no more than the estimated cost.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition.

Smaller rules were read for other debts (needs verification). A school may not withhold a transcript because of a debt, under Education Law 640. A residential customer is not liable for some old gas and electric charges, under Public Service Law 41. A creditor gives 10 days of notice before it disables a vehicle remotely to repossess it, under General Business Law 601(10). Late payments under a covered construction contract, a commercial debt, bear interest at 1 percent a month or a higher contract rate, under General Business Law 756-b.

## Sale and Transfer of Debt

> **Buying a debt in order to sue**
>
> **Rule**: a business may not buy or take an assignment of a debt with the intent and for the purpose of suing on it. Large purchases are left out (needs verification).
>
> **Source**: Judiciary Law 489, a statute.
>
> **Debts and people it reaches**: consumer and commercial. How courts apply it to an ordinary debt buyer was not researched.
>
> **Values**: a purchase price of at least $500,000 is left out.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition.

> **Notice of an assignment**
>
> **Rule**: until the person who owes receives a signed notice that the debt was assigned and is to be paid to the new owner, paying the old owner satisfies it. The new owner gives reasonable proof of the assignment when asked (needs verification).
>
> **Source**: Uniform Commercial Code 9-406, a statute.
>
> **Debts and people it reaches**: mostly commercial receivables. Another law can set a different rule for consumers.
>
> **Mechanism**: Debt Purchase Module Design Decision 1, for the record of ownership, and HiveAR Design Decision 22, for the notice.
>
> **Compared with the parent's rule**: in addition.

> **Defenses go with the debt**
>
> **Rule**: a buyer takes a debt subject to the defenses and claims that the person had against the seller. For consumer installment contracts, no clause can change this (needs verification).
>
> **Source**: General Obligations Law 13-105, Uniform Commercial Code 9-404, and Personal Property Law 302 and 403(4), statutes.
>
> **Debts and people it reaches**: consumer and commercial.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition.

No state law was found that lists the documents a seller must hand over when it sells an ordinary consumer debt. The need comes from the rules on proof and on lawsuits above. A finding that a debt was coerced should travel with it, because a new owner that starts collecting faces the claim again.

## Records and Recordings

> **Recording a call**
>
> **Rule**: a call may be recorded with the consent of one of the people on it. Recording without any consent is a crime (needs verification).
>
> **Source**: Penal Law 250.00 and 250.05, statutes.
>
> **Debts and people it reaches**: anyone, whatever the debt.
>
> **Values**: the consent of one party. No announcement is required by these sections.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: the same as the federal rule, which also accepts the consent of one party. A person in another state may be protected by that state's stricter rule.

> **Keeping the records of a request for proof**
>
> **Rule**: a collector keeps the request and everything it sent in answer until the debt is discharged, sold, or transferred (needs verification).
>
> **Source**: 23 NYCRR 1.4(d), Part 1.
>
> **Mechanism**: [Wax Design Decision 13](../../wax/WAX-0013-event-chain-integrity-and-tamper-evidence.md), for how long personal data is kept.
>
> **Compared with the parent's rule**: in addition to the federal period of three years after the last collection activity, so the longer one applies.

A creditor that sends more than 50 information subpoenas a month keeps records of each for five years, under General Business Law 601(11). No general state period for keeping collection records was found. An employer that monitors its employees' calls gives them written notice, under Civil Rights Law 52-c, which is not a duty to debtors (needs verification).

## Privacy and Data Security

These rules protect information about people, whatever kind of debt it relates to, so a guarantor's data in a commercial file is covered.

> **Breach notice**
>
> **Rule**: a business notifies each affected resident of a breach of private information as quickly as possible, and also the attorney general, the Department of State, and the State Police. A business that holds data for someone else notifies the owner (needs verification).
>
> **Source**: General Business Law 899-aa, a statute.
>
> **Values**: 30 days after discovery. The credit bureaus are told as well when more than 5,000 residents are notified. A finding that no notice is needed is written and kept for five years.
>
> **Mechanism**: not enforced.
>
> **Compared with the parent's rule**: in addition. The federal rule tells the Federal Trade Commission, and for health information the provider, and it requires no notice from the collector to the people affected.

> **Safeguards and disposal**
>
> **Rule**: a business that holds a resident's private information keeps reasonable safeguards, in proportion to its size, and destroys records so that they cannot be read (needs verification).
>
> **Source**: General Business Law 899-bb and 399-h, statutes.
>
> **Values**: none.
>
> **Mechanism**: [Wax Design Decision 14](../../wax/WAX-0014-encryption-and-data-protection.md) for the platform's own protections. The agency's program is not enforced.
>
> **Compared with the parent's rule**: in addition. The federal rule asks for a written program with more detail and names collection agencies, and this one reaches any business that holds a resident's private information.

> **Social Security numbers**
>
> **Rule**: a business does not print a Social Security number on what it mails, never shows any part of one on an envelope or a postcard, does not ask for one over an unprotected connection, and limits which employees can see it. A number derived from it, such as its last four digits, is likely covered (needs verification).
>
> **Source**: General Business Law 399-ddd, a statute. It has exceptions, such as for applications and forms.
>
> **Mechanism**: [Wax Design Decision 18](../../wax/WAX-0018-access-control.md) for who can see it. What is mailed is not enforced.
>
> **Compared with the parent's rule**: in addition.

The state's cybersecurity regulation, 23 NYCRR Part 500, does not reach a collector merely because it collects debts, because it binds businesses that the department licenses. Clients such as banks must pass parts of it on by contract (needs verification).

## Local Places

Each row is one place that was checked on 2026-12-29, with its code from the Census Bureau's 2020 files. The mark is one of: has its own pack, checked with nothing to add, or not yet researched. A place stays at not yet researched when its code could not be opened, even where search results showed some of its rules, and none could be marked checked with nothing to add. Every statement in the last column needs verification.

| Place | Code | Mark | What was seen |
| --- | --- | --- | --- |
| New York City | 3651000 | Has its own pack | United States Module Design Decision 8 |
| Buffalo | 3611000 | Not yet researched | A license with a $5,000 bond, which appears to reach commercial debts |
| Yonkers | 3684000 | Not yet researched | A license, and rules on call-back details, confirmations, verification, and old debts, for consumer debts |
| Rockland County | 36087 | Not yet researched | Rules on contact hours and on contacting an employer, for consumer debts |
| Westchester County | 36119 | Not yet researched | A general ban on deceptive collection, and a section titled Collection of debts that was not read |
| Nassau County | 36059 | Not yet researched | A general ban on deceptive collection of consumer debts, read in the county's own code; its regulations were only partly legible |
| Suffolk County | 36103 | Not yet researched | A general ban on deceptive collection of consumer debts |
| Rochester | 3663000 | Not yet researched | A general ban on deceptive collection of consumer debts, and no collector on the city's list of licenses |
| Syracuse | 3673000 | Not yet researched | A general ban that appears to reach consumer debts |
| Albany | 3601000 | Not yet researched | No collector on the city's list of licenses |
| Erie, Monroe, and Albany counties | 36029, 36055, 36001 | Not yet researched | Nothing seen |

The rest of the state's counties, cities, towns, and villages were not checked.

## Status of the Content

> **Read by**: the Foundation, 2026-12-29.
>
> **Verified by**: not yet verified.
>
> **Pending changes**: the list below.

- **Early 2027**: a further change to the private education loan law is possible before it takes effect.
- **April 1, 2027**: the amounts that a judgment cannot reach are adjusted.
- **About June 17, 2027**: the private education loan law takes effect.
- **November 1, 2027**: the crime of harassing by telephone extends to electronic messages.
- **No date**: the law on buy now, pay later loans takes effect 180 days after its regulations are adopted, and they were proposed in July 2026.
- **Not enacted**: a bill to license consumer debt collectors, S4271-A, with a limit of two telephone contacts in seven days, was reported to have passed one house. A new legislature would have to take it up again.
- **Vetoed on December 19, 2026**: a bill, S9760, that would have extended the consumer credit lawsuit rules to every consumer debt.

## Implementation Phasing

**HiveAR v1 (MVP):** The values that a mechanism already reads are applied at setup, flagged until verified: the written consent for email, the forbidden channel, the interest rates and caps, the four amounts of the charge-off itemization, the required statements, the notices, the holds, and the deadlines that count calendar days. The rules marked not enforced are listed for the agency to follow by hand.

**HiveAR v2:** The pack with its findings, once the pack pipeline of [Wax Design Decision 8](../../wax/WAX-0008-extensibility-construct-nomenclature.md) arrives, and the rest of the local places. The deadlines that count business days, and the holds that a complete list ends.

**HiveAR v3+:** The rules that are still marked not enforced, where a mechanism can be built for them.

**Breaking change risk: LOW.** The content is pack data.

**Confidence: MEDIUM.** The statutes and regulations were read in their own text, many of them in republished copies. Case law was not read, several definitions are unsettled, and no one with compliance standing has reviewed the values.

## Implications For Contributors

Some of these rules are still marked not enforced. Many of them forbid a statement or an act that no check can detect, or bind the agency's business as a whole. Others set limits on fees, on payment plans, and on what a judgment can reach, which have no mechanism yet. Three more needs are New York's own.

- **Facts about a debt that decide which rules reach it**: whether credit was extended, whether the seller extended it, whether the debt was charged off, whether a lawsuit is pending, and whether there is a judgment.
- **The time to sue**: a period chosen by the kind of debt, with the events that pause or restart it.
- **A claim that must be kept from another person on the same debt**: a joint account holder may be the person whom a coerced debt claim accuses.

No code names the state, a period, an amount, or a deadline. Each value belongs to this pack.
