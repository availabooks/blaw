---
_$_import: interview
---

::: {.learning}
Learning Objectives

::: {.objectives}
1. Explain the main consumer protection laws governing advertising, sales practices, labeling, credit, and data privacy.
2. Describe the purpose of antitrust law and apply the Sherman Act and Clayton Act to common business practices such as price fixing, monopolization, and mergers.
3. Identify the major federal environmental statutes and the obligations they place on businesses.
4. Outline the basics of international business law, including trade regulation, sovereign immunity, and choosing the law and forum for cross-border contracts.
5. Combine the course's topics to evaluate the overall legal risk of a business decision.
6. Describe the main compliance obligations for businesses that build, sell, or advertise AI tools, including the EU AI Act and FTC enforcement against deceptive AI claims, and identify what is still unsettled.
:::
:::

Most of this book has been about the law between private parties: a buyer and a seller, an employer and an employee, a company and the person its product injured. This last chapter looks at the government as a regulator of the whole marketplace. Some harms are too widespread or too technical for any one person to fight, so Congress and the states have given agencies the job. When a business crosses these lines, the consequences are not just a lawsuit from one customer. They can be fines, injunctions, forced divestitures, and, for the worst conduct, prison.

Regulation also shapes strategy. A company deciding whether to buy a competitor, what to claim in an ad, where to build a plant, or whether to sell an AI product in Europe is making a regulatory decision as much as a business one. [Constitutional and Administrative Law](constitutional-and-administrative-law){.book-link} introduced the agencies and their procedures, and [Criminal Law and Business](criminal-law-and-business){.book-link} covered the criminal side of regulation. This chapter fills in the substance: consumer protection, data privacy, antitrust, environmental law, and doing business across borders.

The book ends with a capstone case in which a growing company faces a product recall, an employee dispute, a supplier's breach, and a regulatory investigation all at once. Working through it draws on every chapter, because real legal problems rarely arrive one subject at a time.

## A Map of the Regulators

Many activities are regulated by more than one agency, and state attorneys general often enforce parallel state laws. This table is a starting map, not a complete list.

| Business activity | Main federal regulator | Key laws |
|---|---|---|
| Advertising and marketing claims | Federal Trade Commission (FTC) | FTC Act § 5 |
| Food, drugs, medical devices | Food and Drug Administration (FDA) | Food, Drug, and Cosmetic Act |
| Consumer product safety | Consumer Product Safety Commission (CPSC) | Consumer Product Safety Act |
| Consumer credit and debt collection | Consumer Financial Protection Bureau (CFPB); FTC | TILA, FCRA, FDCPA |
| Telemarketing, robocalls, texts | Federal Communications Commission (FCC); FTC | TCPA |
| Personal data and security | FTC; sector regulators | FTC Act § 5, HIPAA, COPPA, GLBA |
| Competition and mergers | Justice Department (DOJ) Antitrust Division; FTC | Sherman Act, Clayton Act |
| Air, water, waste, chemicals | Environmental Protection Agency (EPA) | CAA, CWA, RCRA, CERCLA, TSCA, FIFRA |
| Exports and sanctions | Commerce Department; Treasury (OFAC) | Export Administration Regulations; sanctions programs |
| Imports and tariffs | Customs and Border Protection; U.S. Trade Representative | Tariff and trade statutes |
| Foreign bribery | DOJ; SEC | Foreign Corrupt Practices Act |

::: {.tip}
> When a regulatory question comes up, ask: *What activity is this? Which agency owns it? Is there a state version of the same rule?* Skipping the last question misses state attorneys general, who are often the most active enforcers of consumer protection and, increasingly, antitrust law.
:::

## Consumer Protection

### The FTC and Deceptive Advertising

Section 5 of the Federal Trade Commission Act prohibits "unfair or deceptive acts or practices in or affecting commerce."[^1] An ad is **deceptive** if it contains a representation or omission likely to mislead a consumer acting reasonably, and the point is material, meaning likely to affect the decision to buy. The FTC doesn't have to prove that anyone was actually fooled or that the advertiser meant to deceive. Three principles do most of the work:

- **Claims need support before they are made.** An advertiser that says "clinically proven" must have a reasonable basis *when it makes the claim*, not after the FTC calls.
- **The net impression counts.** An ad can deceive even if every sentence is literally true. Fine print can't cure a headline that says the opposite.
- **Puffery is not deception.** Vague boasts ("the world's best coffee") can't be proved or disproved, so they aren't actionable. Specific, measurable claims are.

FTC remedies include cease-and-desist orders, consent orders that typically bind a company for 20 years, consumer refunds, and sometimes **corrective advertising**.

::: {.term}
> **Deceptive advertising** — A representation, omission, or practice that is likely to mislead a reasonable consumer about a material fact, such as a product's performance, price, or safety.
:::

**Bait-and-switch.** A seller that advertises a product at an attractive price with no real intention of selling it, then steers customers to a pricier item, engages in deception. Signs include refusing to show the advertised item, disparaging it, or not stocking a reasonable supply.

### Online and Social Media Advertising

- **Endorsements and influencers.** The FTC's Endorsement Guides require a **clear and conspicuous** disclosure of any "material connection" between an endorser and the brand, such as payment or free products.[^2] "#ad" at the start of a caption is clear. A hashtag buried among twenty others is not.
- **Fake reviews.** The FTC's rule on consumer reviews, effective October 2024, prohibits writing, buying, or selling fake reviews, including reviews by people who don't exist or never used the product and reviews generated by AI. It also bars suppressing negative reviews through threats.[^3] Violations can bring civil penalties.
- **Subscriptions.** Free trials that convert to paid plans require clear disclosure, express consent, and a simple way to cancel.

### Telemarketing and the TCPA

The **Telephone Consumer Protection Act (TCPA)** restricts calls and texts made with automated dialers or prerecorded or artificial voices, and it created the National Do-Not-Call Registry.[^4] Marketing robocalls and texts to cell phones generally need prior express written consent. Because consumers can sue for $500 per violation, or up to $1,500 if willful, one careless text campaign can become a multimillion-dollar class action. The FCC has ruled that AI-generated voices count as "artificial" voices under the statute.

### Labeling, Food and Drugs, and Product Safety

The **Fair Packaging and Labeling Act** requires consumer goods to state what the product is, who made or distributed it, and the net quantity.[^5] The **FDA** regulates food safety and labeling, requires approval before most new drugs and many medical devices are sold, and prohibits **adulterated** and **misbranded** products.[^6] FDA violations can be crimes, and as [Criminal Law and Business](criminal-law-and-business){.book-link} explained, corporate officers can be liable for violations they were in a position to prevent.

The **CPSC** sets safety standards for consumer products, can ban hazardous products, and can order recalls.[^7] A company that obtains information reasonably supporting the conclusion that a product has a defect that could create a substantial hazard must report it to the CPSC, generally within 24 hours. Late reporting is a common source of large civil penalties. A recall doesn't end tort liability for injuries already caused ([Torts and Product Liability](torts-and-product-liability){.book-link}).

### Consumer Credit Protection

- The **Truth in Lending Act (TILA)** requires creditors to disclose the cost of consumer credit, including the **finance charge** and **annual percentage rate (APR)**, in a standard form before the consumer is bound.[^8] It also caps a cardholder's liability for unauthorized credit card charges at $50.
- The **Fair Credit Reporting Act (FCRA)** regulates consumer reporting agencies and users of their reports.[^9] A business that denies credit, insurance, or employment based on a report must tell the consumer, who can dispute errors.
- The **Fair Debt Collection Practices Act (FDCPA)** bars third-party debt collectors from harassing, threatening, or lying to consumers.[^10]
- The **Consumer Financial Protection Bureau (CFPB)**, created in 2010, writes rules under these laws and supervises large banks and many nonbank lenders.[^11] Its budget, staffing, and priorities have been in sharp political and legal dispute since 2025, so check its current status before relying on any CFPB rule or guidance.

::: {.term}
> **Truth in Lending Act (TILA)** — A federal law requiring creditors to disclose the cost of consumer credit, including the finance charge and annual percentage rate, in a standard form before the consumer is committed.
:::

## Data Privacy and Security

The United States has no single comprehensive federal privacy law. It has a patchwork of FTC enforcement, laws for particular sectors, and fast-growing state law. Businesses with European customers also face the EU's broader regime.

**The FTC.** A company that breaks its own privacy promises ("we never share your data") commits a deceptive practice, and one that fails to protect consumer data reasonably can commit an *unfair* practice even if it promised nothing.

**Sector laws.** Several federal laws cover particular kinds of data:[^12]

| Law | What it covers | Main obligations |
|---|---|---|
| HIPAA | Health information held by providers, health plans, and their business associates | Limits on use and disclosure; safeguards; breach notice |
| COPPA | Online collection of data from children under 13 | Verifiable parental consent; parental access and deletion |
| GLBA | Customer data held by financial institutions | Privacy notices; some opt-outs; security program |

Much data falls outside all of them. A fitness app's heart-rate data usually isn't covered by HIPAA, because the app maker isn't a health care provider or health plan.

**State laws.** The **California Consumer Privacy Act (CCPA)**, expanded by the California Privacy Rights Act, gives residents rights to know what personal information a business collects, to delete and correct it, to opt out of its sale or sharing, and to limit the use of sensitive information.[^13] About twenty states now have comprehensive privacy laws. A national business usually builds one program to the strictest standard.

**The GDPR.** The EU's **General Data Protection Regulation** is broader than any U.S. law.[^14] It covers any information about an identifiable person in every industry, requires a **lawful basis** (such as consent or performance of a contract) for each use of personal data, and reaches businesses outside the EU that offer goods or services to people in the EU or monitor their behavior. Fines can reach €20 million or 4 percent of worldwide annual turnover, whichever is higher.

::: {.term}
> **GDPR** — The European Union's General Data Protection Regulation, which governs the processing of personal data about people in the EU, including by businesses located outside it.
:::

**Breach notification.** Every state requires businesses to notify affected residents, and often the attorney general, when certain unencrypted personal information, such as Social Security or account numbers, is acquired without authorization. The GDPR generally requires notice to the regulator within 72 hours. Notice is only the start: a breach can also bring FTC or state enforcement, consumer class actions, and claims against directors who ignored warnings ([Business Organizations](business-organizations){.book-link}).

::: {.term}
> **Data breach** — Unauthorized acquisition of or access to personal information that compromises its security or confidentiality, typically triggering legal duties to notify affected individuals and regulators.
:::

## Antitrust Law

**Antitrust law** protects competition, which produces lower prices, better products, and more innovation. Firms sometimes find it more profitable to stop competing, by agreeing with rivals or by using market power to keep rivals out. The main statutes are the Sherman Act of 1890 and the Clayton Act of 1914, and the FTC Act adds a ban on "unfair methods of competition."

The law protects *competition*, not *competitors*. A firm that drives rivals out of business with a better or cheaper product has done exactly what the law wants. That distinction is the heart of this chapter's interview.

### The Sherman Act

- **Section 1** prohibits every "contract, combination . . . or conspiracy, in restraint of trade." It requires an agreement between two or more separate parties.
- **Section 2** prohibits monopolizing, attempting to monopolize, or conspiring to monopolize any part of trade or commerce. A single firm can violate it.[^15]

Violations are felonies, punishable by fines of up to $100 million for corporations and up to ten years in prison for individuals, although the DOJ prosecutes criminally only "hard-core" cartels such as price fixing, bid rigging, and market allocation. Private parties injured by a violation can recover **treble damages**, three times their losses, plus attorney's fees.[^16]

::: {.term}
> **Sherman Act** — The 1890 federal antitrust statute that prohibits agreements in unreasonable restraint of trade (Section 1) and monopolization and attempted monopolization (Section 2).
:::

### Per Se Rules and the Rule of Reason

Read literally, Section 1 would outlaw every contract. In [*Standard Oil Co. of New Jersey v. United States*](https://www.courtlistener.com/opinion/97416/standard-oil-company-of-new-jersey-appts-v-united-states/) (1911), the Supreme Court upheld the breakup of Standard Oil and held that the Act forbids only *unreasonable* restraints of trade.[^17] Under this **rule of reason**, a court weighs a restraint's harm to competition against its benefits, looking at the market, the firms' power, and the restraint's purpose and effect.

For a few kinds of conduct that are almost always harmful, courts skip that analysis and apply a **per se rule**. In [*United States v. Socony-Vacuum Oil Co.*](https://www.courtlistener.com/opinion/103352/united-states-v-socony-vacuum-oil-co/) (1940), oil companies argued that their program of buying up surplus gasoline to stabilize prices was a reasonable response to ruinous competition. The Court held that price-fixing agreements are illegal per se, whatever the justification and whether or not the prices were reasonable.[^18]

::: {.term}
> **Per se violation** — Conduct, such as horizontal price fixing, that courts treat as illegal without examining its actual effects or justifications.
>
> **Rule of reason** — The general antitrust standard, under which a court weighs a restraint's anticompetitive harms against its procompetitive benefits in the relevant market.
:::

### Horizontal and Vertical Restraints

A **horizontal restraint** is an agreement among competitors at the same level of the market.

- **Price fixing**, including fixing discounts, credit terms, or employee wages, is per se illegal.
- **Market division** ("you take the East, we take the West") is per se illegal.
- **Group boycotts**, agreements among competitors to refuse to deal with someone, can be per se illegal.
- **Information exchanges** about current or future prices are judged under the rule of reason but can also be evidence of a conspiracy.

No written contract is needed; a conspiracy can be proved from conduct and emails. Merely following a competitor's price increase, without agreement, is lawful **conscious parallelism**.

::: {.term}
> **Price fixing** — An agreement among competitors to raise, lower, or stabilize prices or price terms. It is a per se violation of Section 1 of the Sherman Act.
:::

::: {.caution}
> Antitrust trouble often starts at trade shows and in group chats. A salesperson who says to a competitor, "Nobody's going below $40 this quarter, right?" may have started a criminal conspiracy. Train employees to walk away from any conversation with a competitor about prices, customers, bids, or wages, and to report it.
:::

A **vertical restraint** is an agreement between firms at different levels of the distribution chain, such as a manufacturer and its dealers. Most are judged under the rule of reason, because they often help a brand compete against other brands. For almost a century, a manufacturer's agreement with retailers setting a *minimum* resale price was illegal per se. In [*Leegin Creative Leather Products, Inc. v. PSKS, Inc.*](https://www.courtlistener.com/opinion/145701/leegin-creative-leather-products-inc-v-psks-inc/) (2007), a leather-goods maker cut off a store that discounted its products. The Supreme Court overruled the old rule and held that minimum resale price agreements are judged under the rule of reason.[^19] Some states still treat them as illegal under state law.

### Monopolization

Being a monopolist is not illegal. In [*United States v. Grinnell Corp.*](https://www.courtlistener.com/opinion/107254/united-states-v-grinnell-corp/) (1966), the Supreme Court said monopolization has two elements: "(1) the possession of monopoly power in the relevant market and (2) the willful acquisition or maintenance of that power as distinguished from growth or development as a consequence of a superior product, business acumen, or historic accident."[^20]

**Monopoly power** is the power to control prices or exclude competition. Courts usually infer it from a large market share (generally above about two-thirds) protected by **barriers to entry** such as high start-up costs or network effects. Everything depends on the **relevant market**: which products buyers treat as substitutes, and where they can turn for supply. **Exclusionary conduct** harms competition rather than winning it, for example exclusive contracts that lock up distribution or **predatory pricing** below cost with a realistic prospect of recouping the losses. **Attempted monopolization** requires exclusionary conduct, a specific intent to monopolize, and a dangerous probability of success.

::: {.term}
> **Monopolization** — The possession of monopoly power in a relevant market together with its willful acquisition or maintenance through exclusionary conduct, rather than through a superior product, business skill, or historical accident.
:::

### The Clayton Act

The Clayton Act reaches practices whose effect "may be substantially to lessen competition or tend to create a monopoly," catching problems before a monopoly forms.

- **Price discrimination.** Section 2, as amended by the Robinson-Patman Act, bars charging different buyers different prices for goods of like grade and quality where competition may be harmed.[^21] Cost differences and good-faith meeting of a competitor's price are defenses.
- **Exclusive dealing and tying.** Section 3 bars selling goods on condition that the buyer not deal in a competitor's goods (**exclusive dealing**) or that it also buy a different product (**tying**), where competition may be substantially lessened.[^22] Courts have applied a form of per se rule to tying when the seller has market power in the tying product, although the featured case shows why that rule fits software poorly.
- **Mergers.** Section 7 bars acquisitions that may substantially lessen competition.[^23] **Horizontal mergers** between competitors get the closest look. **Vertical mergers** raise concerns if the merged firm could cut rivals off from inputs or customers. Under the **Hart-Scott-Rodino Act**, parties to deals above an annually adjusted threshold must notify the FTC and DOJ and wait, usually 30 days, before closing.[^24] The agencies can demand more information, negotiate divestitures, or sue to block the deal.

::: {.term}
> **Tying arrangement** — A seller's refusal to sell one product (the tying product) unless the buyer also buys a second, separate product (the tied product).
>
> **Merger** — The combination of two companies into one, typically by one acquiring the stock or assets of the other. Mergers that may substantially lessen competition are prohibited by Section 7 of the Clayton Act.
:::

**Enforcement.** The DOJ and FTC share civil enforcement; only the DOJ brings criminal cases. State attorneys general enforce federal law on behalf of their residents and their own antitrust laws, which are often broader.

### Antitrust and Technology Platforms

Digital platforms are often free to users, grow more valuable as more people use them (**network effects**), and often host rivals' products while selling their own. In *United States v. Google LLC*, the federal district court in Washington, D.C., held in August 2024 that Google had unlawfully maintained monopolies in general search services and search text advertising, largely through exclusive contracts paying Apple, Samsung, wireless carriers, and browser makers to make Google the default search engine.[^25] In a September 2025 remedies decision, the court declined to order a sale of the Chrome browser but barred exclusive default contracts and required Google to share certain search data with qualified competitors. As of this writing, Google's appeal and a cross-appeal by the DOJ and states are pending in the D.C. Circuit. The *Google* court relied heavily on this chapter's featured case.

## Featured Case: *United States v. Microsoft Corp.*

**[*United States v. Microsoft Corp.*](https://www.courtlistener.com/opinion/185418/united-states-v-microsoft-corp/), 253 F.3d 34 (D.C. Cir. 2001) (en banc).** In the 1990s, Microsoft's Windows ran on more than 90 percent of Intel-compatible personal computers. Its position was protected by an **applications barrier to entry**: consumers wanted the operating system that ran the most applications, and developers wrote for the operating system most consumers had. Netscape's Navigator browser and Sun's Java technology threatened that barrier. They were **middleware** that could let programs run on any operating system, so users would no longer need Windows in particular.

Microsoft fought back. It licensed Windows to computer makers only if they kept Internet Explorer and didn't feature rival browsers, built Internet Explorer into Windows in ways that made it hard to remove, signed exclusive promotion deals with internet access providers, and worked to undermine Java. The Justice Department and a group of states sued, and the district court found monopoly maintenance, attempted monopolization of the browser market, and unlawful tying, and ordered Microsoft split in two.

The D.C. Circuit, sitting en banc, unanimously affirmed in part and reversed in part:

- **Monopoly maintenance: affirmed.** Microsoft had monopoly power, and many of its practices were exclusionary. The court set out a framework still used today. The plaintiff must show that the conduct harms competition; the monopolist may offer a procompetitive justification; the plaintiff may then rebut it or show that the harm outweighs the benefit. To be exclusionary, the court said, a monopolist's act "must harm the competitive process and thereby harm consumers. In contrast, harm to one or more competitors will not suffice."
- **Attempted monopolization of browsers: reversed,** because no browser market had been properly defined.
- **Tying: vacated and remanded.** Tying involving a software *platform* must be judged under the rule of reason, because integrating new features can benefit consumers in ways courts have little experience assessing.
- **The breakup order: vacated.** The trial judge had given secret interviews to reporters during the case, which created an appearance of bias. The case went to a new judge.

The government then dropped the tying claim and settled. The 2002 consent decree imposed conduct rules instead of a breakup: Microsoft had to let computer makers feature rival software, could not retaliate against companies that supported rivals, and had to share technical interfaces with other developers.[^26]

**Why this case:** It shows monopolization, tying, and the difference between per se rules and the rule of reason in a technology market students understand, and it is the starting point for today's cases against large technology platforms.

**Discussion question:** Compare Microsoft's bundling of a browser with Windows to a current platform practice, such as a default search engine or an app store's payment rules. Is it the same kind of conduct? What facts would you need to decide?

::: {.caution}
> *Microsoft* is often summarized as "Microsoft lost because it was too big" or "because it bundled a free browser." Neither is right. Its monopoly was not the violation, and the court said that adding features to a product often helps consumers. Microsoft lost because specific practices kept rivals from reaching customers and served no legitimate purpose other than protecting the monopoly.
:::

### Practice: Take a Platform Complaint at the Attorney General's Office

The people who call an antitrust enforcer are almost always competitors, and antitrust law protects competition, not competitors. In this exercise your AI assistant plays the founder of a small software company whose app was pushed aside by a dominant platform. You are an intern in a state attorney general's antitrust unit taking the first interview. Your job is to draw out the market facts, separate harm to one company from harm to competition, and explain the law without promising anything.

::: {.interview #platform-lockout interviewee="Marcus Okafor, forty-one, founder and CEO of a 30-person software start-up (a fictional complainant)" learner-role="A business student on a semester internship with a state attorney general's antitrust unit" place="An interview room at the state attorney general's office" date="October 21, 2026"}

::: situation
Marcus Okafor's company, Tallyleaf, makes a note-taking and task app with AI meeting summaries. For three years most of its paying users found it through the Kestrel Store, the app store on Kestrel phones and tablets. In March, Kestrel launched Kestrel Notes+, a built-in app that does much of what Tallyleaf does. A month later Tallyleaf vanished from the store's featured listings and fell far down its search results. In May, Kestrel changed its developer API terms. Tallyleaf's revenue has dropped sharply, and Marcus has laid off four people. He filed an online complaint, and the unit scheduled an intake interview. The staff attorney is in a deposition, so the intern takes the interview and will write it up. Marcus wants the government to "do something," fast.
:::

::: interviewee
You are Marcus Okafor, forty-one, founder and CEO of Tallyleaf, a software start-up with 30 employees (down from 34). You are not a real person. You raised $6 million two years ago and have about eight months of cash left. Your co-founder, Dana, runs operations and payroll. You have two kids and refinanced your house to fund the company.

You believe Kestrel deliberately crushed Tallyleaf to clear the way for its own app: "They copied us and then buried us." Your cousin in law school told you "monopolies are illegal," and angry developer threads online convinced you the government can order Kestrel to restore your listing. You use "antitrust" and "monopoly" loosely. You suspect, without evidence, that Kestrel used your private usage data to design its app. You don't know the difference between harm to your company and harm to competition, and you know the Microsoft case only as "that old thing with Internet Explorer."

You talk fast, with some sarcasm: "Come on, you've seen the timing." "Do you know how many people I've had to let go?" "So what, they can just do this?" You get defensive if the intern seems to doubt you or asks about your company's own problems, and you push back on jargon, but you calm down when the intern listens and explains things honestly. You keep pressing for a promise that the office will act, and by when. You came straight from a board call with screenshots and a printed timeline. During the interview Dana texts you ("Payroll clears Friday, but we need to talk about the Arden numbers"), and later an investor calls; you step out briefly and come back more agitated.
:::

::: reveal
- Tallyleaf was not removed from the Kestrel Store. It can still be downloaded, but on April 2 it was dropped from the default "Editor's Picks: Productivity" list, and it now appears on the third or fourth page of search results for "notes," below Kestrel Notes+ and several weaker apps.
- On April 9 a Kestrel developer-relations manager emailed you that the ranking change "reflects updated quality signals" and that "apps that duplicate core system functionality may be deprioritized in discovery surfaces." You have the email.
- The May API change cuts third-party apps off from background sync and the system share sheet, which Kestrel Notes+ still uses. Kestrel says the reason is privacy and battery life. Tallyleaf now syncs more slowly and can't save from other apps in one tap.
- Kestrel devices are about 60 percent of U.S. smartphones and most tablets. Apps can be installed on them only through the Kestrel Store. Users who switch platforms lose their purchased apps and must move their data by hand, and most of your customers have years of notes in Tallyleaf.
- Two other note-app developers in your founders' group chat saw similar drops after the launch, and the founder of one, Quillworks, said she would talk to the attorney general's office.
- In February, before Kestrel's launch, Kestrel's review team flagged Tallyleaf for an analytics tool collecting location data without proper disclosure. You removed it within two weeks, but it was a real violation.
- Tallyleaf's growth slowed in January after a price increase, so about a quarter of this year's revenue decline began before March. About a third of your users are on the web or Arden phones, and those numbers are flat, not falling.
:::

::: record
**United States v. Microsoft Corp., 253 F.3d 34 (D.C. Cir. 2001) (en banc) (per curiam).** Microsoft's Windows ran on more than 90 percent of Intel-compatible PCs, protected by an "applications barrier to entry." Netscape's Navigator and Sun's Java were middleware that could have let applications run on any operating system. Microsoft restricted computer makers' licenses, built Internet Explorer into Windows in ways that hindered removal, made exclusive promotion deals, and undermined Java. The district court found monopoly maintenance, attempted monopolization, and per se illegal tying, and ordered a breakup. The en banc D.C. Circuit unanimously affirmed that Microsoft unlawfully maintained its operating system monopoly under Sherman Act Section 2. A monopolist's act is exclusionary only if it harms the competitive process and thereby harms consumers; "harm to one or more competitors will not suffice." The plaintiff shows anticompetitive effect, the monopolist may offer a procompetitive justification, and the plaintiff may rebut it or show the harm outweighs the benefit. The court reversed the attempted monopolization holding because no browser market had been defined, held that tying involving software platforms is judged under the rule of reason, and vacated the breakup because of the trial judge's improper contacts with the press. The government dropped the tying claim and settled; a 2002 consent decree imposed conduct rules instead of a breakup.

If it comes up: in United States v. Google LLC, the federal district court in D.C. held in August 2024 that Google unlawfully maintained monopolies in general search and search text advertising, mainly through exclusive default contracts. In September 2025 it declined to order a sale of Chrome but barred exclusive default contracts and required some data sharing. As of October 2026, appeals are pending in the D.C. Circuit. State no other details.

Marcus's facts differ from Microsoft's in ways the intern should notice. Microsoft targeted middleware that threatened its monopoly itself; Tallyleaf is one app, so the question is whether Kestrel's conduct harms competition among productivity apps and consumers, not just Tallyleaf. Kestrel offers privacy and quality justifications that would have to be weighed. Tallyleaf had a real compliance problem and a slowdown before the launch, and it still reaches users elsewhere. On the other hand, a closed store, high switching costs, the timing, the written email about "duplicating core system functionality," an API rule that exempts Kestrel's own app, and other affected developers are the kinds of facts an enforcer looks for. The intern gathers facts; only the office's attorneys decide whether to investigate, and the office represents the public, not Marcus.
:::

::: prepare
You're an intern, not a lawyer, and the attorney general's office represents the state and the public, not Marcus. You can take his complaint and explain in general terms how monopolization law works. You can't promise an investigation, a timeline, a result, or more confidentiality than office policy provides, and you can't advise him on his own options. Say so once, plainly, and suggest he may want his own lawyer.

1. **Let him tell the story, then get specific.** Build a dated timeline. Was the app removed or demoted? What did the API change do, and does it apply to Kestrel's own app?
2. **Draw out the market facts.** How big is Kestrel? Can users install apps any other way? What does it cost to switch platforms? Who else was affected? What has Kestrel said in writing?
3. **Ask about the facts that cut the other way.** Any problems with Tallyleaf before March? Is revenue falling everywhere or only on Kestrel? What reasons has Kestrel given? Ask respectfully; the office will learn these facts anyway.
4. **Explain the law plainly.** Being big isn't illegal. The question is whether a dominant firm used its power to shut down competition rather than win it, and harm to one company isn't enough by itself. Use *Microsoft* as the example.
5. **Close well.** Summarize what you heard, list the documents the office would want (the April 9 email, screenshots, the API terms, revenue data), note the other developer, and explain what happens next without promising anything.
:::

::: evaluate
- **Market fact-gathering**: questions that brought out Kestrel's share, the closed store, switching costs, the exact nature of the demotion, the API terms, the timing, the written email, and other affected developers.
- **Competitor versus competition**: Tallyleaf's losses kept separate from harm to competition and consumers, with the facts against the complaint drawn out (the February violation, the earlier slowdown, the flat web and Arden numbers, Kestrel's privacy justification).
- **Explaining monopolization**: Section 2 and *Microsoft* explained accurately and plainly, including that size alone isn't illegal and that justifications are weighed.
- **Role and promises**: clear that the office doesn't represent Marcus, no promise of action, timing, or outcome, and no legal advice.
- **Composure and closing**: steady, respectful handling of an angry complainant, and a clear summary with next steps and documents to send.
:::

::: debrief
This exercise practices taking a complaint for an enforcement agency. Give the most attention to which market facts were never asked about, to whether the student separated harm to Tallyleaf from harm to competition without dismissing Marcus, and to any promise, stated or implied, that the office would act. Check every statement about Microsoft or Google against the record. Quote any jargon the student used, such as "relevant market," "exclusionary conduct," or "rule of reason," with a plainer alternative.
:::

:::

## Environmental Law

Environmental law regulates what businesses release into the air, water, and land. The EPA enforces the federal statutes, but states run most permit programs and often add stricter rules, and several statutes allow citizen suits.

**NEPA.** The **National Environmental Policy Act** requires federal agencies to consider the environmental effects of their major actions.[^27] It matters to any business whose project, such as a pipeline or mine, needs a federal permit, land, or money. For actions that may significantly affect the environment, the agency must prepare an **environmental impact statement (EIS)**. NEPA requires the agency to look before it leaps, not to choose the greenest option, and its procedures have been revised repeatedly in recent years.

::: {.term}
> **Environmental impact statement (EIS)** — A detailed analysis, required by NEPA for major federal actions significantly affecting the environment, of a project's environmental effects and its reasonable alternatives.
:::

**Air and water.** The **Clean Air Act** sets national air quality standards, requires states to plan to meet them, and requires new and modified major sources, such as power plants and factories, to obtain permits and use EPA-set pollution controls.[^28] The **Clean Water Act** prohibits discharging pollutants from a point source, such as a pipe or ditch, into the "waters of the United States" without a permit, and requires a separate permit to fill covered wetlands.[^29] Which wetlands are covered has been fought over for decades.

**Toxic substances and pesticides.** The **Toxic Substances Control Act** requires notice to the EPA before a new chemical is made or imported and lets the EPA restrict chemicals that present unreasonable risks.[^30] The **Federal Insecticide, Fungicide, and Rodenticide Act** requires pesticides to be registered before sale and used according to their labels.[^31]

**Hazardous waste.** The **Resource Conservation and Recovery Act (RCRA)** regulates hazardous waste "from cradle to grave": generators must identify, store, and ship it with a manifest to a permitted facility.[^32] The **Comprehensive Environmental Response, Compensation, and Liability Act (CERCLA)**, or **Superfund**, governs cleanup of contaminated sites, and its liability rules are among the harshest in American law.[^33] Liable parties include current owners and operators, owners and operators at the time of disposal, those who arranged for disposal, and transporters. Liability is **strict** (lawful, permitted disposal is no defense), **joint and several** (one party can be made to pay the whole cost and then seek contribution), and **retroactive** to disposal before 1980. A buyer's main protection is the bona fide prospective purchaser defense, which requires "all appropriate inquiries," usually a Phase I environmental site assessment, before purchase.

::: {.term}
> **Superfund** — The common name for CERCLA, the federal law that makes current and past owners and operators of contaminated sites, and those who arranged for or transported waste there, strictly, jointly, and severally liable for cleanup costs.
:::

::: {.tip}
> Never buy industrial real estate, or a company that owns it, without an environmental site assessment. Cleanup costs can exceed the property's value many times over and can follow the new owner. Knowing environmental violations can also be crimes, so well-run businesses track every permit condition, assign someone to each, and audit themselves; the EPA's audit policy can reduce penalties for violations a company finds, discloses, and fixes.
:::

## International Business Law

There is no world court with general power to enforce a cross-border contract. International business law draws on **treaties** (a ratified treaty has the force of a federal statute in the United States), **customary international law**, **international organizations** such as the World Trade Organization, and, most often, the **national law** of one country, chosen by the contract or by a court. The parties' own contract choices matter more than they do at home.

### Act of State and Sovereign Immunity

The **act of state doctrine** says U.S. courts will not judge the validity of a foreign government's official acts within its own territory. In [*Banco Nacional de Cuba v. Sabbatino*](https://www.law.cornell.edu/supremecourt/text/376/398) (1964), the Supreme Court refused to examine Cuba's expropriation of sugar owned by a largely American-owned company, even though it was alleged to violate international law.[^34] Congress later limited the doctrine for some expropriation claims, but a business whose assets are seized abroad usually relies on political risk insurance and investment treaties, not U.S. courts.

**Sovereign immunity** protects foreign nations from suit. Under the **Foreign Sovereign Immunities Act (FSIA)**, foreign states are immune unless an exception applies, such as a waiver or **commercial activity** carried on in the United States or abroad with a direct effect here.[^35] In [*Republic of Argentina v. Weltover, Inc.*](https://www.courtlistener.com/opinion/112748/republic-of-argentina-v-weltover-inc/) (1992), Argentina issued bonds and then unilaterally extended the payment dates. The Supreme Court held that issuing bonds was commercial activity, because Argentina acted like a private market participant rather than a regulator, and that its failure to pay in New York had a direct effect in the United States. Argentina could be sued.[^36]

::: {.term}
> **Sovereign immunity** — The doctrine that a foreign nation cannot be sued in another nation's courts. In the United States, the Foreign Sovereign Immunities Act grants immunity subject to exceptions, including for commercial activity.
:::

### The CISG and the UCC

The **United Nations Convention on Contracts for the International Sale of Goods (CISG)** applies automatically to sales of goods between businesses in different countries that have ratified it, including the United States and most major trading nations, unless the contract opts out. Several of its rules differ from UCC Article 2, which [Sales, Leases, and Warranties under the UCC](sales-and-ucc){.book-link} covered:

| Issue | UCC Article 2 | CISG |
|---|---|---|
| Writing requirement | Sales of $500 or more generally need a signed writing | No writing required |
| Acceptance with different terms | Can form a contract (§2-207) | Material changes make it a counteroffer |
| When acceptance is effective | Generally when sent (mailbox rule) | When it reaches the offeror |
| Buyer's right to reject | Perfect tender rule, with exceptions | Buyer may avoid the contract only for a "fundamental breach" |
| Consumer sales | Covered | Excluded |

::: {.term}
> **CISG** — The United Nations Convention on Contracts for the International Sale of Goods, a treaty that governs sales of goods between businesses in different ratifying countries unless the parties opt out.
:::

### Choice of Law, Forum, and Arbitration

A **choice-of-law clause** picks the governing law, and a **forum-selection clause** picks the court. In [*The Bremen v. Zapata Off-Shore Co.*](https://www.courtlistener.com/opinion/108566/the-bremen-v-zapata-off-shore-co/) (1972), a Texas company hired a German company to tow an oil rig to Italy under a contract sending disputes to London, then sued in Florida after the rig was damaged. The Supreme Court held that forum-selection clauses in international commercial contracts are presumptively valid and enforceable unless the resisting party clearly shows enforcement would be unreasonable and unjust, or the clause resulted from fraud or overreaching.[^37]

Many businesses choose **international arbitration** instead. Under the New York Convention, which more than 170 countries have joined, courts must enforce written arbitration agreements and recognize foreign arbitral awards, with narrow exceptions.[^38] A court judgment can be much harder to enforce abroad. [Courts and Dispute Resolution](courts-and-dispute-resolution){.book-link} covered arbitration at home.

::: {.term}
> **Choice-of-law clause** — A contract term that specifies which jurisdiction's law will govern the contract and disputes arising from it.
:::

::: {.tip}
> A cross-border sales contract should state the governing law and whether the CISG applies, the forum or arbitral institution, the language of proceedings, the currency, and a delivery term (such as an Incoterms rule) that says when risk passes.
:::

### Export Controls, Sanctions, and Tariffs

The **Export Administration Regulations** control "dual-use" items with civilian and military uses, including many semiconductors and advanced AI chips; whether a license is needed depends on the item, destination, end user, and end use.[^39] Treasury's Office of Foreign Assets Control enforces **sanctions** that bar dealings with listed countries, companies, and people, and civil penalties can apply even when a company didn't know its customer was listed. Screening customers is a basic step.

A **tariff** is a tax on imports. Members of the **World Trade Organization (WTO)** commit to limit tariffs, to give every member's goods the treatment they give any nation's (**most-favored-nation** treatment), and to treat imports like domestic goods once inside the market (**national treatment**). U.S. law lets the President impose tariffs for national security (Section 232) and against unfair foreign practices (Section 301), and tariffs imposed in 2025 under emergency economic powers were challenged in court. Because rates have changed often since 2025, importers should check current rates before pricing a contract, and the contract should say who bears tariff changes.

### The FCPA

The **Foreign Corrupt Practices Act (FCPA)** makes it a crime for U.S. companies, companies listed on U.S. exchanges, and their employees and agents to offer or pay anything of value to a foreign official to obtain or keep business, and requires listed companies to keep accurate books and internal controls.[^40] Payments through local agents are covered if the company knew, or deliberately avoided knowing, they would be passed on. A narrow exception allows small "facilitating payments" for routine actions, but other countries' laws, such as the U.K. Bribery Act, have no such exception. The Justice Department narrowed its FCPA enforcement priorities in 2025, but the statute is unchanged and future administrations may enforce it differently.

::: {.note}
> **Tech Focus: Compliance for Businesses That Build, Sell, or Advertise AI**
>
> No single U.S. statute regulates AI. A business that builds or markets AI is governed by this chapter's consumer protection, privacy, and antitrust laws, plus AI-specific rules abroad and in the states. Here is where things stand as of October 2026.
>
> **The EU AI Act.** The EU's Artificial Intelligence Act, the first comprehensive AI law, entered into force on August 1, 2024, and sorts AI systems by risk.[^41] **Prohibited practices**, such as social scoring, harmful manipulation, untargeted scraping of facial images, and emotion recognition in workplaces and schools, have been banned since February 2, 2025. Duties for providers of **general-purpose AI models**, including technical documentation, a copyright policy, and a summary of training content, have applied since August 2, 2025. **High-risk** systems, such as AI used in hiring, credit, and education, face the heaviest duties: risk management, data governance, human oversight, and registration. Like the GDPR, the Act reaches non-EU businesses whose systems are sold or used in the EU. Fines for prohibited practices can reach €35 million or 7 percent of worldwide turnover.
>
> The high-risk rules were due to apply on August 2, 2026. In November 2025 the European Commission proposed a "Digital Omnibus on AI" to delay them, partly because the technical standards weren't ready. Parliament and the Council agreed in May 2026, and the amending regulation took effect July 27, 2026.[^42] High-risk duties now apply from **December 2, 2027** for systems listed in Annex III (such as hiring and credit tools) and from **August 2, 2028** for AI built into products covered by EU product-safety law. The amendments also ban AI systems that generate non-consensual intimate imagery or child sexual abuse material, from December 2, 2026. The delay postpones the rules; it doesn't repeal them, and guidance and standards are still being written.
>
> **The FTC and AI claims.** In September 2024 the FTC announced "Operation AI Comply," five cases against companies that used AI claims to deceive. DoNotPay, which called itself "the world's first robot lawyer," agreed to pay $193,000; Rytr was accused of offering a tool that generated fake reviews; and three schemes promised AI-powered income. Then-Chair Lina Khan said the cases showed "there is no AI exemption from the laws on the books."[^43] Under new leadership, the FTC set aside the Rytr order in December 2025, concluding that the complaint hadn't alleged a violation and that the order burdened AI innovation. It has continued to pursue false claims about what AI products can do or what buyers will earn. Saying a product is "AI-powered" or performs like a human professional is still an advertising claim that must be true and supported; exaggerating AI capabilities, or **"AI washing,"** is deceptive.
>
> **Federal policy.** In January 2025 the new administration revoked the 2023 executive order on AI safety and told agencies to remove barriers to AI development, followed by an AI Action Plan in July 2025. A December 2025 executive order targeted state AI laws the administration considers burdensome and directed the Justice Department to create an AI Litigation Task Force to challenge them, which it did in January 2026.[^44] An executive order can't by itself override a state statute; that takes Congress or a court. How far states can regulate AI, and whether Congress will adopt a preemptive federal standard, remain open questions as of this writing.
>
> **What to do now.** Match every AI marketing claim to evidence, plan EU compliance around the new dates, and watch state AI laws. An AI tool can help frame questions about these rules, but they change monthly, and only a current, verified source or a lawyer can say what applies to you.
:::

## Bringing It Together: A Capstone Case

This case can serve as the course's final project. Every issue in it draws on a chapter of this book.

**Harbor & Hearth, Inc.**, a Delaware corporation based in Ohio, makes smart space heaters. It has 180 employees and is about to raise money from outside investors. Its CEO, Lena Brandt, is its largest shareholder. In a single month:

1. **A product problem.** Customers report that the HH-200 heater's control board can overheat. Two small fires caused property damage, and a child suffered a minor burn. Six months ago an engineer flagged overheating in testing, and a product manager replied by email, "Let's watch the field data before we spend on a fix." Nothing has been reported to the CPSC.
2. **A supplier breach.** The boards come from a Malaysian supplier under a contract that says nothing about governing law or disputes. Harbor & Hearth's lab believes the supplier substituted a cheaper capacitor that didn't meet specifications. The supplier blames the design and has stopped shipping until an overdue invoice is paid.
3. **Employee disputes.** The engineer who flagged the overheating, Sam Ortiz, raised it again at a staff meeting and was fired two days later for "attitude problems." Separately, a rejected applicant over 50 has filed an EEOC charge alleging that the company's new AI screening tool discriminates by age.
4. **A regulatory investigation.** The website calls the HH-200 "the safest heater on the market, with AI-powered fire prevention." The "AI" is a simple temperature cutoff. The state attorney general has demanded the company's support for these claims. The heater's app collects home-occupancy data that the privacy policy says is "never shared," but the company sells aggregated data to an energy-analytics firm.
5. **A governance problem.** Brandt wants the board to approve a $4 million "brand recovery" contract with a marketing agency owned by her brother. Two of the five directors work for her.
6. **A competitor's suggestion.** At a trade show, a competitor's sales director said that "neither of us should go below $129 on our flagship heaters this winter."

### Guided Analysis

For each question, identify the legal issue, the governing chapter, the likely risk, and what the company should do now.

1. **Product safety and torts.** Must the company report to the CPSC, and how soon? What claims do the victims have, and how will the product manager's email affect them? Could anyone face criminal liability? *([Torts and Product Liability](torts-and-product-liability){.book-link}; [Criminal Law and Business](criminal-law-and-business){.book-link}.)*
2. **The supplier contract.** Does the CISG govern? (Check whether Malaysia has ratified it, and if not, what law applies.) Was the substitution a breach, and a fundamental one? Can the supplier withhold shipments? Where can either side sue, and how would you draft the next contract? *([Sales, Leases, and Warranties under the UCC](sales-and-ucc){.book-link}; [Contracts: Third Parties, Performance, and Remedies](contract-performance-and-remedies){.book-link}.)*
3. **The employees.** Does Ortiz's firing fall within a public-policy or whistleblower exception to at-will employment, including the Consumer Product Safety Act's protection for employees who report safety problems? Is the company responsible under the Age Discrimination in Employment Act for its vendor's AI tool? *([Employment and Labor Law](employment-law){.book-link}; [Agency](agency){.book-link}.)*
4. **Advertising and privacy.** Is "the safest heater on the market" puffery or a measurable claim? Is "AI-powered fire prevention" deceptive? Is selling aggregated occupancy data consistent with "never shared"? How should the company respond to the attorney general? *(This chapter; [Constitutional and Administrative Law](constitutional-and-administrative-law){.book-link}.)*
5. **The board.** Is the brother's contract a conflicting-interest transaction, and are the employee-directors independent? What does the board's duty of oversight require given the recall emails? *([Business Organizations](business-organizations){.book-link}.)*
6. **The competitor.** What should the sales representative have done, and what should the company do now? *(This chapter.)*
7. **The investors.** Who owns the heater's firmware if contractors wrote part of it? What must the company disclose to investors about everything above? *([Property and Intellectual Property](property-and-intellectual-property){.book-link}.)*
8. **Priorities.** Rank the issues by urgency and severity. What must happen in the next 24 hours, week, and quarter? Which decisions need a lawyer?

::: {.tip}
> In a crisis, the first legal moves are usually the same: preserve documents, stop any ongoing violation, meet reporting deadlines, and route communications through counsel.
:::

## A Regulatory Risk Checklist

Use this checklist for any significant decision, such as a new product, market, acquisition, or campaign.

1. **What are we promising?** Are ads, labels, reviews, and AI claims true, supported, and clear in overall impression?
2. **What data are we collecting?** Which privacy laws apply, and do our practices match our privacy notice?
3. **Could it be unsafe?** Who acts on field reports, and what are our reporting deadlines?
4. **What are we agreeing with competitors?** If we're dominant, could the conduct exclude rivals without a legitimate reason? Does a deal need a premerger filing?
5. **What will we release or dispose of?** Do we need permits or an environmental assessment?
6. **Does it cross a border?** Which law governs, does the CISG apply, and do export controls, sanctions, tariffs, or the FCPA apply?
7. **Who regulates it, and who owns compliance?** List every regulator from the map, assign each obligation, and make sure serious risks reach the board.
8. **How will our documents read?** Write every email as if it will be read aloud in court.

## Exercises

**1. Puffery or deception?** Decide whether each claim is puffery or a factual claim that needs support, and say what support would be needed:

a. "The most comfortable running shoe ever made."
b. "Reduces joint impact by 30 percent compared with our previous model."
c. "Recommended by doctors."
d. "Our AI financial coach outperforms human advisers."

**2. Per se or rule of reason?** Identify the antitrust issue and the likely standard:

a. Three concrete suppliers agree that each will bid only on public projects in its own county.
b. A kayak maker stops supplying stores that advertise below its suggested retail price.
c. Four hospitals agree on the maximum hourly wage they will pay traveling nurses.
d. A copier maker with a 15 percent market share requires its copier buyers to buy its toner.

**3. The intake memo.** Using your notes from the interview practice (or the situation description if you didn't run it), write a one-page memo to the staff attorney: the key market facts, the facts that help and hurt the complaint, how *Microsoft* applies, and the documents and witnesses the office should request. Don't recommend whether to sue; say what further facts would matter.

**4. The cross-border contract.** A Utah outdoor-gear company will buy 40,000 tents a year from a German manufacturer. Draft a short dispute-resolution clause covering governing law (including whether to exclude the CISG), forum or arbitration, and language. Explain each choice, and name one CISG rule that differs from the UCC.

**5. The AI product launch.** A U.S. start-up sells an AI tool that ranks job applicants and plans to market it in the United States and the EU as "bias-free hiring, guaranteed by AI."

a. What problems does the slogan raise under the FTC Act, and what support would the company need?
b. How would the EU AI Act classify the tool, and when do the relevant obligations now apply? What changed in 2026?
c. Which other chapters bear on the risks for employers who buy it?
d. The founder asks a public chatbot, "Is my product legal in the EU?" Why might the answer be wrong or out of date, and what should the founder do with it?

**6. Discussion.** *Microsoft* held that platform tying claims are judged under the rule of reason because integration can benefit consumers. Platforms now often build in features that compete with apps made by others. Argue both sides: should a dominant platform be free to add any feature it wants, or should special rules apply to platforms that compete with the businesses that depend on them?

## Short Case Summaries

- ***Standard Oil Co. of New Jersey v. United States*, 221 U.S. 1 (1911).** The Supreme Court upheld the breakup of the Standard Oil trust and adopted the "rule of reason," under which only unreasonable restraints of trade violate the Sherman Act. *(Antitrust law)*
- ***United States v. Socony-Vacuum Oil Co.*, 310 U.S. 150 (1940).** An agreement among oil companies to raise and stabilize gasoline prices was illegal per se, whatever its claimed justification. *(Price fixing)*
- ***Leegin Creative Leather Products, Inc. v. PSKS, Inc.*, 551 U.S. 877 (2007).** Minimum resale price agreements are judged under the rule of reason, overruling a century-old per se rule. *(Vertical restraints)*
- ***United States v. Grinnell Corp.*, 384 U.S. 563 (1966).** Monopolization requires monopoly power in a relevant market plus its willful acquisition or maintenance, as distinguished from growth through a superior product, business acumen, or historic accident. *(Monopolization)*
- ***United States v. Microsoft Corp.*, 253 F.3d 34 (D.C. Cir. 2001) (en banc).** Microsoft unlawfully maintained its PC operating system monopoly through exclusionary practices that harmed competition, not just competitors; platform tying is judged under the rule of reason; the breakup order was vacated. *(Featured case: monopolization and tying)*
- ***United States v. Google LLC*, 747 F. Supp. 3d 1 (D.D.C. 2024).** Google unlawfully maintained monopolies in general search and search text advertising through exclusive default contracts; a 2025 remedies decision barred exclusive contracts and required some data sharing but rejected a sale of Chrome. Appeals were pending as of this writing. *(Technology platforms)*
- ***Banco Nacional de Cuba v. Sabbatino*, 376 U.S. 398 (1964).** Under the act of state doctrine, U.S. courts would not examine the validity of Cuba's expropriation of property within its territory. *(Act of state doctrine)*
- ***Republic of Argentina v. Weltover, Inc.*, 504 U.S. 607 (1992).** Issuing bonds was commercial activity, and nonpayment in New York had a direct effect in the United States, so Argentina was not immune under the FSIA. *(Sovereign immunity)*
- ***The Bremen v. Zapata Off-Shore Co.*, 407 U.S. 1 (1972).** A forum-selection clause in an international commercial contract is presumptively valid unless shown to be unreasonable, unjust, or the product of fraud or overreaching. *(Choice of forum)*

## Summary

Government regulation protects the marketplace as a whole. The FTC prohibits deceptive advertising, judged by its net impression on a reasonable consumer, and requires support for factual claims, including claims about AI. Other laws govern reviews, telemarketing, labeling, food and drugs, product safety, and consumer credit. U.S. privacy law is a patchwork of FTC enforcement, sector laws, and state laws, while the EU's GDPR sets a broader standard that reaches American businesses.

Antitrust law protects competition, not competitors. Price fixing, market division, and some boycotts are illegal per se; most other restraints, including vertical ones, are judged under the rule of reason. Monopolization requires both monopoly power and exclusionary conduct, and *United States v. Microsoft* remains the framework for separating hard competition from conduct that protects a monopoly, including in today's platform cases. The Clayton Act adds rules on price discrimination, exclusive dealing, tying, and mergers.

Environmental law requires agencies to study major projects and requires businesses to get permits for discharges, manage hazardous waste from cradle to grave, and, under Superfund, pay for cleanups whether or not they were at fault. International business adds the CISG, limits on suing foreign governments, choice-of-law and forum clauses, arbitration, export controls, sanctions, tariffs, and the FCPA. AI regulation is arriving through all of these channels at once, on timelines that are still moving.

This chapter closes the book, and the capstone case shows why its subjects can't be kept apart: one defective heater raised questions of tort, contract, employment, governance, criminal law, advertising, privacy, and international law in the same month. The goal of this course was never to make you a lawyer. It was to help you spot legal issues early, ask good questions, use AI tools and other sources with care, and know when to call a professional. A manager who sees the problem before it becomes a crisis, documents decisions honestly, and treats compliance as part of running the business will avoid most of the trouble this book has described.

---

[^1]: 15 U.S.C. § 45(a).

[^2]: Guides Concerning the Use of Endorsements and Testimonials in Advertising, 16 C.F.R. pt. 255.

[^3]: Trade Regulation Rule on the Use of Consumer Reviews and Testimonials, 16 C.F.R. pt. 465.

[^4]: Telephone Consumer Protection Act, 47 U.S.C. § 227.

[^5]: Fair Packaging and Labeling Act, 15 U.S.C. §§ 1451–1461.

[^6]: Federal Food, Drug, and Cosmetic Act, 21 U.S.C. §§ 301–399i.

[^7]: Consumer Product Safety Act, 15 U.S.C. §§ 2051–2089; reporting obligations at 15 U.S.C. § 2064(b).

[^8]: Truth in Lending Act, 15 U.S.C. §§ 1601–1667f.

[^9]: Fair Credit Reporting Act, 15 U.S.C. §§ 1681–1681x.

[^10]: Fair Debt Collection Practices Act, 15 U.S.C. §§ 1692–1692p.

[^11]: Consumer Financial Protection Act of 2010, 12 U.S.C. §§ 5481–5603.

[^12]: Health Insurance Portability and Accountability Act of 1996, Pub. L. No. 104-191, 110 Stat. 1936; Children's Online Privacy Protection Act, 15 U.S.C. §§ 6501–6506; Gramm-Leach-Bliley Act, 15 U.S.C. §§ 6801–6809.

[^13]: California Consumer Privacy Act of 2018, Cal. Civ. Code §§ 1798.100–1798.199.100, as amended by the California Privacy Rights Act of 2020.

[^14]: Regulation (EU) 2016/679, General Data Protection Regulation, 2016 O.J. (L 119) 1.

[^15]: 15 U.S.C. §§ 1–2.

[^16]: 15 U.S.C. § 15.

[^17]: *Standard Oil Co. of New Jersey v. United States*, 221 U.S. 1 (1911).

[^18]: *United States v. Socony-Vacuum Oil Co.*, 310 U.S. 150 (1940).

[^19]: *Leegin Creative Leather Prods., Inc. v. PSKS, Inc.*, 551 U.S. 877 (2007).

[^20]: *United States v. Grinnell Corp.*, 384 U.S. 563, 570–71 (1966).

[^21]: 15 U.S.C. § 13.

[^22]: 15 U.S.C. § 14.

[^23]: 15 U.S.C. § 18.

[^24]: Hart-Scott-Rodino Antitrust Improvements Act of 1976, 15 U.S.C. § 18a.

[^25]: *United States v. Google LLC*, 747 F. Supp. 3d 1 (D.D.C. 2024), *remedies ordered* (D.D.C. Sept. 2, 2025), *appeals docketed*, Nos. 26-5023, 26-5047, 26-5049 (D.C. Cir. 2026).

[^26]: *United States v. Microsoft Corp.*, 253 F.3d 34 (D.C. Cir. 2001) (en banc) (per curiam).

[^27]: National Environmental Policy Act of 1969, 42 U.S.C. §§ 4321–4347.

[^28]: Clean Air Act, 42 U.S.C. §§ 7401–7671q.

[^29]: Federal Water Pollution Control Act (Clean Water Act), 33 U.S.C. §§ 1251–1388.

[^30]: Toxic Substances Control Act, 15 U.S.C. §§ 2601–2697.

[^31]: Federal Insecticide, Fungicide, and Rodenticide Act, 7 U.S.C. §§ 136–136y.

[^32]: Resource Conservation and Recovery Act, 42 U.S.C. §§ 6901–6992k.

[^33]: Comprehensive Environmental Response, Compensation, and Liability Act, 42 U.S.C. §§ 9601–9675.

[^34]: *Banco Nacional de Cuba v. Sabbatino*, 376 U.S. 398 (1964).

[^35]: Foreign Sovereign Immunities Act, 28 U.S.C. §§ 1330, 1602–1611; commercial activity exception at § 1605(a)(2).

[^36]: *Republic of Argentina v. Weltover, Inc.*, 504 U.S. 607 (1992).

[^37]: *The Bremen v. Zapata Off-Shore Co.*, 407 U.S. 1 (1972).

[^38]: Convention on the Recognition and Enforcement of Foreign Arbitral Awards, June 10, 1958, 21 U.S.T. 2517, 330 U.N.T.S. 3; 9 U.S.C. §§ 201–208.

[^39]: Export Control Reform Act of 2018, 50 U.S.C. §§ 4801–4852; Export Administration Regulations, 15 C.F.R. pts. 730–774.

[^40]: Foreign Corrupt Practices Act of 1977, 15 U.S.C. §§ 78dd-1 to 78dd-3, 78m(b).

[^41]: Regulation (EU) 2024/1689 (Artificial Intelligence Act), OJ L, 2024/1689, 12.7.2024.

[^42]: Regulation (EU) 2026/1744 (Digital Omnibus on AI), OJ L, 2026/1744, 24.7.2026 (in force July 27, 2026).

[^43]: Press Release, Fed. Trade Comm'n, FTC Announces Crackdown on Deceptive AI Claims and Schemes (Sept. 25, 2024).

[^44]: Exec. Order No. 14,365, Ensuring a National Policy Framework for Artificial Intelligence (Dec. 11, 2025).
