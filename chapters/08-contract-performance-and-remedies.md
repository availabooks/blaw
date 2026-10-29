---
_$_import: interview
---

::: {.learning}
Learning Objectives

::: {.objectives}
1. Explain how contract rights are assigned and duties delegated, and identify which third-party beneficiaries can enforce a contract.
2. Distinguish complete performance, substantial performance, and material breach, and explain anticipatory repudiation.
3. Identify the ways a contract can be discharged, including conditions, agreement of the parties, impossibility, impracticability, and frustration of purpose.
4. Calculate compensatory, consequential, and liquidated damages, and apply the duty to mitigate.
5. Explain the equitable remedies of rescission, restitution, specific performance, and reformation, and when each is available.
6. Evaluate clauses that limit remedies, including exclusions of consequential damages, liability caps, and the service credits and indemnities in contracts for AI and other software tools.
:::
:::

A contract is a set of promises about the future. Formation, covered in [Contracts: Formation](contract-formation){.book-link}, decides whether those promises are binding. This chapter covers everything that happens afterward: who else can claim the benefit of the deal, what counts as keeping the promise, what lets a party off the hook, and what a court will do when one side doesn't perform.

For a business, this is where contract law turns into money. A delayed shipment, a half-finished remodel, or a software outage raises the same questions every time. Did the other side breach? Was the breach serious enough to let us walk away? What can we recover, and what does the contract itself say about that? The last question matters more than most managers expect. Many business contracts include clauses that cap what a party can recover or rule out whole categories of loss, and courts usually enforce them.

This is the last of three chapters on contract law. The previous chapter, [Contracts: Capacity, Legality, Assent, and Form](contract-defenses){.book-link}, covered reasons a contract might not be enforced at all. Here we assume a valid contract and ask what it requires and what happens when it is broken. The next chapter, [Sales, Leases, and Warranties under the UCC](sales-and-ucc){.book-link}, applies many of the same ideas to sales of goods, where the Uniform Commercial Code (UCC) supplies its own remedy rules.

## Third-Party Rights

The basic rule is that only the parties to a contract can enforce it. This is called **privity of contract**. But contracts don't always stay between the two people who signed them. A party may transfer its rights or hand off its work to someone else, and some contracts are made specifically to benefit an outsider.

### Assignment of Rights

An **assignment** is a transfer of a contract right to someone else. The party who transfers the right is the **assignor**. The party who receives it is the **assignee**. The other original party, who still owes the performance, is the **obligor**.

A furniture maker that sells on 90-day credit may assign its right to collect those accounts to a bank for cash today. The assignee steps into the assignor's shoes: it gets exactly the rights the assignor had, subject to any defense the obligor could have raised. If the furniture was defective, the buyer can raise that defect against the bank. Until the obligor gets notice of the assignment, it can pay the original party in good faith and be done.

Most rights can be assigned without the obligor's consent, except when assignment would materially change the obligor's duty or risk (an insurer can't be made to cover a different house), when the contract is for personal services, or when a statute forbids it. Courts enforce **anti-assignment clauses** but read them narrowly, and under the UCC a right to be paid money can generally be assigned despite such a clause, because businesses need to be able to sell their receivables.[^1]

::: {.term}
> **Assignment** — The transfer of a contract right to a third party (the assignee), who can then enforce it against the obligor.
:::

### Delegation of Duties

A **delegation** is the transfer of a contract duty, meaning the work, to someone else. The party who delegates is the **delegator**, and the one who takes over the work is the **delegatee**. A general contractor that hires a subcontractor to do the plumbing has delegated part of its duty to the owner.

Most duties can be delegated, unless:

- the performance depends on the personal skill, character, or judgment of the original party (a portrait painter, a surgeon, a particular consultant hired for their expertise),
- the other party has a substantial interest in having the original party perform, or
- the contract prohibits delegation.

The key point for business is that **delegation does not release the delegator.** If the plumbing subcontractor does a bad job, the owner can still hold the general contractor responsible. The original party is released only if the other side agrees to substitute the new party for the old one, which is a **novation**, discussed later in this chapter.

::: {.term}
> **Delegation** — The transfer of a contract duty to a third party (the delegatee). The original party remains liable if the delegatee fails to perform.
:::

::: {.tip}
> When you hire a contractor, consultant, or software vendor, look for whether it can hand your work to someone else. A clause requiring your written consent before any subcontracting, plus a promise that the vendor stays responsible for its subcontractors, keeps you in control of who touches your project and your data.
:::

### Third-Party Beneficiaries

Sometimes a contract is made to benefit someone who isn't a party to it. The question is whether that outsider can sue to enforce it.

The leading American case is [*Lawrence v. Fox*](https://www.courtlistener.com/opinion/3636031/lawrence-v-fox/) (1859). Holly owed Lawrence $300. Holly lent $300 to Fox, and in exchange Fox promised Holly that he would pay Holly's debt to Lawrence. Fox never paid, and Lawrence sued Fox, even though Lawrence had made no contract with him. The New York Court of Appeals allowed Lawrence to recover. Fox's promise was made for Lawrence's benefit, and Fox had received full consideration for it.[^2]

Today courts sort third parties into two groups:

- An **intended beneficiary** is someone the contracting parties meant to benefit, and who can enforce the contract. Under the *Restatement (Second) of Contracts*, a beneficiary is intended if recognizing their right carries out what the parties meant, and either the performance pays a debt owed to the beneficiary (as in *Lawrence v. Fox*) or the circumstances show the promisee meant to give them the benefit.[^3] The named beneficiary of a life insurance policy is the standard example.
- An **incidental beneficiary** benefits from a contract only by accident and cannot enforce it. If a city contracts to build a new stadium, the restaurant owner across the street will profit from the crowds, but the restaurant can't sue if the builder walks off the job.

The clearest sign of an intended beneficiary is that the contract names the person and says the performance goes directly to them. Many business contracts now settle the question with a clause stating that there are no third-party beneficiaries.

**When rights vest.** Until an intended beneficiary's rights **vest**, the original parties can change or cancel the contract without the beneficiary's consent. Rights vest when the beneficiary agrees to the contract at the parties' request, sues to enforce it, or materially changes position in reasonable reliance on it.[^4] After that, the parties can't take the benefit away unless the contract reserved the power to do so. Life insurance policies typically reserve the power to change beneficiaries, which is why a named beneficiary can be replaced at any time before the insured's death.

::: {.term}
> **Intended beneficiary** — A third party whom the contracting parties meant to benefit, and who can sue to enforce the contract.
>
> **Incidental beneficiary** — A third party who benefits from a contract only indirectly and has no right to enforce it.
:::

## Performance and Breach

Most contracts end the way the parties hoped: both sides do what they promised. When there is a dispute, it usually turns on what exactly a party had to do, whether something else had to happen first, and how far short a party fell.

### Conditions

A **condition** is an event that must occur, or must not occur, before a party's duty to perform arises or continues. Conditions are about *timing and triggers*. A promise is a commitment; a condition is a switch that turns a commitment on or off.

- A **condition precedent** must happen *before* a duty to perform arises. A home purchase contract "subject to the buyer obtaining financing" is a typical example. If the buyer can't get a loan despite good-faith effort, the buyer's duty to buy never arises, and the buyer has not breached.
- A **condition subsequent** ends an existing duty if it happens, such as a sponsorship that ends "if the team is relegated."
- **Concurrent conditions** are duties performed at the same time, such as delivering a deed and paying the price at a real estate closing.

When the wording is unclear, courts prefer to read language as a promise rather than a condition. If you want a condition, say so: "only if," "provided that," "on condition that."

::: {.term}
> **Condition precedent** — An event that must occur before a party has a duty to perform.
:::

### Complete and Substantial Performance

**Complete performance** means doing exactly what the contract required. It discharges the performing party's duty and entitles them to the full contract price.

In practice, perfect performance is rare, especially in construction and services. The doctrine of **substantial performance** keeps a party who has done almost everything from losing the entire contract over a small, good-faith shortfall. A party who has substantially performed can recover the contract price, minus damages for the defects.

The classic case is [*Jacob & Youngs, Inc. v. Kent*](https://www.courtlistener.com/opinion/3632643/jacob-youngs-v-kent/) (1921). A builder put up a country home for Kent. The specifications required "Reading" brand pipe, but the builder's subcontractor installed some pipe from another manufacturer by mistake. The substitute pipe was of the same quality. When Kent found out, he refused to make the final payment of about $3,500 and demanded that the pipe be replaced, which would have meant tearing open finished walls. Judge Benjamin Cardozo, writing for the New York Court of Appeals, held that the builder had substantially performed. The omission was neither fraudulent nor willful, and Kent's damages were the difference in value between the house as specified and the house as built, which was nominal or nothing, not the much larger cost of replacement.[^5]

Cardozo added a warning: "The willful transgressor must accept the penalty of his transgression." Substantial performance protects honest mistakes, not deliberate corner-cutting.

::: {.term}
> **Substantial performance** — Performance that falls short of complete performance in minor ways, made in good faith, which entitles the performing party to the contract price less damages for the defects.
:::

### Performance to Satisfaction

Some contracts promise performance "to the satisfaction" of the buyer or of a third party. When the contract involves **personal taste** (a portrait, a custom logo), the buyer's honest, good-faith dissatisfaction is enough. When it involves **mechanical fitness or utility** (a furnace installation), courts ask whether a reasonable person would be satisfied. When a third party such as an architect must approve, that person's decision usually controls unless made in bad faith.

### Material and Minor Breach

A **breach** is a failure to perform a contract duty when it is due. Not every breach has the same consequences.

A **minor breach** (also called an *immaterial breach*) lets the other party recover damages, but it must still perform its own side of the deal. A caterer who arrives with one fewer server than promised has breached, but the client must still pay, minus the value of the missing server.

A **material breach** goes to the heart of the contract and substantially deprives the other party of what it bargained for. It does two things. The injured party can recover damages, and it is **excused from its own performance**. A caterer who doesn't show up at all has materially breached, and the client doesn't owe the contract price.

Courts decide materiality by asking how much of the expected benefit the injured party lost, whether damages can make up for it, how much the breaching party would forfeit, whether it is likely to cure, and whether it acted in good faith.[^6] A party who substantially performed has, at worst, committed a minor breach.

::: {.term}
> **Material breach** — A breach serious enough to substantially defeat the purpose of the contract. It excuses the injured party's own performance and allows it to sue for damages.
:::

::: {.caution}
> Treating a minor breach as material is one of the most expensive mistakes a business can make. If you stop paying or walk away over a breach a court later decides was minor, *you* become the party in material breach. When in doubt, keep performing, document the problem in writing, and get legal advice before you terminate.
:::

| Situation | Effect on the injured party's duty | What the injured party can recover |
|---|---|---|
| Complete performance | Must perform fully | Nothing (no breach) |
| Substantial performance (minor breach) | Must perform, less an offset | Damages for the defects |
| Material breach | Excused from performing | Damages for the whole loss; may also cancel |
| Anticipatory repudiation | May treat as an immediate breach | Damages, without waiting for the performance date |

### Anticipatory Repudiation

Sometimes a party announces, before performance is due, that it won't perform. A supplier writes in March that it will not deliver the components due in June. This is **anticipatory repudiation**. The repudiation must be clear. Saying "we may have trouble meeting the June date" is not a repudiation, but "we will not ship" is.

The injured party doesn't have to wait until June to find out. It can treat the repudiation as a breach right away, sue for damages, and make other arrangements. It can also wait a commercially reasonable time to see whether the other party changes its mind. Until the injured party has relied on the repudiation or told the repudiating party it considers the contract over, the repudiating party can **retract** it.[^7]

What if the signals are worrying but not clear? For sales of goods, the UCC lets a party with reasonable grounds for insecurity demand **adequate assurance** of performance in writing. If the other side doesn't provide it within a reasonable time, at most 30 days, that failure is treated as a repudiation.[^8] Many courts apply the same idea to other contracts.

::: {.term}
> **Anticipatory repudiation** — A clear statement or act, before performance is due, showing that a party will not perform. The other party may treat it as an immediate breach.
:::

## Discharge

**Discharge** means a party's contract duties have ended. Performance is the usual way. There are several others.

### Discharge by Agreement

The parties made the contract, and they can agree to end or replace it:

- **Mutual rescission.** Both parties agree to cancel the contract.
- **Novation.** A new party takes the place of an original party, and everyone agrees to release the one who leaves. If a restaurant owner sells the business and the buyer takes over the lease, the old owner is still liable on the lease unless the landlord agrees to a novation.
- **Substituted agreement.** The parties replace the old contract with a new one on the same subject.
- **Accord and satisfaction.** As [Contracts: Formation](contract-formation){.book-link} explains, the parties agree on a different performance (the *accord*), and giving it (the *satisfaction*) discharges the original duty.

::: {.term}
> **Novation** — An agreement among all parties that substitutes a new party for an original party and releases the original party from liability.
:::

### Discharge by Operation of Law

Some duties end without anyone's agreement. A party who fraudulently alters a written contract generally discharges the other party. A claim that isn't brought within the **statute of limitations** (four years for sales of goods under the UCC, and commonly three to six years for other contracts) can no longer be enforced in court.[^9] A bankruptcy discharge ends most of a debtor's contract debts. The three doctrines below also operate by law, when unexpected events intervene.

### Impossibility

Sometimes an unexpected event makes performance impossible. The early common law was harsh: a promise was a promise, and a party who hadn't protected itself in the contract had to perform or pay damages. That changed with *Taylor v. Caldwell* (1863), a case from England that American courts adopted.

Caldwell agreed to let Taylor use the Surrey Gardens and Music Hall in London on four days for a series of concerts and day and night entertainments. Before the first concert, the hall burned down, through no fault of either party. Taylor sued for the money he had spent preparing for the concerts. The court held that both parties were excused. Because the contract depended on the continued existence of the hall, the court read into it an implied condition that the hall would still exist when performance was due.[^10]

Today a party is excused for **objective impossibility**, meaning *no one* could perform: the destruction of a specific thing essential to the contract, the death or incapacity of a person whose personal performance was required, or a change in law that makes performance illegal. Subjective impossibility ("I can't afford it" or "my supplier let me down") is not an excuse.

### Commercial Impracticability

Courts have expanded impossibility to cover performance that is technically possible but would be **commercially impracticable**: so much more difficult or expensive, because of an unforeseen event, that the parties couldn't have intended the risk to fall on the performing party. Under the UCC, a seller is excused when performance has been made impracticable "by the occurrence of a contingency the non-occurrence of which was a basic assumption on which the contract was made."[^11]

The bar is high. Increased cost alone is almost never enough, because protecting against price changes is a main reason businesses sign fixed-price contracts. A government embargo or a war that closes the only shipping route might qualify. A 30 percent rise in the price of steel probably doesn't.

::: {.term}
> **Commercial impracticability** — An excuse for nonperformance when an unforeseen event, whose non-occurrence was a basic assumption of the contract, makes performance extremely and unreasonably difficult or expensive.
:::

### Frustration of Purpose

**Frustration of purpose** applies when performance is still possible, but an unforeseen event has destroyed the reason one party made the contract, a reason both parties understood. The classic examples come from 1902, when Londoners rented rooms along King Edward VII's coronation route and the coronation was then postponed. The rooms were still available, but renting them no longer made sense, and English courts excused the renters.

Frustration is hard to prove. The purpose must have been the shared basis of the deal, the frustration nearly total, and the event not reasonably foreseeable. A restaurant that leased space expecting foot traffic from a nearby office complex usually can't escape the lease when the offices empty out.

::: {.term}
> **Frustration of purpose** — An excuse for nonperformance when an unforeseen event destroys the principal purpose of the contract, a purpose both parties understood when they made it.
:::

### Force Majeure Clauses and the Pandemic

Because impossibility, impracticability, and frustration are narrow and unpredictable, careful businesses don't rely on them. They write a **force majeure clause** (French for "superior force") that lists the events that will excuse or suspend performance.

The COVID-19 pandemic tested these clauses on a large scale, as businesses argued that shutdowns excused them from leases, event contracts, and supply deals. The results often turned on a few words of the clause.

In [*JN Contemporary Art LLC v. Phillips Auctioneers LLC*](https://www.courtlistener.com/opinion/6453848/jn-contemporary-art-llc-v-phillips-auctioneers-llc/) (2022), an auction house had agreed to sell a Rudolf Stingel painting at its May 2020 auction in New York. The pandemic and the governor's shutdown orders forced the auction to be postponed, and Phillips terminated the agreement under a clause covering "natural disaster" and "any circumstances beyond our or your reasonable control." The seller sued. The Second Circuit held that the pandemic and the resulting orders fell within the clause, so Phillips could terminate without liability.[^12] The court also noted that New York reads force majeure clauses narrowly, so the outcome depended on the clause's actual language.

The lesson for drafting is that a force majeure clause should answer specific questions:

1. **Which events count?** List them (fire, flood, epidemic, pandemic, government order, war, terrorism, labor strike, utility or internet outage), and decide whether to add a catch-all for "other events beyond the party's reasonable control."
2. **What must the event do?** Must it make performance impossible, or is "hinder" or "delay" enough?
3. **What happens?** Is performance suspended, extended, or terminated? After how long can either party walk away?
4. **What must the affected party do?** Give prompt notice, try to mitigate, and resume as soon as possible.
5. **What's excluded?** Most clauses say that a party's inability to pay money is never excused.

::: {.term}
> **Force majeure clause** — A contract clause that excuses or suspends a party's performance when specified events beyond its control occur.
:::

## Damages

When a contract is breached, the usual remedy is **damages**: money to compensate the injured party. The basic goal of contract damages is not to punish the breaching party. It is to put the injured party in the position it would have been in if the contract had been performed. This is called protecting the **expectation interest**.

### Compensatory Damages and the Expectation Interest

**Compensatory damages** cover the loss that flows directly from the breach. The standard formula compares what the injured party was promised with what it got.[^13]

[*Hawkins v. McGee*](https://www.courtlistener.com/opinion/3574015/hawkins-v-mcgee/) (1929), the "hairy hand" case, shows the idea. A doctor promised a young man that surgery would give him a "hundred per cent perfect hand." The doctor grafted skin from the patient's chest onto a scarred hand, and hair grew on the new skin. The New Hampshire Supreme Court held that the measure of damages was not the patient's pain and suffering from the surgery. It was the difference between the value of the perfect hand he was promised and the value of the hand he ended up with, plus incidental consequences the parties would have contemplated.[^14]

Business cases usually involve simpler arithmetic. A buyer whose seller fails to deliver goods recovers the difference between the contract price and the market price, or the price it actually paid for substitute goods (called **cover**). An owner whose contractor walks off the job recovers the extra cost of having someone else finish it, unless, as in *Jacob & Youngs*, that cost is wildly out of proportion to the difference in value.

### Incidental Damages

**Incidental damages** are the reasonable costs the injured party incurs because of the breach, such as the cost of inspecting, storing, or returning rejected goods, or of finding a replacement supplier.[^15] They are added to compensatory damages.

### Consequential Damages and the Foreseeability Rule

**Consequential damages** (also called *special damages*) are losses that don't flow directly from the breach itself but result from the injured party's particular circumstances. Lost profits from a business that can't operate, penalties owed to the injured party's own customers, and lost resale contracts are typical examples.

Consequential damages can dwarf the value of the contract. A $500 repair that is done late can shut down a factory that earns $50,000 a day. Should the repair shop pay $50,000 a day? The answer comes from the featured case, *Hadley v. Baxendale*: only if those losses were **foreseeable** when the contract was made.

The modern statement is in the *Restatement*: damages are not recoverable for a loss the breaching party "did not have reason to foresee as a probable result of the breach when the contract was made." A loss is foreseeable if it follows from the breach in the ordinary course of events, or, if it results from special circumstances, the breaching party had reason to know of them.[^16] The UCC applies the same test to buyers' consequential damages, limiting them to losses resulting from needs "of which the seller at the time of contracting had reason to know."[^17]

Two features of the rule matter in practice. **Timing:** what counts is what the breaching party knew *when the contract was made*; telling the repair shop about your deadline after it is already late doesn't help. **Certainty:** lost profits must be proved with reasonable certainty, which is easier for an established business with a track record than for a brand-new venture.

::: {.term}
> **Consequential damages** — Losses that result from the injured party's special circumstances rather than directly from the breach. They are recoverable only if they were reasonably foreseeable to the breaching party when the contract was made, and only if they are proved with reasonable certainty.
:::

### Punitive and Nominal Damages

**Punitive damages**, meant to punish rather than compensate, are generally **not available** for breach of contract, even a deliberate one.[^18] They may be available when the breach is also an independent tort, such as fraud, covered in [Torts and Product Liability](torts-and-product-liability){.book-link}. **Nominal damages** are a token amount, often $1, awarded when a breach is proved but caused no measurable loss.

### The Duty to Mitigate

An injured party can't sit back and let its losses pile up. Under the **duty to mitigate**, it cannot recover for losses it could have avoided through reasonable effort, without undue risk, burden, or humiliation.[^19] A tenant who abandons a lease leaves the landlord with a duty, in most states, to try to re-rent the space. A fired employee must look for comparable work. A buyer whose supplier fails to deliver should buy elsewhere if it can.

[*Rockingham County v. Luten Bridge Co.*](https://www.courtlistener.com/opinion/1488369/rockingham-county-v-luten-bridge-co/) (1929) is the classic case. A North Carolina county contracted with a company to build a bridge, then voted to cancel the project and notified the company before much work had been done. The company kept building anyway and sued for the full contract price. The Fourth Circuit held that the company could not recover for work done after it was told to stop. Its damages were limited to its costs up to the cancellation plus the profit it would have made on the whole job. Continuing to build after notice of the cancellation only piled up damages the county would otherwise have to pay.[^20]

Mitigation is about reasonableness, not perfection. The injured party needn't take a worse job or serious risks, and the reasonable costs of trying to mitigate, even if the attempt fails, are recoverable.

::: {.term}
> **Mitigation of damages** — The injured party's duty to take reasonable steps to limit its losses after a breach. Losses that reasonable steps would have avoided can't be recovered.
:::

::: {.tip}
> Keep a record of everything you do to limit the damage after a breach: calls to other suppliers, quotes you got, reasons you turned an option down. In a later dispute, the breaching party will argue that you could have avoided your losses. Notes made at the time are your best answer.
:::

### Liquidated Damages and Penalties

Sometimes parties agree in advance how much will be paid if a breach occurs. A construction contract might require the builder to pay $1,000 for each day the project is late. This is a **liquidated damages** clause, and it can save both sides the cost and uncertainty of proving actual losses.

Courts enforce such clauses only if the amount is reasonable. Under the *Restatement* and the UCC, a liquidated damages amount must be reasonable in light of the anticipated or actual loss caused by the breach and the difficulty of proving the loss.[^21] Courts typically ask two questions:

1. When the contract was made, were the damages from a breach **difficult to estimate**?
2. Was the amount a **reasonable forecast** of the likely loss?

If the answer to either is no, the clause is a **penalty**, and courts won't enforce it. The injured party is left to prove its actual damages. A clause requiring a caterer to pay $50,000 for arriving 15 minutes late to a $5,000 event is a penalty. Labels don't matter: calling a penalty "liquidated damages" doesn't save it.

::: {.term}
> **Liquidated damages** — An amount the parties agree in the contract will be paid if a particular breach occurs. Enforceable if it is a reasonable estimate of losses that were hard to predict; otherwise it is an unenforceable penalty.
:::

| Type of damages | What it covers | Key limit |
|---|---|---|
| Compensatory | Loss of the promised performance (the benefit of the bargain) | Must be proved with reasonable certainty |
| Incidental | Reasonable costs caused by the breach (inspection, storage, finding a substitute) | Must be reasonable |
| Consequential | Losses from the injured party's special circumstances, such as lost profits | Must be foreseeable at contracting; often excluded by contract |
| Punitive | Punishment for egregious conduct | Generally unavailable for breach of contract alone |
| Nominal | Token amount when there's a breach but no real loss | Symbolic only |
| Liquidated | Amount set in the contract in advance | Must be a reasonable estimate, not a penalty |

## Featured Case: *Hadley v. Baxendale*

***Hadley v. Baxendale*, (1854) 9 Ex. 341, 156 Eng. Rep. 145.** The Hadleys owned and operated a steam-powered flour mill in Gloucester, England. The crankshaft of the mill's engine broke, and the mill stopped. To get a new shaft made, the Hadleys needed to send the broken one to the engineers who had built the engine, in Greenwich, to use as a pattern. They hired Pickford & Co., a well-known carrier in which Baxendale was a partner, to deliver it, and paid about £2. Through the carrier's neglect, delivery was delayed by several days. The mill stayed shut down longer than it should have, and the Hadleys sued for the profits they lost during the extra days.

At trial, the jury awarded the Hadleys £50. The Court of Exchequer set the verdict aside and ordered a new trial, holding that the jury should not have been allowed to consider the lost profits. Baron Alderson's opinion set out the rule that is still taught today. A party injured by a breach of contract can recover damages that either:

- **arise naturally**, "according to the usual course of things," from the breach itself, or
- **were reasonably in the contemplation of both parties** when they made the contract, as the probable result of a breach.

The court reasoned that a carrier who knew only that it was carrying a broken mill shaft for millers would not ordinarily expect that a delay would keep the mill closed. The millers might have had a spare shaft, or the mill might have been shut for some other reason. Losses that arise from special circumstances are recoverable only if those circumstances were communicated to the defendant when the contract was made. Since the court found the carrier had not been told that the mill couldn't run without this shaft, the lost profits weren't recoverable.

**Why this case:** The foreseeability rule for consequential damages comes from this case and still applies in every U.S. jurisdiction, through the *Restatement* and UCC §2-715. It also shows why, in practice, a business should tell the other side about its special circumstances, in writing, when the contract is made.

**Discussion question:** If you were the mill owners, what could you have said or written at the time of contracting to recover your lost profits? If the carrier, once told, had refused to accept that risk without a higher price, would that have been a better outcome for both sides?

::: {.caution}
> Two common misreadings. First, *Hadley* doesn't say lost profits are never recoverable. They are recoverable when they are foreseeable, and a business that tells the other party about its situation at the time of contracting can make them foreseeable. Second, the case isn't as clean as the rule. The reporter's summary of the evidence says the Hadleys' employee told the carrier's clerk that the mill was stopped and the shaft had to be sent immediately, yet the court treated the carrier as knowing only that it was carrying a broken mill shaft. Lawyers and scholars have argued about that gap for well over a century. The practical lesson is that what was said at the counter is often disputed, which is exactly why it should be put in writing.
:::

### Practice: Apply *Hadley v. Baxendale* to a Late Oven Repair

A rule like *Hadley*'s turns on facts a client may not think to mention: what was said on a phone call weeks ago, what the client did after things went wrong, and what records exist. In this exercise your own AI assistant plays a bakery owner whose wedding business collapsed when an oven repair came days late. You interview her as an intern at a small law firm, then get a debrief on how well you drew out the facts and explained where she stands.

::: {.interview #late-oven-repair interviewee="Marisol Arroyo, forty-seven, who owns a wedding-cake and catering bakery (a fictional client)" learner-role="A business student interning at a small law firm this semester" place="The conference room of a three-lawyer law firm" date="November 5, 2026"}

::: situation
Marisol Arroyo owns Sweet Arroyo Bakery & Catering. On the morning of Tuesday, October 20, her main commercial convection oven died. She called Tri-County Kitchen Service, paid a $275 rush fee for guaranteed next-day service, and was promised a technician Wednesday morning. The technician didn't arrive until Saturday afternoon, four days after she booked. By then she had lost a $14,200 wedding scheduled for that Saturday and two smaller weekend events. Tri-County's work order has a fine-print clause excluding "incidental or consequential damages, including lost profits." Tri-County is now sending her unpaid repair invoice to collections. The attorney is with another client, so the intern does the first interview. Marisol wants to know whether she can make Tri-County pay for what she lost.
:::

::: interviewee
You are Marisol Arroyo, forty-seven, owner of Sweet Arroyo Bakery & Catering. You are not a real person. You started the business eleven years ago in your mother's kitchen and now have a storefront, six employees, and a reputation for wedding cakes. Weddings are most of your profit. Your daughter is a freshman in college, and the fall wedding season pays her tuition. Losing the October 24 wedding (300 guests, a five-tier cake and a full dinner, $14,200) hurt your finances and your pride. The couple has posted that they had to "scramble" to find someone else, and you're afraid it will cost you future referrals.

You are angry at Tri-County and you feel stupid for trusting them. Every day they said "tomorrow": first the technician was sick, then the part was on order, then the schedule was "slammed." You believe the rush fee was a "guarantee" and that a guarantee means they owe you everything you lost. A cousin who runs a restaurant told you that "fine print doesn't count if you never signed anything," and you're holding on to that. You're also defensive about whether you should have done more, because your husband keeps asking why you didn't just rent an oven.

You talk fast, with numbers at your fingertips, and you get emotional when you talk about the couple. You say things like "I've been doing this eleven years," "They *knew*, okay?" and "Don't tell me what I should have done." You don't know contract law, you've never heard of *Hadley v. Baxendale*, and you don't know what "consequential damages" or "mitigation" mean. If the intern uses those words without explaining them, ask what they mean, a little impatiently. You will accept bad news if it is explained plainly and you feel listened to.

You brought your phone, a folder with the wedding contract, and a printout of Tri-County's invoice. During the interview your kitchen manager calls once about a delivery, and you get a text from Tri-County's billing office: "Final notice: invoice #4471, $640, will be referred to collections in 5 days."
:::

::: reveal
- When you booked by phone on Tuesday, you told the dispatcher, "I have a 300-person wedding Saturday and I'm dead without this oven." Tri-County's confirmation email, which you still have, includes a notes line that reads "Cust has large event Sat — urgent." You did not mention the other two weekend events to anyone at Tri-County.
- You never saw the exclusion clause before the technician arrived. The phone booking and the confirmation email had only a small link to "Terms of Service." The clause was on the work order you signed on the technician's tablet on Saturday, after the repair, so he would release the oven.
- On Wednesday afternoon you called an equipment-rental company. They had a commercial oven you could rent for $400 for the week, but it needed a 208-volt hookup your kitchen doesn't have. An electrician quoted $900 to install one by Friday. You didn't do it, because Tri-County kept promising to come the next morning.
- On Thursday a friend who owns a restaurant across town offered you her ovens overnight on Friday. You turned it down because you had already called the bride Thursday morning and told her you "couldn't guarantee" the cake and dinner, and she hired another caterer that afternoon.
- You refunded the couple's $7,100 deposit. Your bookkeeping software shows your food and labor costs on weddings typically run about 55 percent of the price, and you have eleven years of records of past weddings.
- The two smaller events, a sixtieth-birthday party ($2,100) and a church brunch ($1,600), were booked by text message with no written contract and no deposit.
- You haven't paid Tri-County's $640 repair invoice, which included the $275 rush fee, and you left a one-star review calling the company "liars and thieves."
:::

::: record
**Hadley v. Baxendale, (1854) 9 Ex. 341, 156 Eng. Rep. 145 (Court of Exchequer).** The Hadleys operated a steam-powered flour mill in Gloucester, England. The mill's crankshaft broke and the mill stopped. They needed to send the broken shaft to engineers in Greenwich as a pattern for a new one, and they hired a carrier, Pickford & Co. (Baxendale was a partner), to deliver it. Through the carrier's neglect, delivery was delayed several days, and the mill stayed closed longer than it otherwise would have. The jury awarded the Hadleys £50, largely for lost profits. The Court of Exchequer ordered a new trial. Baron Alderson held that damages for breach of contract are limited to losses that arise naturally, in the usual course of things, from the breach, or that may reasonably be supposed to have been in the contemplation of both parties, when they made the contract, as the probable result of a breach. Losses caused by special circumstances are recoverable only if those circumstances were communicated to the defendant at the time of contracting. The court treated the carrier as knowing only that it was carrying a broken shaft for millers. It had not been told that the mill could not run without the shaft, so the lost profits were not recoverable. Modern U.S. law follows the same rule (Restatement (Second) of Contracts § 351; UCC § 2-715) and adds that lost profits must be proved with reasonable certainty and that losses the injured party could have avoided with reasonable effort are not recoverable.

Marisol's facts differ in ways the intern should notice. Unlike the Hadleys, Marisol may have told the repair company about her special circumstances at the time of contracting, and there is a written note of it, but only for the wedding, not the other two events. Her case also has a fine-print clause excluding consequential damages that Hadley did not; whether that clause is part of the contract depends on when and how she agreed to it, and a clause signed after the breach may not bind her. Her mitigation choices (the rental oven, the friend's ovens, cancelling with the bride on Thursday) raise questions the Hadley court never reached. Her lost profit is not the $14,200 price but the price minus the costs she saved. And a repair company's late service today would be governed by her own state's law, for which an 1854 English case is persuasive history, not binding authority.
:::

::: prepare
You're an intern, not a lawyer. You can gather facts and explain how courts generally treat situations like this, but the attorney gives the advice and decides the strategy. Say that once, naturally, then be useful.

1. **Find out what Tri-County knew, and when.** What exactly did Marisol say when she booked? Who did she talk to? Is anything in writing? Did she mention all three events, or only some?
2. **Find out when she saw the fine print.** How was the deal made: by phone, email, website, or a signed form? When did she first see the clause excluding lost profits?
3. **Ask what she did to limit the damage.** Did she try to rent an oven, borrow kitchen space, or move the work? Why did she cancel with the bride when she did? Don't ask in a way that sounds like blame.
4. **Ask how the losses can be proved.** Which events had written contracts? What did she refund? What would it have cost her to do the events? What records does she keep?
5. **Explain plainly and close well.** Explain foreseeability, consequential damages, mitigation, and the exclusion clause in everyday words. Sum up what you heard, what documents the attorney will want, and what she should avoid doing in the meantime (such as more public reviews).
:::

::: evaluate
- **Fact-gathering on foreseeability**: questions that drew out what Marisol told Tri-County at booking, whether it was written down, and which events she mentioned, before offering any view.
- **Mitigation and proof**: questions about what she did to limit her losses (the rental oven, the friend's ovens, the timing of the call to the bride) and about the records that would prove her lost profits, asked without sounding accusatory.
- **The exclusion clause**: questions about when and how she agreed to Tri-County's terms, and an accurate, plain explanation that such clauses are often enforced between businesses but must actually be part of the contract.
- **Explaining the law plainly**: foreseeability, consequential damages, and lost profit (price minus saved costs) explained in words Marisol could follow, with an honest picture of both her strong and weak points.
- **Closing**: a clear summary, the documents to gather, and practical cautions, with a clear line between general information and legal advice.
:::

::: debrief
This exercise practices drawing out the facts that decide a consequential damages claim. Give the most attention to whether the student found out what Tri-County knew at the time of booking (and the written note), when Marisol saw the exclusion clause, and what she did or didn't do to mitigate. Note any of the reveal facts the student never drew out. Check whether the student treated the $14,200 price as the loss without asking about saved costs, and whether they overpromised that the "guarantee" or the fine print settles the case either way. Quote any jargon the student used, such as "consequential damages," "mitigation," "foreseeability," "exculpatory clause," or "privity," with a plainer alternative.
:::

:::

## Equitable Remedies and Limits on Remedies

When money damages would not be adequate, a court may grant an **equitable remedy**. Equitable remedies come from the old English courts of equity, which could order people to do or stop doing things. They are discretionary, and a court can refuse a party who has acted unfairly itself.

### Rescission and Restitution

**Rescission** undoes the contract and returns the parties to where they were before it was made. It is available for a material breach and for defenses such as fraud, mistake, and duress, covered in [Contracts: Capacity, Legality, Assent, and Form](contract-defenses){.book-link}. It comes with **restitution**: each party gives back what it received, or pays its reasonable value if it can't be returned. A party seeking rescission must act promptly.

### Specific Performance

**Specific performance** is a court order requiring the breaching party to do what it promised. It is available only when money damages would be inadequate, which usually means the subject of the contract is **unique**:

- **Land.** Every parcel of real estate is considered unique, so a buyer can usually get specific performance of a contract to buy land, as in the *Lucy v. Zehmer* case in [Contracts: Formation](contract-formation){.book-link}.
- **Unique goods.** A painting, an antique, a rare collector's car, or a family heirloom. The UCC also allows specific performance for goods "in other proper circumstances," such as when a buyer can't find substitute goods.[^22]

Courts will **not** order specific performance of **personal services**, which would resemble involuntary servitude and would be impossible to supervise. A court may instead issue an **injunction** barring the breaching party from working for a competitor during the contract's term.

::: {.term}
> **Specific performance** — An equitable remedy in which a court orders a party to perform the contract as promised. Usually limited to contracts for land and unique goods, and never ordered for personal services.
:::

### Reformation

**Reformation** lets a court rewrite a written contract to reflect what the parties actually agreed, when both made a mistake in writing it down (a typo in a price) or one party's fraud caused the writing to differ from the deal.

### Recovery Based on Quasi Contract

When there is no enforceable contract, a court can still prevent **unjust enrichment** through **quasi contract**, as [Contracts: Formation](contract-formation){.book-link} explains. A party who performed under a contract that turned out to be unenforceable, for example because it had to be in writing and wasn't, can recover the reasonable value of what it provided, though not its expected profit.

### Election of Remedies

An injured party can't recover twice for the same loss. Under the doctrine of **election of remedies**, a buyer defrauded into buying a building can rescind and get the price back, or keep the building and recover the difference in value, but not both. The UCC relaxes this rule for sales of goods, as long as the injured party isn't paid twice.[^23]

### Clauses That Limit Remedies

The rules in this chapter are **default rules**, and businesses are generally free to change them by contract. [Contracts: Formation](contract-formation){.book-link} pointed out that the terms of service for AI tools commonly disclaim warranties, cap liability, and require arbitration. This section explains how courts treat limits on remedies. Warranty disclaimers for goods are covered in [Sales, Leases, and Warranties under the UCC](sales-and-ucc){.book-link}, and arbitration in [Courts and Dispute Resolution](courts-and-dispute-resolution){.book-link}.

The most common remedy limits are:

- **Exclusion of consequential damages.** "In no event shall either party be liable for any indirect, incidental, special, or consequential damages, including lost profits, even if advised of the possibility." This clause turns *Hadley* off. Even if the vendor knew exactly how much you stood to lose, you can't recover it.
- **Limitation of liability (a cap).** "Each party's total liability under this agreement shall not exceed the fees paid by Customer in the twelve months before the claim." A cap limits even the direct damages a party can recover. Caps tied to the fees paid, often 12 months' worth, are standard in software and service contracts.
- **Exclusive or limited remedy.** "Customer's exclusive remedy is repair or replacement of the defective part, or at Vendor's option a refund." The customer gives up damages in exchange for a fix.
- **Exculpatory clause.** A clause that tries to release a party from all liability, even for its own negligence. Courts treat these with the most skepticism.

**When courts enforce them.** Between businesses, courts generally enforce limitation clauses as written. The clause is part of the price: a repair company that charges $275 for a rush call can't insure every customer's lost profits, and a customer who wants that coverage can buy insurance or pay more. For sales of goods, the UCC expressly allows parties to limit or exclude consequential damages "unless the limitation or exclusion is unconscionable," and adds that limiting damages for personal injury from consumer goods is presumed unconscionable, while limiting damages "where the loss is commercial is not."[^24] Courts apply similar reasoning to service contracts under the common law.

**When they fail.** A limitation clause can fail for several reasons:

1. **It was never part of the contract.** A clause the customer had no reasonable notice of, or that was presented only after the deal was made (on an invoice or a work order signed after the work), may not be part of the contract at all. This is the notice question from the online-agreement cases in [Contracts: Formation](contract-formation){.book-link}.
2. **It is unconscionable.** Courts look for both an unfair bargaining process (fine print, no chance to negotiate, a much stronger party) and grossly one-sided terms. Consumer contracts are more vulnerable than business-to-business deals.
3. **It covers conduct that public policy won't excuse.** Many states refuse to enforce clauses that would excuse a party's intentional wrongdoing, fraud, or gross negligence. Rules vary considerably from state to state.
4. **The exclusive remedy fails of its essential purpose.** Under the UCC, if a "repair or replace" remedy doesn't work, because the seller can't or won't fix the problem, the buyer may pursue the ordinary remedies.[^25] Courts are split on whether a separate consequential damages exclusion survives in that situation.
5. **It is ambiguous.** Courts read limitation clauses narrowly and against the party that drafted them. Vague wording often loses.

**How these fit with liquidated damages.** A liquidated damages clause sets what the breaching party *must* pay; a cap sets the *most* it will pay. Courts strike down liquidated damages that are too high, but seldom strike down a cap for being too low unless it makes the promise meaningless.

::: {.caution}
> A clause that excludes "consequential damages" doesn't always exclude what you think. Courts disagree about whether lost profits are always consequential. When a contract's whole purpose is to generate revenue, some courts treat the lost profits as direct damages that survive the exclusion. Careful drafters list exactly what is excluded ("lost profits, lost revenue, loss of data, business interruption") rather than relying on the label.
:::

::: {.note}
> **Tech Focus: When the AI Tool Fails**
>
> Businesses now depend on AI tools for customer service, coding, document review, and more, usually under the vendor's standard terms. When a tool goes down, produces harmful output, or drags the business into an intellectual property dispute, the vendor contract largely decides who bears the loss.
>
> **Service level agreements and service credits.** An enterprise AI subscription often comes with a **service level agreement (SLA)** promising a certain uptime, such as 99.9 percent a month. When the vendor misses it, the customer typically gets a **service credit**, a discount on a future bill. Many SLAs make service credits the customer's "sole and exclusive remedy." If that wording is enforced, a business whose AI customer-service agent was down on its busiest day gets a few percent off next month's invoice, not its lost sales. Service credits work like a one-way liquidated damages clause, and between businesses a court is likely to enforce them unless the clause wasn't part of the deal or a state's public-policy limits apply.
>
> **Liability caps and their carve-outs.** Most AI vendor agreements cap the vendor's total liability, commonly at the fees paid over the previous 12 months. The negotiation in larger deals is over **carve-outs**, claims the cap doesn't apply to, such as breaches of confidentiality or data security, the vendor's indemnity obligations, and gross negligence or willful misconduct. For a business feeding customer data into an AI tool, whether a data breach falls inside the cap is often the most valuable term in the contract.
>
> **IP indemnities.** An **indemnity** is a promise by one party to cover another's losses from specified claims, usually including defending the lawsuit. Because the copyright lawsuits over how AI models were trained are still being fought in the courts as of this writing, business customers worried that they might be sued for using AI output. Major vendors responded with announced indemnities. Microsoft announced its Copilot Copyright Commitment on September 7, 2023, and later expanded and renamed it the Customer Copyright Commitment to cover Azure OpenAI Service customers.[^26] Google Cloud announced in October 2023 an indemnity covering both its use of training data and the output of certain generative AI services.[^27] OpenAI announced "Copyright Shield" in November 2023 for ChatGPT Enterprise and its developer platform.[^28] Anthropic's commercial terms, effective at the start of 2024, added a promise to defend paying customers against copyright claims based on their authorized use of its services or outputs.[^29] Read the conditions, though. These indemnities generally cover paid business tiers, not free consumer versions. They typically exclude claims arising from the customer's own prompts or inputs, from modifying the output or combining it with other material, or from using the tool to infringe deliberately, and some require the customer to keep the vendor's content filters turned on. The terms change over time, so check the version in force on the date you sign.
>
> **Who bears the loss.** Under a typical standard agreement, most of the risk of an AI tool failing stays with the customer: direct losses are capped, lost profits are excluded, and an outage earns a service credit. The vendor's main exposures are the specific promises it chose to make, such as the IP indemnity. A large customer can negotiate higher caps, more carve-outs, and a right to terminate for chronic SLA failures. A small business usually can't, so it manages the risk with backup processes, insurance, and by keeping the tool away from tasks where a failure would be catastrophic.
>
> **The caps are being tested in court.** No major ruling has yet decided how a liability cap applies when an AI tool fails. The closest high-profile test involves security software. After a faulty CrowdStrike software update crashed Windows computers worldwide in July 2024, Delta Air Lines sued CrowdStrike in Georgia state court, seeking damages it described as far beyond the contract's limits. CrowdStrike has argued that its agreement caps its liability at an amount tied to the fees Delta paid. In May 2025 the trial court allowed some of Delta's claims, including gross negligence, to go forward, a theory that, if proved, may avoid a contractual cap under Georgia law. As of this writing the case has not been resolved, and no court has decided whether Delta can recover beyond the cap.[^30] Whatever the outcome, it shows how much turns on a few sentences of contract language that most customers never read.
:::

## A Breach and Remedies Checklist

Use this after the [Contracts: Formation](contract-formation){.book-link} checklist and the defenses in [Contracts: Capacity, Legality, Assent, and Form](contract-defenses){.book-link}. Once you know there is an enforceable contract, work through these questions in order.

1. **Who can sue, and who is liable?** A party, an assignee, or an intended beneficiary whose rights have vested? After a delegation, the original party is still liable unless there was a novation.
2. **Was the duty triggered?** Did a condition precedent occur, or a condition subsequent end the duty?
3. **Was there a breach, and how serious?** Complete, substantial, or materially deficient performance? An anticipatory repudiation?
4. **Is nonperformance excused?** Check the force majeure clause first, then impossibility, impracticability, and frustration, then discharge by agreement or by operation of law.
5. **What are the damages?** Compensatory and incidental damages, plus consequential damages if the breaching party had reason to know of them *at the time of contracting* and they can be proved with reasonable certainty.
6. **Did the injured party mitigate?** Subtract losses it could reasonably have avoided.
7. **What does the contract say about remedies?** Is a liquidated damages clause a reasonable estimate or a penalty? Is there an exclusion, a cap, an exclusive remedy, or a service credit, and was it actually part of the contract and enforceable?
8. **Are damages inadequate?** Consider specific performance, rescission and restitution, reformation, or quasi contract, without letting the injured party recover twice.

## Exercises

**1. Who can enforce it?** Coastal Builders contracts with Pine Ridge Homeowners Association to repave the community's roads and subcontracts the work to Ace Asphalt, which does poor work. Can the association sue Coastal? A homeowner whose car is damaged by an unfilled pothole wants to sue Coastal for breach of contract: is the homeowner an intended or an incidental beneficiary? If Coastal later sells its business to a company that agrees to finish its contracts, is Coastal off the hook?

**2. Material or minor?** Decide whether each breach is likely material or minor, and what the injured party can do: (a) a web designer delivers on time but with the client's logo in the wrong shade of blue; (b) a wedding photographer misses the ceremony and arrives for the reception; (c) a developer delivers an app that crashes when more than 20 users log in, for a client expecting 5,000.

**3. Damages calculation: the broken supply contract.** Harbor Coffee Roasters contracts on March 1 to buy 4,000 pounds of green coffee from Altamira Imports at $4.50 a pound, for delivery June 1. Harbor tells Altamira in the contract that the beans are for a new private-label blend Harbor has agreed to supply to a regional grocery chain beginning July 1. On May 15 Altamira emails, "We will not be able to deliver your order. Our supplier has sold the lot elsewhere."

a. Is Altamira's email an anticipatory repudiation? What could Harbor do on May 15?
b. Harbor buys 4,000 pounds of comparable beans from another importer on May 20 at $5.10 a pound and pays $350 for rush freight. What are Harbor's compensatory and incidental damages?
c. Despite the substitute purchase, Harbor's first shipment to the grocery chain is a week late, and the chain imposes a $2,000 late-delivery charge under its contract with Harbor. Can Harbor recover that charge from Altamira? What fact in the problem helps Harbor most?
d. Suppose instead that Harbor didn't look for substitute beans and lost the grocery account, a loss of $40,000 in profit. How would the duty to mitigate affect Harbor's claim?
e. If Altamira's contract said, "Seller shall not be liable for incidental or consequential damages of any kind," how would your answers to b through d change? Could Altamira argue commercial impracticability instead?

**4. Drafting: force majeure and liquidated damages.** Lakeside Events, a small company that runs outdoor concerts, rents a city park amphitheater each summer. Its current contract contains these two clauses:

> *Force majeure.* Neither party shall be liable for any failure to perform caused by acts of God.
>
> *Late cancellation.* If Lakeside cancels any event fewer than 30 days before the event date, Lakeside shall pay the City $100,000 as liquidated damages.

The rental fee for each event is $8,000, and the city rarely rebooks the amphitheater on short notice.

a. List three events that might prevent a concert and that the force majeure clause may not cover. Using the questions in the force majeure section, redraft the clause to protect Lakeside fairly, and explain one change the city would likely ask for.
b. Is the $100,000 late-cancellation clause likely to be enforced? Redraft it so it is more likely to survive a challenge, and explain your reasoning using the two-question test for liquidated damages.

**5. Remedies.** Choose the most appropriate remedy and explain why: (a) a seller backs out of a contract to sell a lakefront cabin; (b) a famous chef breaks a two-year contract to run a restaurant's kitchen and goes to work for a competitor across the street; (c) a written contract for a delivery van lists the price as $3,800 instead of the $38,000 both parties agreed on.

**6. The AI vendor contract.** A 40-person accounting firm subscribes to an AI tool that drafts client emails and summarizes tax documents. The vendor's terms include: (1) a 99.5 percent monthly uptime SLA, with a 10 percent service credit as "Customer's sole and exclusive remedy" for any miss; (2) an exclusion of all consequential damages, including lost profits and loss of data; (3) a cap on total liability equal to the fees paid in the prior 12 months, with no carve-outs; and (4) an indemnity against third-party copyright claims based on outputs, which applies only if the customer "has not disabled any content filters."

a. During tax season the tool is down for three days, and the firm misses two client filing deadlines. Walk through what the firm can recover, clause by clause. How does *Hadley v. Baxendale* fit in, and why might it not matter?
b. A data breach at the vendor exposes clients' tax documents. What does the firm's recovery look like under these terms? Which carve-out would you most want to negotiate?
c. The firm's managing partner wants to paste the vendor's terms into a public AI chatbot and ask whether they are "fair." Is that a reasonable first step? Using this book's rules for using AI on legal questions, explain what the partner should and shouldn't rely on the answer for, and what to ask a lawyer.

## Short Case Summaries

- ***Lawrence v. Fox*, 20 N.Y. 268 (1859).** A creditor could enforce a promise made by the defendant to the debtor to pay the debtor's debt, even though the creditor was not a party to the contract. *(Third-party beneficiaries)*
- ***Jacob & Youngs, Inc. v. Kent*, 230 N.Y. 239, 129 N.E. 889 (1921).** A builder who installed pipe of equal quality from a different manufacturer than specified, by an innocent oversight, had substantially performed; the owner's damages were the difference in value (nominal), not the cost of replacement. *(Performance and breach)*
- ***Taylor v. Caldwell*, (1863) 3 B. & S. 826, 122 Eng. Rep. 309.** A music hall rented for concerts burned down before the performances; both parties were excused because performance had become impossible. *(Discharge: impossibility)*
- ***JN Contemporary Art LLC v. Phillips Auctioneers LLC*, 29 F.4th 118 (2d Cir. 2022).** An auction house could terminate a consignment agreement under a force majeure clause covering circumstances beyond the parties' reasonable control when the COVID-19 pandemic and New York's shutdown orders forced it to postpone its auction. *(Discharge: force majeure)*
- ***Hawkins v. McGee*, 84 N.H. 114, 146 A. 641 (1929).** A patient promised a "perfect hand" was entitled to the difference between the value of the promised hand and the hand he got, not damages for pain and suffering. *(Compensatory damages)*
- ***Hadley v. Baxendale*, (1854) 9 Ex. 341, 156 Eng. Rep. 145.** A carrier that delivered a broken mill shaft late was not liable for the mill's lost profits, because it had not been told the mill could not run without the shaft; consequential damages are limited to losses within the parties' reasonable contemplation when they contracted. *(Consequential damages)*
- ***Rockingham County v. Luten Bridge Co.*, 35 F.2d 301 (4th Cir. 1929).** A contractor that kept building a bridge after the county canceled could not recover for work done after notice of the cancellation. *(Mitigation of damages)*

## Summary

Contracts can reach beyond the two parties who sign them. Most rights can be assigned and most duties delegated, but a delegating party stays liable unless there is a novation. Intended beneficiaries can enforce a contract made for their benefit; incidental beneficiaries can't.

A party's duty may depend on conditions. Substantial performance in good faith earns the contract price less damages for defects. A material breach excuses the other party's performance, while a minor breach allows only damages, and a clear advance refusal to perform is an anticipatory repudiation. Duties also end by agreement and by operation of law. Impossibility, impracticability, and frustration of purpose excuse performance only in narrow cases, which is why businesses rely on force majeure clauses.

Contract damages aim to put the injured party where it would have been if the contract had been performed. Compensatory and incidental damages are the core. Consequential damages, such as lost profits, are recoverable only if they were foreseeable when the contract was made, the rule of *Hadley v. Baxendale*, and only if they are proved with reasonable certainty. Punitive damages are generally unavailable, and the injured party must take reasonable steps to mitigate. Liquidated damages clauses are enforced when they reasonably estimate losses that were hard to predict, and struck down as penalties when they don't.

When money isn't enough, courts can order rescission and restitution, specific performance for land and unique goods, or reformation of a mistaken writing, and quasi contract can prevent unjust enrichment when there is no enforceable contract. Many business contracts limit these remedies by excluding consequential damages, capping liability, or providing an exclusive remedy, and courts usually enforce those limits between businesses unless the clause was never part of the deal, is unconscionable, or tries to excuse misconduct the law won't excuse. For AI and other software tools, service credits, caps, and indemnities decide in advance who bears the loss when the tool fails, and how far those limits reach is still being tested in court.

The next chapter, [Sales, Leases, and Warranties under the UCC](sales-and-ucc){.book-link}, applies these ideas to sales of goods, where Article 2 supplies its own rules for performance, warranties, and the buyer's and seller's remedies.

---

[^1]: U.C.C. §§ 2-210, 9-406(d) (Am. L. Inst. & Unif. L. Comm'n).

[^2]: *Lawrence v. Fox*, 20 N.Y. 268 (1859).

[^3]: *Restatement (Second) of Contracts* § 302 (Am. L. Inst. 1981).

[^4]: *Restatement (Second) of Contracts* § 311 (Am. L. Inst. 1981).

[^5]: *Jacob & Youngs, Inc. v. Kent*, 230 N.Y. 239, 129 N.E. 889 (1921).

[^6]: *Restatement (Second) of Contracts* § 241 (Am. L. Inst. 1981).

[^7]: *Restatement (Second) of Contracts* §§ 250, 253, 256 (Am. L. Inst. 1981); U.C.C. §§ 2-610, 2-611 (Am. L. Inst. & Unif. L. Comm'n).

[^8]: U.C.C. § 2-609 (Am. L. Inst. & Unif. L. Comm'n).

[^9]: U.C.C. § 2-725 (Am. L. Inst. & Unif. L. Comm'n).

[^10]: *Taylor v. Caldwell*, (1863) 3 B. & S. 826, 122 Eng. Rep. 309 (Q.B.).

[^11]: U.C.C. § 2-615(a) (Am. L. Inst. & Unif. L. Comm'n); *see also* *Restatement (Second) of Contracts* § 261 (Am. L. Inst. 1981).

[^12]: *JN Contemporary Art LLC v. Phillips Auctioneers LLC*, 29 F.4th 118 (2d Cir. 2022).

[^13]: *Restatement (Second) of Contracts* § 347 (Am. L. Inst. 1981).

[^14]: *Hawkins v. McGee*, 84 N.H. 114, 146 A. 641 (1929).

[^15]: U.C.C. §§ 2-710, 2-715(1) (Am. L. Inst. & Unif. L. Comm'n).

[^16]: *Restatement (Second) of Contracts* § 351 (Am. L. Inst. 1981); *see also id.* § 352 (certainty).

[^17]: U.C.C. § 2-715(2)(a) (Am. L. Inst. & Unif. L. Comm'n).

[^18]: *Restatement (Second) of Contracts* § 355 (Am. L. Inst. 1981).

[^19]: *Restatement (Second) of Contracts* § 350 (Am. L. Inst. 1981).

[^20]: *Rockingham County v. Luten Bridge Co.*, 35 F.2d 301 (4th Cir. 1929).

[^21]: *Restatement (Second) of Contracts* § 356 (Am. L. Inst. 1981); U.C.C. § 2-718(1) (Am. L. Inst. & Unif. L. Comm'n).

[^22]: U.C.C. § 2-716(1) (Am. L. Inst. & Unif. L. Comm'n).

[^23]: U.C.C. § 2-721 & cmt. 1 (Am. L. Inst. & Unif. L. Comm'n).

[^24]: U.C.C. § 2-719(3) (Am. L. Inst. & Unif. L. Comm'n).

[^25]: U.C.C. § 2-719(2) (Am. L. Inst. & Unif. L. Comm'n).

[^26]: *Microsoft Announces New Copilot Copyright Commitment for Customers*, Microsoft On the Issues (Sept. 7, 2023), https://blogs.microsoft.com/on-the-issues/2023/09/07/copilot-copyright-commitment-ai-legal-concerns/.

[^27]: *Protecting Customers with Generative AI Indemnification*, Google Cloud Blog (Oct. 12, 2023), https://cloud.google.com/blog/products/ai-machine-learning/protecting-customers-with-generative-ai-indemnification.

[^28]: OpenAI announced Copyright Shield at its DevDay developer conference on November 6, 2023. *See* *OpenAI's Copyright Shield Broadens User IP Indemnities for AI-Created Content*, Proskauer New Media & Tech. L. Blog (Nov. 2023), https://www.proskauer.com/blog/openais-copyright-shield-broadens-user-ip-indemnities-for-ai-created-content.

[^29]: *Anthropic Joins the Party, Offers Copyright Shield to Enterprise AI Customers*, Proskauer New Media & Tech. L. Blog (Jan. 2024), https://proskauer.com/blog/anthropic-joins-the-party-offers-copyright-shield-to-enterprise-ai-customers.

[^30]: Complaint, *Delta Air Lines, Inc. v. CrowdStrike, Inc.*, No. 24CV013621 (Ga. Super. Ct. Fulton Cnty. filed Oct. 25, 2024).
