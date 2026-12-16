# AI instructions for Introduction to Business Law

<!-- availabooks:start (Author Tools keeps this part current; write your own rules outside it) -->
## How to work on this book (any AI assistant)

This is an Availabooks book. The house rules for writing it are in
`.claude/skills/availabooks/SKILL.md`, with the full formats in
`.claude/skills/availabooks/references/`. **Read `SKILL.md` before changing
anything, and the reference file for whatever you're about to write.** This applies
to every assistant, not only Claude.

In short: work on your own branch and push it; the author previews, stages and
publishes it in Author Tools (https://author.availabooks.org). Don't edit the `site`,
`published` or `audio` branches, `.claude/skills/availabooks/` or `.github/workflows/`, and don't merge into
`manuscript`, unless the author asks. Where this file and the skill disagree, this
file wins for this book.
<!-- availabooks:end -->

This file is for AI assistants working on this book only. The platform's general rules for writing chapters are in `tools/system-files/authoring-chapters.md` in the monorepo (also published at https://availabooks-system.pages.dev/authoring-chapters.md), and they apply here too. Where this file and that one disagree, this file wins for this book.

This file and `CLAUDE.md` are not published. The build reads only `chapters/`, `assessments/` and `images/`.

## About this book

<!-- Who the book is for, what it covers, and its tone. -->

An introductory business law textbook.

Teaching chapters open with a Learning Objectives box (a `.learning` div wrapping a numbered `.objectives` list). Reference chapters, such as a quick reference, don't.

Every teaching chapter has one `.interview` practice block (an EPIC-style interview) placed right after its Featured Case and built on that case. Chapter 6's `#napkin-deal` (*Lucy v. Zehmer*) is the model. The interviewee is always fictional, the learner plays a role a business student could plausibly hold (intern, analyst, claims trainee, clinic volunteer and so on), and the learner roles vary from chapter to chapter. Interview ids in use: `founders-dividend`, `out-of-state-lawsuit`, `commerce-clause-farm`, `document-retention`, `store-fall-claim`, `napkin-deal`, `installment-contract`, `late-oven-repair`, `terms-in-the-box`, `driver-detour`, `screened-out-applicant`, `cofounder-opportunity`, `parody-fair-use`, `platform-lockout`. Each interview's full block lives in `interviews/<id>.md`, which is published to its own page on EPIC; the chapter keeps only an empty `::: {.interview #<id>}` block that links to it. Don't rename the ids, because saved debriefs and the EPIC page addresses are keyed by them.

## Conventions

<!-- Rules for this book: terminology, chapter structure, recurring examples, files to treat as reference, and things never to do. -->

## Linking to cases

Whenever a chapter introduces a court case, link the case name to the full text of the opinion in a free online repository. Students should be able to read the court's actual words, not just our summary.

- Link the first mention of the case in each chapter, including in a Featured Case heading's body text, a sidebar or an end-of-chapter question if that is where the case first appears. Later mentions in the same chapter don't need a link.
- Keep the case name in italics inside the link: `[*Lucy v. Zehmer*](https://...)`.
- Use a free, stable source that students can open without a login or paywall. In order of preference:
  1. [CourtListener](https://www.courtlistener.com/) for most federal and state opinions.
  2. [Justia](https://law.justia.com/cases/) for U.S. Supreme Court and many state cases.
  3. [Cornell's Legal Information Institute](https://www.law.cornell.edu/) for U.S. Supreme Court opinions.
  4. An official court website, if it hosts the opinion.
- Don't link to Westlaw, LexisNexis or other paid databases, or to a summary, blog post or news article in place of the opinion.
- Open the link and confirm it goes to the right case (matching name, court and year) before adding it. Never write a URL from memory or guess at one. If you can't find a reliable copy of the opinion, leave the name unlinked and tell the author.

## How to treat AI in the book

Treat artificial intelligence (AI) as two things at once: a technology that is changing how businesses work, and a major new category of legal risk. It is not a futuristic topic. It is already reshaping corporate governance, contracts, intellectual property and tort liability.

Don't confine AI to one chapter. Work it into the core chapters as a recurring theme, usually as a "Tech Focus" sidebar where the chapter's topic meets AI.

AI law is changing fast. Describe the state of the law as of the time of writing, say when a question is still unsettled or in litigation, and verify any case, ruling, statute or regulation before citing it. Don't present ongoing disputes as resolved.

### Topics to cover, by chapter area

**Intellectual property.** Currently the most active area of AI litigation.

- Copyrightability of AI output: the current consensus (for example, U.S. Copyright Office guidance) is that a work created solely by AI, without human authorship, can't be copyrighted.
- Training data disputes: the ongoing lawsuits over whether using copyrighted material to train large language models (LLMs) is fair use or infringement.
- Patents: whether an AI can be named as an inventor. Courts have generally said no; inventors must be natural persons.

**Contracts.** AI is changing both how contracts are written and what they regulate.

- Smart contracts and automation: how offer, acceptance and consideration apply to automated or algorithmic agreements.
- AI-generated contracts: the risks when a business uses AI to draft contracts without legal review, such as missing clauses a particular jurisdiction requires.
- Vendor liability: who is responsible when a commercial AI tool fails or breaches a service level agreement (SLA).

**Torts and product liability.** When AI causes real-world harm, who pays?

- The "black box" problem: how negligence standards apply when it's hard to prove why an AI made a harmful decision.
- Product or service: whether an AI system should be classed as a product (strict liability) or a service (negligence).

**Employment and agency.**

- Algorithmic bias: the risk under Title VII and other anti-discrimination laws when an AI hiring tool screens out members of protected classes, even unintentionally.
- AI as an agent: whether an AI tool can bind a company to a deal, and how actual and apparent authority apply to autonomous software.

**Corporate governance and ethics.**

- Fiduciary duties: whether directors' duty of care includes overseeing and understanding the AI risks their company takes on.
- Compliance: AI-specific regulation businesses must navigate, such as the EU AI Act and changing FTC guidance in the United States.

### Teaching students to use AI for legal questions

Use "Should a business use AI for legal advice?" as a practical case study. The book's position: it's reasonable to use an AI tool for an initial, high-level overview of a business law question, but never to rely on it for definitive legal advice. AI is a good first-draft and brainstorming partner, but it lacks a lawyer's judgment about context, current knowledge of the law in a given jurisdiction, and professional accountability.

Frame the topic as capabilities versus limitations. A comparison along these lines works well:

| Aspect | AI tools (LLMs) | Human attorneys |
|---|---|---|
| Best used for | Preliminary research, summarizing long documents, drafting templates, brainstorming | Strategy, risk analysis in context, negotiation, representation in court |
| Speed and cost | Instant, with near-zero marginal cost | Slower, with high hourly rates |
| Accuracy risk | Can "hallucinate" (invent cases and citations) and rely on outdated training data | Bound by professional standards; malpractice liability gives clients recourse for errors |
| Privilege and privacy | Putting information into a public AI tool can waive attorney-client privilege and expose trade secrets | Bound by duties of confidentiality and by attorney-client privilege |

Give students and managers these rules for using an AI tool to get a handle on a legal issue:

1. **Never input proprietary data.** Don't upload unreleased contracts, trade secrets or sensitive employee information to a public AI tool.
2. **Verify every citation.** AI tools have fabricated entire cases. Check every statute and case against a reliable source such as Westlaw, LexisNexis or an official government site.
3. **Use it for framing, not deciding.** Use AI to work out what to ask a lawyer, not to settle the legal strategy.
