# Changelog

This file and the Git tags version the repository as a container: the front matter schema, the decision families, the validator, the templates, and the tooling. Decisions carry their own versions in front matter and never move the repository version. A new or revised decision is recorded in its own file and in the Git history.

- **Minor bump (0.X.0):** a change contributors feel: a new or changed front matter key, a new decision family, a new validator rule, a template change.
- **Patch bump (0.X.Y):** fixes to the above.

To cite a decision, use its ID and version, for example "WAX-0006 v1.0". To pin the whole record at a moment, use a commit permalink or a dated snapshot tag. A consolidated single-document rendering can be generated from any commit; the repository, not the rendering, is authoritative.

## v0.2.0 (unreleased)

- New decision family MOD-US for the United States layer, the content of HiveAR that depends on United States law or conventions, carried by the Locale Module, Region Pack, Language Pack, Compliance Pack, and Boilerplate Pack constructs of WAX-0008. The validator accepts the MOD-US prefix. The first decision is MOD-US-0001 Itemization Date and Validation Itemization.
- A new Design question issue form asks for one decision that a person who does the work can answer in a sitting, and `.github/labels.yml` holds every label the repository uses, including one area label per territory and labels for line of business, who can answer, effort, topic, and progress. Four territories join the onboarding list: Client management; Collector operations and performance; Skip tracing and demographics; and Debt buying and portfolios. The validator checks the territory list in six places, including the new form and the area labels, and checks the shape of the label file.
- START-HERE.md gains a path for answering open design questions with an AI assistant, and email to contribute@openarcollective.org replaces Discord as the route for anyone who would rather not use GitHub.
- The Questions index workflow keeps a one-line-per-question index of the open design questions on the `questions-index` branch and labels a question `has-answer` when an answer block is posted. `scripts/seed_design_questions.py` opens design questions from Markdown drafts.
- `templates/jurisdiction-decision.md` is a fill-in template for a decision that states the rules of one state, province, or local place, with one finding for each subject on the list of HIVE-0013.
- The validator accepts a minor version bump when the Decision section of a proposal at 0.x changes, because a proposal reaches 1.0 only when it is accepted.

## v0.1.0 (2026-08-30)

- Initial public release: 52 decisions, each in its own file with front matter, a stable ID (SHARED, WAX, HIVE, MOD-PURCHASE, MOD-UNSECURED), and its own version.
- INDEX.md, PRINCIPLES.md, OPEN-QUESTIONS.md, START-HERE.md, CONTRIBUTING.md, GOVERNANCE.md, AGENTS.md, the contributor onboarding skill, issue and pull request templates, continuous integration validation, and licensing.
