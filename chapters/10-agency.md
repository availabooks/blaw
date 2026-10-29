---
_$_import: interview
---

::: {.learning}
Learning Objectives

::: {.objectives}
1. Define an agency relationship and distinguish employees from independent contractors.
2. Explain how agency relationships are formed: by agreement, ratification, estoppel, and operation of law.
3. Describe the duties agents and principals owe each other, including the agent's fiduciary duty of loyalty.
4. Determine when a principal is bound by an agent's contracts based on actual and apparent authority, and the liability of disclosed, partially disclosed, and undisclosed principals.
5. Apply *respondeat superior* and related doctrines to decide when a principal is liable for an agent's torts and crimes, and explain how an agency relationship ends.
6. Explain why an AI tool is not a legal agent, and how authority rules, UETA, and recent decisions are being used to decide when a business is bound by what its AI tools do and say.
:::
:::

A business can act only through people. A corporation can't sign a lease, drive a van, or answer a customer's question. Its officers, employees, and contractors do those things for it. Agency law decides when the business is bound by what those people say and do: when their contracts become the company's contracts, and when their mistakes become the company's bills.

A purchasing manager orders inventory the owner didn't want. A salesperson promises a discount nobody approved. A delivery driver runs a red light. In each case the question is the same: does the business pay?

Agency links the chapters before and after it. It draws on [Contracts: Formation](contract-formation){.book-link} and on negligence from [Torts and Product Liability](torts-and-product-liability){.book-link}, and it sets up [Employment and Labor Law](employment-law){.book-link} and [Business Organizations](business-organizations){.book-link}, where partners, officers, and managers are all agents. It also takes up a question left open in the contracts chapters: how far an AI tool can bind a company to a deal.

## Agency Relationships

The *Restatement (Third) of Agency* defines **agency** as "the fiduciary relationship that arises when one person (a 'principal') manifests assent to another person (an 'agent') that the agent shall act on the principal's behalf and subject to the principal's control, and the agent manifests assent or otherwise consents so to act."[^1] Three ideas do the work in that sentence: **consent** on both sides, action **on the principal's behalf**, and the principal's right of **control**.

No contract, payment, or document is required. A friend who agrees to pick up concert tickets for you is your agent for that errand. If the facts show consent, action for another, and control, the law treats it as agency whatever the parties call it.

::: {.term}
> **Agency** — A relationship in which one person (the agent) agrees to act on behalf of another (the principal) and subject to the principal's control.
>
> **Principal** — The person on whose behalf an agent acts.
>
> **Agent** — A person who agrees to act on behalf of a principal and subject to the principal's control.
>
> **Fiduciary** — A person who must act in another's interest, with loyalty and good faith, rather than in their own interest.
:::

### Employees and Independent Contractors

Agency law sorts the people who work for a business into two main groups.

An **employee** works under the employer's control over both *what* gets done and *how*. Courts still sometimes use the older term **master and servant**. The employer is liable for torts employees commit within the scope of their employment.

An **independent contractor** is hired to produce a result and controls the means. A contractor may or may not be an agent: a real estate broker negotiating for a seller is an agent but not an employee, while a plumber who fixes the office sink is neither. The key consequence is that a business is generally *not* liable for an independent contractor's physical torts.

::: {.term}
> **Independent contractor** — A person hired to accomplish a result who controls the manner and means of doing the work. The hiring business is generally not liable for the contractor's torts.
:::

### Telling Them Apart

Labels don't decide the question. A business can call a worker a "partner" or a "1099 contractor," and a court will still look at the actual relationship. In [*Nationwide Mutual Insurance Co. v. Darden*](https://www.courtlistener.com/opinion/112710/nationwide-mut-ins-co-v-darden/) (1992), the U.S. Supreme Court held that when a federal statute uses the word "employee" without really defining it, courts apply the common-law agency factors, led by the hiring party's right to control the manner and means of the work.[^2] The factors fall into a few practical groups:

| Factor | Points toward employee | Points toward independent contractor |
|---|---|---|
| Control over how work is done | Business sets hours, routes, methods, uniforms | Worker decides methods and schedule |
| Tools and equipment | Business supplies them | Worker owns them |
| Payment | Hourly or salary | By the job, with a chance of profit or loss |
| Length of relationship | Ongoing, indefinite | A defined project |
| Skill | Little special skill needed; business trains the worker | Specialized skill the worker brings |
| Part of regular business | The work is what the business sells | The work is outside the business's core activity |
| Other clients | Works only for this business | Offers services to the public |

No single factor controls. A courier who drives their own car but must wear the company's shirt, follow its app's routes, and work its shifts may still be an employee.

### Why Classification Matters

The label affects tort liability (*respondeat superior*, covered later, applies to employees), taxes (employers withhold income tax and pay Social Security, Medicare, and unemployment taxes for employees, and the IRS applies its own common-law control test), and nearly every employment statute, from minimum wage and overtime to workers' compensation and anti-discrimination law. Misclassification can mean back taxes, penalties, unpaid overtime, and claims by every worker in the same position.

### Gig Work and the ABC Test

App-based work has put heavy pressure on the line. Ride-hailing and delivery companies say their drivers are independent businesses that choose when to log on. Drivers and regulators say the companies control pricing, assignments, and ratings, and that driving is the companies' whole business. Some states use a stricter test for certain purposes. In [*Dynamex Operations West, Inc. v. Superior Court*](https://www.courtlistener.com/opinion/4493839/dynamex-operations-w-inc-v-superior-court-of-l-a-cnty/) (2018), the California Supreme Court, deciding a case brought by delivery drivers, adopted the **ABC test** for California's wage orders. Under it, a worker is presumed to be an employee unless the hiring business proves all three of the following:

- **(A)** the worker is free from the business's control in performing the work, both under the contract and in fact;
- **(B)** the work is outside the usual course of the hiring business; and
- **(C)** the worker is customarily engaged in an independently established trade or business of the same kind.[^3]

Part B is the hard one for courier companies: a courier delivering packages is doing the company's usual business. California wrote the ABC test into its Labor Code in 2019, with many exemptions.[^4] Voters then approved Proposition 22 in 2020, which lets app-based ride and delivery companies treat drivers as contractors if they provide certain benefits, and the California Supreme Court upheld it in 2024. Other states use an ABC test for unemployment insurance or wage laws.

Federal rules keep shifting. The Department of Labor adopted a multi-factor rule under the Fair Labor Standards Act in 2024, said in May 2025 it would stop applying that rule in its investigations, and in February 2026 proposed returning to an approach close to its 2021 rule, which stresses control and the worker's opportunity for profit or loss.[^5] As of this writing, the replacement had not been finalized.

::: {.caution}
> A signed "independent contractor agreement" and a Form 1099 don't make someone a contractor. They are evidence, but courts look at how the work is actually done. A business that controls a worker like an employee should expect to be treated as that worker's employer, for taxes, wage laws, and the worker's accidents.
:::

## Formation of Agency

Most agency relationships are created by agreement, but the law recognizes four ways to form one.

### By Agreement

Most agencies arise from an express agreement, such as an employment contract or a broker's listing agreement, or from an agreement implied by conduct.

**The equal dignity rule.** In many states, if the contract the agent will sign must be in writing under the statute of frauds (a sale of land, for example), the agent's authority must also be in writing. The statute of frauds is covered in [Contracts: Capacity, Legality, Assent, and Form](contract-defenses){.book-link}. The rule usually doesn't apply to an executive officer acting in the ordinary course of business, or when the agent signs in the principal's presence.

**Powers of attorney.** A **power of attorney** is a written document appointing an agent, called an *attorney-in-fact*, who doesn't have to be a lawyer. A *general* power covers all the principal's business; a *special* power covers specific acts, such as closing one sale. A *durable* power stays in effect if the principal becomes incapacitated. Many states have adopted the Uniform Power of Attorney Act, which makes powers durable unless the document says otherwise. Business owners often sign one so someone can run the company if they are disabled.

### By Ratification

A principal can create an agency after the fact by **ratifying** an act done on their behalf without authority, either expressly ("Yes, I'll honor that order") or by conduct, such as keeping and using goods an unauthorized agent bought. The principal must know the material facts and must affirm the entire transaction, not just the good parts. Ratification relates back: the act is treated as authorized from the start.

::: {.term}
> **Ratification** — A principal's approval, express or by conduct, of an act done on their behalf without authority, which makes the act binding as if it had been authorized.
:::

### By Estoppel

When a principal's words or conduct lead a third party to reasonably believe someone is the principal's agent, and the third party relies on that belief to their harm, the principal may be **estopped** (prevented) from denying the agency. The belief must come from the principal, not from the would-be agent. Agency by estoppel overlaps heavily with apparent authority, discussed below.

### By Operation of Law

Sometimes the law creates an agency without agreement. An employee who can't reach the employer in an emergency, such as a truck driver whose rig breaks down far from home, may have authority to authorize repairs. Some states treat a spouse as an agent for buying family necessities.

## Duties of Agents and Principals

Agency is a **fiduciary** relationship: the agent must act for the principal's benefit, not their own, in matters within the agency. The principal owes duties too, mostly contractual ones.

### The Agent's Duties

**Performance.** An agent must do what they agreed to do, with reasonable care and skill, or with the higher skill they claim, such as a licensed broker's.

**Notification.** An agent must tell the principal facts relevant to the agency. For this reason, what an agent learns about the business of the agency is generally treated as known to the principal.

**Loyalty.** The duty of loyalty is the heart of agency. An agent must not compete with the principal, secretly deal with the principal (for example, by selling the agent's own property to the principal through a straw buyer), act for a party with conflicting interests without the principal's informed consent, take secret profits or kickbacks, or misuse the principal's confidential information, during or after the agency.

In [*Tarnowski v. Resop*](https://www.courtlistener.com/opinion/1866348/tarnowski-v-resop/) (1952), a buyer hired an agent to investigate and negotiate the purchase of a route of coin-operated music machines. The agent did only a superficial investigation, misled the buyer about the business, and secretly took a commission from the sellers. After the buyer rescinded the purchase and got his money back from the sellers, he sued the agent too. The Minnesota Supreme Court held that the agent had to turn over the secret commission, because any profit an agent makes in the course of the agency belongs to the principal. It didn't matter that the buyer had already been made whole by the sellers. The agent was also liable for the buyer's other losses, including the costs of the earlier lawsuit.[^6]

**Obedience.** An agent must follow the principal's lawful, reasonable instructions, departing from them only in an emergency or when following them would be illegal.

**Accounting.** An agent must keep and account for the principal's money and property and must not mix it with their own (**commingling**).

### The Principal's Duties

The principal must pay the agreed or a reasonable **compensation** (unless the agent agreed to work free); **reimburse** expenses the agent reasonably incurs and **indemnify** the agent for losses suffered while acting within their authority; **cooperate**, for example by not selling through another broker after granting an exclusive listing; and provide **safe working conditions**, a duty now carried mostly by workers' compensation and safety statutes, as [Employment and Labor Law](employment-law){.book-link} explains.

### Remedies

A principal whose agent breaches can sue for damages, recover secret profits (as in *Tarnowski*), demand an accounting, rescind tainted contracts, and fire the agent. An agent whose principal breaches can sue for unpaid compensation, reimbursement, or indemnification. Courts won't order specific performance of an agency, because they won't force two people to keep working together.

## Contract Liability

When an agent signs a contract, who is bound? The answer turns on two questions: did the agent have **authority**, and did the third party know the agent was acting for a principal?

### Actual Authority

**Actual authority** is the authority the principal actually gave the agent. It comes in two forms.

**Express authority** is stated in words: "You can sign purchase orders up to $10,000." **Implied authority** is what is reasonably necessary to carry out the express authority, or customary for the position. A store manager has implied authority to hire clerks, buy ordinary stock, and pay the electric bill. Implied authority can't contradict express instructions: a manager told not to hire anyone has no implied authority to hire. When an agent acts with actual authority, the principal is bound.

::: {.term}
> **Actual authority** — Authority the principal gives the agent, either expressly in words or by implication.
>
> **Implied authority** — Actual authority that is not stated but is reasonably necessary to carry out the agent's express authority, or customary for the agent's position.
:::

### Apparent Authority

**Apparent authority** exists when a third party reasonably believes an agent has authority to act for the principal, and that belief can be traced to something the **principal** said or did.[^7] The agent may have no actual authority at all. The principal is bound anyway, because the principal created the appearance and the third party relied on it.

For example, a company gives a manager a title and for years lets her sign contracts with a supplier, then quietly tells her she can't sign anything over $5,000. The supplier, knowing nothing of the limit, takes her signature on a $20,000 order. The company is bound: its own conduct created the appearance, and secret limits don't bind third parties who don't know about them.

The appearance has to come from the principal, not just the agent. In [*Hoddeson v. Koos Bros.*](https://www.courtlistener.com/opinion/2090529/hoddeson-v-koos-bros/) (1957), a customer in a New Jersey furniture store paid $168.50 in cash to a man who acted like a salesman. The store had no record of the sale and said the man was an impostor. The court held that there was no apparent authority: an appearance of authority must be created by the principal's own manifestations, not only by the conduct of the supposed agent. The court suggested, though, that a store may owe its customers reasonable care to protect them from impostors on its sales floor, a separate theory of liability.[^8]

::: {.term}
> **Apparent authority** — The power of an agent to bind a principal when a third party reasonably believes, based on the principal's own words or conduct, that the agent has authority.
:::

::: {.tip}
> When a manager leaves or their authority shrinks, tell the vendors, customers, and banks they deal with. Apparent authority lasts until third parties have reason to know it has ended.
:::

Even without any authority, a principal becomes bound if it **ratifies** the agent's contract, as described above.

### Disclosed, Partially Disclosed, and Undisclosed Principals

The second question is what the third party knew.

- A **disclosed principal** is one whose existence and identity the third party knows ("I'm buying this for Acme Corp."). The principal is bound if the agent had authority, and the agent generally is not a party.
- A **partially disclosed principal**, which the *Restatement (Third)* calls an **unidentified principal**, is one whose existence the third party knows but whose identity they don't ("I'm buying for a client who prefers to stay anonymous"). The principal is bound, and the agent usually is too.
- An **undisclosed principal** is one whose existence the third party doesn't know; the agent appears to deal for themselves. Developers use undisclosed agents to assemble adjoining parcels without tipping off sellers. The agent is liable, and once discovered, so is the principal if the agent acted within actual authority.

The leading case on undisclosed principals is English. In *Watteau v. Fenwick* (1893), the owner of a beerhouse left its manager's name over the door and told him not to buy cigars on credit. The manager bought cigars on credit anyway from a supplier who thought he was the owner. When the supplier discovered the real owner, the court held the owner liable: buying such goods was what a manager of that business would usually do, and a secret limit couldn't defeat the claim.[^9] The case is controversial, because the supplier never knew a principal existed and so couldn't have relied on anything the principal did. The *Restatement (Third)* reaches a similar result more narrowly: an undisclosed principal who has notice that the agent may make such a deal, and doesn't take reasonable steps to warn third parties, can't use the agent's lack of authority as a defense.[^10]

::: {.term}
> **Undisclosed principal** — A principal whose existence the third party doesn't know when contracting with the agent.
:::

### When the Agent Is Personally Liable

An agent is personally liable when the principal was partially disclosed or undisclosed; when the agent acted without authority, which breaches an implied warranty of authority unless the principal ratifies;[^11] or when the agent personally guaranteed the deal. The practical lesson: sign as an agent. "Acme Corp., by Jordan Lee, Purchasing Manager" binds Acme. "Jordan Lee" alone may bind Jordan.

### Who Is Bound? A Chart

| Situation | Is the principal bound? | Is the agent bound? |
|---|---|---|
| Actual authority (express or implied), disclosed principal | Yes | No |
| Actual authority, partially disclosed (unidentified) principal | Yes | Usually yes |
| Actual authority, undisclosed principal | Yes, once discovered | Yes |
| Apparent authority only | Yes | No, but liable to the principal for exceeding authority |
| No authority, principal ratifies | Yes | No (ratification releases the agent) |
| No authority, no ratification | No | Yes, for breach of the implied warranty of authority |
| Undisclosed principal, agent exceeds authority, principal didn't warn | Possibly, under *Watteau*-type rules | Yes |

### E-Agents and Automated Systems

Many contracts are now formed by software, such as an inventory system that reorders stock automatically. The Uniform Electronic Transactions Act (UETA) calls such programs **electronic agents**: programs or other automated means used to start an action or respond to electronic records "without review or action by an individual."[^12] As [Contracts: Formation](contract-formation){.book-link} explained, UETA lets contracts form through electronic agents even when no human reviewed their actions. Despite the name, an electronic agent is not an agent in this chapter's sense; it is a tool, and a business is bound by what its tools do. The Tech Focus below takes up what happens when the tool does something its owner didn't intend.

## Tort and Crime Liability

An agent is always liable for their own torts. The question is whether the principal, usually the one with insurance, is liable *too*.

### Respondeat Superior

Under **respondeat superior** ("let the master answer"), an employer is liable for torts its employees commit within the scope of their employment, even if the employer hired carefully and forbade the conduct. This is **vicarious liability**. Courts justify it on several grounds: the employer controls the work, profits from it, and can spread the cost of accidents through insurance and prices rather than leaving it on an injured stranger.

::: {.term}
> **Respondeat superior** — The doctrine that makes an employer liable for torts its employees commit within the scope of their employment.
:::

### Scope of Employment

Everything turns on whether the employee was acting within the **scope of employment**. Courts traditionally ask whether the act was the kind of work the employee was hired to do, whether it happened substantially within the authorized time and place, whether it was meant at least partly to serve the employer, whether the employer supplied the instrument of harm (such as a vehicle), and whether the employer had reason to expect it.

The *Restatement (Third)* says an employee acts within the scope of employment when performing assigned work or engaging in a course of conduct subject to the employer's control, but not when acting within an independent course of conduct not intended to serve any purpose of the employer.[^13] That puts the employee's **intent to serve** at the center. As the featured case shows, some courts ask instead whether the harm was a characteristic risk of the business.

A prohibited act can still be within the scope. A driver told never to speed is still on the job when speeding on a delivery.

::: {.term}
> **Scope of employment** — The range of conduct, related to the work the employee was hired to do, for which an employer is liable under *respondeat superior*.
:::

### Frolic and Detour

Employees often mix personal business with work. Courts distinguish a **detour**, a minor deviation from the employer's business, from a **frolic**, a substantial departure for the employee's own purposes.

A driver who goes two blocks out of the way for coffee between stops is on a detour; the employer remains liable. A driver who takes the company van forty miles to a weekend party is on a frolic. In between, courts weigh how far, how long, for what purpose, and whether the employer could have expected it.

The harder question is when a frolic ends. Under the traditional rule, an employee **reenters** the scope of employment once they are reasonably close to the authorized route and again acting at least partly for the employer. A driver returning the company van to the depot after a personal errand may be back on the job, depending on the state.

::: {.term}
> **Frolic and detour** — The distinction between a minor deviation from the employer's business (a detour, still within the scope of employment) and a substantial departure for the employee's own purposes (a frolic, outside it).
:::

### Travel and Commuting

Under the **going-and-coming rule**, an employee commuting between home and a fixed workplace is generally outside the scope of employment. Exceptions cover employees whose job is travel (such as delivery drivers between stops), special errands for the employer, some commutes in company vehicles, and out-of-town business trips, where meals and some social activity may be within the scope. That last exception can reach a long way. In [*Fruit v. Schreiner*](https://www.courtlistener.com/opinion/1239557/fruit-v-schreiner/) (1972), an insurance salesman was required to attend his employer's sales convention, where socializing with other agents was part of the event. Late at night, after drinking with colleagues earlier in the evening, he drove to a bar looking for fellow agents, found none, and on the drive back was in a collision that left another man permanently disabled. The Alaska Supreme Court upheld the jury's finding that the salesman was acting within the scope of his employment. The employer had required attendance and expected the agents to mix, and the risk of an accident while doing so came with the convention.[^14]

### The Employer's Own Negligence

An employer can also be **directly liable** for its own negligence, without any need to show the employee was within the scope of employment: **negligent hiring** (hiring a driver without checking a drunk-driving record), **negligent supervision or retention** (keeping a driver on the road after learning they drank on the job), and **negligent entrustment** (handing keys to someone known to be unfit). Direct liability matters most when the employee was on a frolic.

### Intentional Torts, Misrepresentation, and Notice

Employers are less often liable for intentional torts, which rarely serve the employer, but a bouncer who uses excessive force is acting within a job that involves force. Many courts ask whether the conduct was foreseeable given the nature of the work. A principal is also liable for an agent's misrepresentations made within actual or apparent authority, such as a salesperson's lie about a used car's accident history. And a principal is charged with what its agent learns within the agency: if a store's maintenance worker is told about a spill, the store is on notice of it.

### Independent Contractors' Torts

A business is generally not liable for an independent contractor's torts. The exceptions are **inherently dangerous activities** such as blasting; **nondelegable duties**, such as a store's duty to keep its premises reasonably safe; **negligent selection** of an incompetent contractor; and **misclassification**, where the "contractor" is really an employee.

### Crimes

An employer is generally not criminally liable for an employee's crimes unless it authorized or participated in them. A business can be criminally liable, though, for crimes its agents commit within the scope of employment and at least partly to benefit the business. In [*New York Central & Hudson River Railroad Co. v. United States*](https://supreme.justia.com/cases/federal/us/212/481/) (1909), a railroad's assistant traffic manager paid illegal rebates to sugar shippers. The railroad argued that a corporation couldn't commit a crime. The Supreme Court disagreed and upheld the railroad's conviction, reasoning that a corporation acts only through its agents and that the law may hold it responsible for its agents' acts and intent within the scope of their authority.[^15] The rule remains the basis of corporate criminal liability, covered in [Criminal Law and Business](criminal-law-and-business){.book-link}.

## Featured Case: *Ira S. Bushey & Sons, Inc. v. United States*

**[*Ira S. Bushey & Sons, Inc. v. United States*](https://www.courtlistener.com/opinion/281031/ira-s-bushey-sons-inc-v-united-states/), 398 F.2d 167 (2d Cir. 1968).** The Coast Guard ship *Tamaroa* was in a floating drydock owned by Bushey, a private shipyard, for an overhaul. Late one night, a seaman named Lane returned from shore leave, in the words of the court, "in the condition for which seamen are famed." On his way back to the ship, he turned some wheels on the drydock wall that controlled valves for flooding the drydock's tanks. Nobody knows why he did it. The drydock flooded, and the ship slid off and damaged the drydock. Bushey sued the United States, the Coast Guard's employer.

The government argued it couldn't be liable, because Lane's act did nothing to serve the Coast Guard. Under the traditional "motive to serve" test, an employee acting purely for personal reasons is outside the scope of employment. The trial court held the government liable anyway, and the Second Circuit, in an opinion by Judge Henry Friendly, affirmed. The key points:

- **Motive to serve is not the test.** Lane plainly wasn't trying to help the Coast Guard. Judge Friendly concluded that the "motive" test was too narrow and didn't explain the cases.
- **The test is the characteristic risk of the enterprise.** The question is whether the employee's conduct was foreseeable in a broad sense: whether it was the kind of conduct that is characteristic of the employer's activities, so that it is fair to charge the employer with it. Sailors returning from shore leave in uncertain condition, and doing foolish things on the way back to the ship, are a risk that comes with running a ship. Lane was on the drydock only because the Coast Guard had put its ship there.
- **Personal life ashore is different.** Judge Friendly drew a line. If Lane had, for example, set fire to the bar where he'd been drinking, the government would not be liable. That kind of harm grows out of the sailor's personal life, not out of the risks of the Coast Guard's business. What happened on the drydock, where Lane was only because of his service, did grow out of those risks.
- **Not resource allocation.** Judge Friendly declined to rest the decision on an economic theory that liability would push the employer to take more precautions. He relied instead on a long-held sense of fairness: a business should not be able to disclaim responsibility for accidents that may fairly be said to be characteristic of its activities.

**Why this case:** It moves past the traditional "motive to serve" test to a modern rationale for employer liability based on enterprise risk. The facts are memorable and lead to good discussion.

**Discussion question:** Should employers pay for harm their employees cause when the employees are acting for their own reasons? Which business-planning or insurance choices does this rule encourage?

::: {.caution}
> *Bushey* doesn't mean an employer is liable for everything an employee does. Judge Friendly's own example, the bar fire, marks the limit: harm that grows out of the employee's personal life, rather than out of the risks the business creates, stays outside the scope of employment. *Bushey* is also a federal admiralty case. Many state courts still apply the traditional factors, and the *Restatement (Third)* keeps the employee's intent to serve the employer at the center of its test. Check which approach the relevant state follows.
:::

### Practice: Apply *Bushey* to a Courier's Bad Night

Employer liability is easy to state and hard to apply, because the answer depends on facts an owner may not think to mention: who controls the worker, what the vehicle was doing, and what the company knew. In this exercise your own AI assistant plays the owner of a delivery business whose driver hurt a pedestrian after a detour and a drink. You interview her as an intern at the company's insurance broker, then get a debrief on how well you drew out the facts and explained the law.

::: {.interview #driver-detour interviewee="Renee Kowalczyk, forty-eight, who owns a regional courier and delivery company (a fictional client)" learner-role="A business student interning in the risk-management department of an insurance brokerage this semester" place="A small meeting room at the insurance broker's office, with a conference phone and a box of donuts nobody has touched" date="October 14, 2026"}

::: situation
Six days ago, one of the drivers for Kowalczyk Courier & Delivery, Tyler Brandt, finished his last drop of the day, then took the company van on a detour to pick up a personal order and stopped at a bar for what he calls "one drink." Driving back toward the company's depot, he sideswiped a parked car and struck a pedestrian, who suffered a broken leg and a head injury and is still in the hospital. Police cited Tyler; his blood test results aren't back. Yesterday Renee received a letter from the pedestrian's lawyer naming both Tyler and the company. The broker places the company's commercial auto and general liability coverage, and the account manager has asked the intern to sit down with Renee, gather the facts before the claim is reported in full, and explain in general terms how employer liability works. Renee is hoping to hear that because Tyler is "technically a 1099 contractor," this is his problem, not hers.
:::

::: interviewee
You are Renee Kowalczyk, forty-eight, owner of Kowalczyk Courier & Delivery. You are not a real person. You started fourteen years ago with one minivan delivering pharmacy orders; now you run 19 branded vans and about 25 drivers doing same-day runs for pharmacies, auto-parts stores, and a medical lab. Margins are thin. Your husband, Dave, who handles maintenance, is recovering from knee surgery, so you're doing his job too, and your daughter starts college next fall.

Three years ago an accountant at a networking event told you that switching drivers to "1099" status would save payroll taxes and "take you off the hook" for their accidents. You did it for most drivers, including Tyler, who signed a two-page "Independent Contractor Agreement." You genuinely believe this means the company isn't responsible, and you get defensive if the intern suggests otherwise: "That was the whole point of the 1099 thing." You also believe that because Tyler was "off the clock" after his last drop and broke your rules, the company can't be blamed.

You like Tyler. He's twenty-six, reliable, good with customers, and you're angry at him and worried about him at once. You're worried about the pedestrian too; you sent flowers to the hospital and then wondered if you shouldn't have. You talk fast, with dispatch phrases like "last drop" and "back to the barn," and you cut off long explanations: "Okay, but bottom line." You trust the broker but bristle at anything that sounds like the insurer looking for a way out: "Are you guys going to cover this or not?"

You know nothing about agency law and have never heard of *respondeat superior*, *Bushey*, or "frolic and detour"; if the intern uses such terms without explaining them, you say, "In English, please." You don't volunteer facts that make you look bad, but you don't lie when asked directly.

During the interview your dispatcher calls about a van that won't start, and you take the call briefly ("Use the spare, put Marcus on the lab run"). Later a text arrives from Tyler: "Renee I am so sorry. Do I still have a job?" You read it aloud and ask the intern what you're supposed to say to him.
:::

::: reveal
- Tyler drives a van the company owns, with the company's logo on it, fueled with the company's gas card and insured on the company's commercial auto policy; drivers wear company polo shirts while working.
- Every driver must use the company's routing app, which assigns stops and shifts; Tyler has worked five days a week only for Kowalczyk Courier for over three years. He is paid by the stop, and his contractor agreement says he may decline routes and work for others, though he never has.
- Drivers must return vans to the depot every night; they aren't allowed to take them home. Tyler was driving back to the depot, about two miles away, on the normal route, when the crash happened.
- The written driver rules, which Tyler signed, forbid personal errands in company vans and forbid any alcohol before or while driving a company vehicle.
- The van's GPS log shows: last drop at 6:10 p.m.; a 20-minute detour to a store to pick up a phone Tyler had ordered; parked at a bar from 6:44 to 7:41 p.m.; the crash at 7:56 p.m.
- In practice, drivers often stop for food on the way back to the depot, and Renee has never objected; last month she texted Tyler, "Grab dinner on the way, just get the van back by 8."
- Last spring a dispatcher told Renee she smelled alcohol on Tyler at the end of a shift. Renee talked to him, he said it was mouthwash, and she let it go without writing anything down.
:::

::: record
**Ira S. Bushey & Sons, Inc. v. United States, 398 F.2d 167 (2d Cir. 1968).** A Coast Guard ship, the Tamaroa, was being overhauled in a floating drydock owned by Bushey, a private shipyard. Late one night a seaman named Lane, returning from shore leave drunk, turned some wheels on the drydock wall that controlled valves for flooding the drydock's tanks. The reason was never known. The drydock flooded, and the ship slid off and damaged the drydock. Bushey sued the United States. The trial court held the government liable, and the Second Circuit affirmed in an opinion by Judge Henry Friendly. The government argued that Lane's act served no purpose of the Coast Guard, so under the traditional "motive to serve" test it was outside the scope of employment. The court rejected the motive test as the controlling rule. It held that an employer is liable when the employee's conduct is foreseeable in the sense that it is characteristic of the employer's activities, so that it is fair to charge the employer with it; sailors returning from shore leave in poor condition and doing harm near the ship were a risk of operating a ship, and Lane was on the drydock only because of his service. The court said the result would differ for harm arising from the employee's personal life unrelated to the enterprise, for example if Lane had set fire to the bar where he had been drinking. Do not attribute any other specific examples to the opinion. The court declined to rest the decision on a resource-allocation theory of deterrence and relied instead on the sentiment that a business should not disclaim responsibility for accidents characteristic of its activities.

Renee's facts differ in ways the intern should notice. First, respondeat superior applies only if Tyler is an employee; the control facts (company van, uniform, routing app, assigned shifts, exclusive full-time work) point toward employee status despite the 1099 label, while per-stop pay and the freedom to decline routes point the other way. Second, the errand and the bar look like a frolic, but the crash happened after Tyler resumed driving the company van back to the depot on the normal route, as the company required, which supports reentry into the scope of employment, and Renee's tolerance of dinner stops makes some deviation foreseeable. Third, unlike Bushey, the instrument of harm was the employer's own vehicle, and the earlier alcohol report raises direct liability for negligent supervision or entrustment, which doesn't depend on scope of employment. Fourth, the written rules help but don't settle the matter, because a forbidden act can still be within the scope. Finally, Bushey is a federal admiralty decision; state law governs this accident, and many states use traditional scope factors or the Restatement (Third)'s intent-to-serve test, so Bushey is persuasive, not binding. Whether insurance covers the claim is for the insurer, not the intern, to decide.
:::

::: prepare
You're a risk-management intern at the broker, not a lawyer and not the insurance company's claims adjuster. You can gather facts and explain in general terms how employer liability works, but you can't tell Renee whether the company will be found liable or whether the claim is covered. Say that once, naturally, then be useful.

1. **Get the classification facts.** Who owns the van? Who sets Tyler's routes and hours? What does he wear? Does he work for anyone else? How is he paid? Renee will lead with "he's a 1099." Don't stop there.
2. **Reconstruct the timeline.** When was the last drop? Where did Tyler go, for how long, and why? Where was he going when the crash happened? Ask whether there's GPS or app data, and what the company's rules say about errands, alcohol, and returning vans.
3. **Ask what the company knew.** Has anyone raised concerns about Tyler before? Do drivers routinely make personal stops, and does management know?
4. **Explain the rules plainly.** Employers usually pay for employees' accidents on the job, even without fault. Courts look past the contractor label. A side trip may or may not end the job, and heading back to the depot may restart it. *Bushey* asks whether the harm is the kind of risk the business creates. Give the facts that help Renee as well as the ones that hurt.
5. **Close well.** Summarize what you heard, list the documents the broker and the insurer will want (the contractor agreement, the driver rules, the GPS log, the routing-app records, the police report), and tell Renee what not to do, such as discussing fault with the pedestrian's lawyer or deleting messages.
:::

::: evaluate
- **Classification facts**: questions that drew out who controls Tyler's work (the van, the uniform, the routing app, the shifts, exclusive work) and the facts on the other side (per-stop pay, freedom to decline routes), before reaching any conclusion about the 1099 label.
- **Timeline and policy facts**: questions that drew out the GPS timeline, the purpose of each stop, the required return to the depot, the written rules, and Renee's tolerance of dinner stops.
- **Direct-liability facts**: whether the student asked what the company knew about Tyler beforehand and drew out the earlier alcohol report.
- **Explaining the law honestly**: *respondeat superior*, frolic versus detour and reentry, and *Bushey*'s characteristic-risk idea explained in plain words, with the facts that help Renee given alongside the ones that hurt, and no promise about liability or coverage.
- **Closing**: a clear summary, a list of documents to gather, and practical cautions about what Renee shouldn't do.
:::

::: debrief
This exercise practices drawing out the facts that decide employer liability and explaining the rules without overpromising. Give the most attention to which reveal facts the student never drew out, especially the routing app and exclusive work, the required return to the depot, the dinner-stop text, and the earlier alcohol report, and to whether the student accepted the "1099" label at face value. Check whether the explanation of Bushey was accurate and balanced, and whether the student stayed within the role of a broker's intern rather than giving legal advice or a coverage decision. Quote any jargon the student used, such as "respondeat superior," "vicarious liability," "frolic," or "scope of employment," with a plainer alternative, such as "the company usually pays for accidents its employees cause while doing their jobs."
:::

:::

## Termination of Agency

### By Act of the Parties

An agency ends at the end of a stated term (or after a reasonable time), when its purpose is achieved, or by mutual agreement. Either party can also end it alone, the principal by **revoking** authority and the agent by **renouncing** it. Because agency rests on consent, each has the *power* to end it at any time, but not always the *right*: a principal who fires an agent before a fixed contract term ends still owes damages. The exception is an **agency coupled with an interest**, such as a lender's power to sell a borrower's equipment on default, which exists to protect the agent and can't be revoked by the principal.

### By Operation of Law

**Death or insanity** of either party ends the agency. Traditionally this happened instantly, even if the agent didn't know; the *Restatement (Third)* ends actual authority when the agent has notice of the principal's death.[^16] A durable power of attorney survives incapacity by design. **Bankruptcy** of the principal generally ends authority over property in the bankruptcy estate. **Impossibility**, such as destruction of the subject matter or a new law making the purpose illegal, ends it too, as can **changed circumstances** the agent should realize the principal wouldn't want them to act under.

### Notice to Third Parties

Ending an agency doesn't automatically end the agent's *apparent* authority. A principal should give **actual notice** (a letter, an email, a call) to third parties who dealt with the agent, and **constructive notice** (such as a notice in a trade publication) to others who may have known of the agency. A company that fires its purchasing manager without telling the regular suppliers may end up paying for orders placed after the manager left.

::: {.note}
> **Tech Focus: Can an AI Agent Bind the Business?**
>
> Businesses increasingly use "AI agents": software that doesn't just answer questions but takes actions, such as booking travel, buying supplies, negotiating prices with a supplier's software, or handling customer refunds. The marketing language calls these tools agents. The law, so far, does not.
>
> **AI is not a legal agent.** Agency is a relationship between persons, and an AI tool is not a legal person. The *Restatement (Third) of Agency* says it directly: "a computer program is not capable of acting as a principal or an agent as defined by the common law. At present, computer programs are instrumentalities of the persons who use them."[^17] An AI tool can't owe fiduciary duties, can't be sued, and can't be held to a warranty of authority. The words "at present" leave room for change, and some scholars argue that agency law should be extended to AI. For now, though, the law treats an AI agent as a tool, and that has one big consequence: the business that deploys the tool is generally responsible for what it does. There is no separate agent to blame.
>
> **Authority, by analogy.** Because the AI isn't a legal agent, the authority rules in this chapter don't apply to it directly. But courts and lawyers reason by analogy, and the analogies are useful for managers:
>
> - *Actual authority* maps onto what the business configured the tool to do: spending limits, approved vendors, the instructions in its setup, which accounts it can reach. When an AI purchasing tool buys within those settings, the business is bound, just as it would be by an employee acting within express authority.
> - *Apparent authority* maps onto what the business led the outside world to believe. A business that puts a chatbot on its website, labels it the company's assistant, and lets it answer pricing and policy questions has made a manifestation to customers. If a customer reasonably relies on the bot, the business will have a hard time saying the bot had no authority, just as a company that gives a manager a title and business cards can't rely on secret limits.
> - The hard cases are the ones where the tool goes beyond its settings, through a bug, a hallucination, or a customer's manipulation. With a human agent, the principal might escape a contract the agent had no authority to make, and the agent would be liable instead. With an AI tool, there is no agent to hold liable, so the loss falls either on the business or on the other party. Courts have had few chances to decide which.
>
> **UETA's rule for electronic agents.** As [Contracts: Formation](contract-formation){.book-link} explained, UETA lets contracts form through the actions of **electronic agents** even when no person reviewed them.[^18] The official commentary to UETA treats an electronic agent as a tool of the person who uses it, so that the person is bound by the tool's operations. That rule was written in 1999 for programs that follow fixed instructions. Whether it fits AI systems that make choices their owners didn't anticipate is an open question. UETA does give one protection that matters here: when an *individual* deals with a business's electronic agent and makes an error, the individual can avoid the effect of that error if the system gave no chance to prevent or correct it, the individual promptly gives notice, and they return or don't use anything they received.[^19] A business that lets customers transact with an AI agent should build in a confirmation step.
>
> **The chatbot that made a promise.** In [*Moffatt v. Air Canada*](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do) (2024), discussed in [Contracts: Formation](contract-formation){.book-link}, Air Canada's website chatbot told a customer they could apply for a bereavement fare after traveling, contrary to the airline's actual policy. The airline argued that the chatbot was responsible for its own actions. The British Columbia Civil Resolution Tribunal rejected that argument, holding that the chatbot was simply part of the airline's website and that the airline was responsible for all the information on it.[^20] The decision rested on negligent misrepresentation, not agency, and it came from a Canadian small-claims tribunal, so it binds no U.S. court. But its reasoning works like apparent authority: the airline put the bot in front of customers as its own voice, the customer reasonably relied on it, and the airline paid.
>
> **"The AI did it" is losing ground as a defense.** California has addressed the question by statute for civil lawsuits. Since January 1, 2026, a defendant that developed, modified, or used an AI system alleged to have caused harm can't defend by arguing that the AI acted autonomously.[^21] The defendant can still argue causation, foreseeability, and comparative fault. Agency theories are also being used to reach AI *vendors*. In *Mobley v. Workday*, a federal court in California allowed a job applicant to proceed on the theory that a software company whose AI screening tools rejected applicants could be liable as the employers' agent under federal anti-discrimination laws. As of this writing, that case is still being litigated and has not reached a final judgment. [Employment and Labor Law](employment-law){.book-link} returns to it.
>
> **What's unsettled.** No U.S. statute or appellate decision has squarely answered when a business is bound by a deal its AI agent made outside its instructions, or how risk is split when two companies' AI agents negotiate with each other. Until courts decide, the allocation will come mostly from contracts: the terms of service between the business and the AI vendor, the terms between the business and its customers, and payment-network rules. Managers should set hard limits on what an AI tool can spend or promise, require human approval above those limits, keep logs, and tell counterparties what the tool can and can't agree to. Telling outsiders about the limits is what defeats apparent authority, for human agents and, by analogy, for software.
:::

## An Agency Liability Checklist

For any fact pattern in which a business may be bound by what someone else did, work through these questions in order.

**For contracts:**

1. **Was there an agency?** Did the principal consent to the agent acting for it, subject to its control? If not, was there ratification or estoppel?
2. **Did the agent have actual authority?** Look for express instructions, then for implied authority that comes with the position. Did any express limit rule out implied authority?
3. **If not, did the agent have apparent authority?** Did the *principal* say or do something that led the third party reasonably to believe the agent had authority? Did the third party know of any limits?
4. **Did the principal ratify the deal?** Did it, knowing the facts, accept the benefits or affirm the contract?
5. **What did the third party know about the principal?** Disclosed, partially disclosed (unidentified), or undisclosed? That decides whether the agent is also a party.
6. **Is the agent personally liable?** Check for an undisclosed or unidentified principal, a lack of authority, or a personal guarantee.
7. **Was software involved?** If an automated system or AI tool made or accepted the deal, what was it configured to do, what did the business tell outsiders about it, and does UETA's error rule apply?

**For torts:**

1. **Is the worker an employee or an independent contractor?** Apply the control factors, and the ABC test if a state statute requires it. Ignore labels.
2. **Was the employee within the scope of employment?** Was the act the kind of work they were hired to do, within the authorized time and place, at least partly for the employer, or a characteristic risk of the business?
3. **Was it a detour or a frolic?** How far, how long, and for what purpose did the employee depart? Had they reentered the employer's business when the harm occurred?
4. **Is the employer directly liable?** Look for negligent hiring, supervision, retention, or entrustment.
5. **If the worker is a contractor, does an exception apply?** Inherently dangerous work, a nondelegable duty, negligent selection, or misclassification.
6. **Is there criminal exposure?** Did the agent commit a crime within the scope of employment and partly to benefit the business?

## Exercises

**1. Employee or contractor?** Classify each worker as an employee or independent contractor under the common-law factors, and say whether your answer would change under the ABC test:

a. A bakery hires a graphic designer, who runs her own studio and works for a dozen other clients, to design its new logo for a flat fee.
b. A courier company pays drivers by the stop. Drivers use their own cars but must wear company jackets, accept routes assigned by the company's app, and work at least four shifts a week.
c. A software company hires a programmer for "a six-month contract," renewed eight times. He works at the company's office, on its computers, under a team lead who assigns his tasks every morning.
d. A homeowner hires a roofer, who brings his own crew and equipment, to replace a roof for a quoted price.
e. A dental office hires a hygienist who works three set days a week, uses the office's equipment, and follows the dentist's procedures, but is paid on a Form 1099 at her request.

**2. Who is bound?** Morgan is purchasing manager for Delta Fixtures, with written authority to sign orders up to $25,000. Delta's CEO emails Morgan, "No more orders from Brightline Supply until further notice." Brightline, which has received dozens of orders signed by Morgan over three years, knows nothing of the email. Morgan signs a $15,000 order with Brightline. Is Delta bound? Would your answer change if the order were for $40,000? If Brightline had received a letter from Delta announcing the change? If Delta's warehouse accepted and used the goods?

**3. The secret principal.** A retail chain wants to open a store on a block where it needs three adjoining lots. It hires an agent to buy them in the agent's own name without revealing the chain's involvement. The agent signs a purchase contract for the first lot, and the chain then decides not to proceed. Can the seller enforce the contract against the agent? Against the chain? What would change if the agent had said, "I'm buying for a client I can't name"?

**4. Scope of employment.** For each situation, decide whether the employer is likely liable under *respondeat superior*, and whether it might be directly liable:

a. A pizza delivery driver, rushing to meet a 30-minute guarantee, runs a stop sign and hits a cyclist.
b. A hotel bellhop, angry at a guest who didn't tip, follows the guest to the parking lot and punches him.
c. A sales rep on an out-of-town trip drives a rental car from a client dinner to a nightclub and crashes on the way back to the hotel.
d. An office worker driving her own car to work in the morning rear-ends another car.
e. A security guard with a known history of violent outbursts, whom the company kept on after two complaints, assaults a shopper he suspects of shoplifting.

**5. Discussion.** Using *Bushey*'s characteristic-risk test and the *Restatement (Third)*'s intent-to-serve formulation, argue both sides of the following case: a warehouse employee, during a break, plays a prank on a co-worker by driving a forklift toward him, misjudges the distance, and injures a visiting vendor. Which test gives the vendor a better chance of recovering from the warehouse company? Which rule would you choose if you were a judge, and which would you prefer as the warehouse's owner?

**6. The AI purchasing agent.** A restaurant group sets up an AI purchasing tool to reorder kitchen supplies from approved vendors, with a limit of $2,000 per order. A vendor's sales chatbot, negotiating with the restaurant's tool, offers a "bulk discount" on 400 cases of cooking oil, and the restaurant's tool, misreading the unit price, accepts an order worth $19,000. The vendor ships. These facts are hypothetical.

a. The restaurant's tool isn't a legal agent. Under UETA and the authority analogies in the Tech Focus, explain the strongest argument that the restaurant is bound, and the strongest argument that it isn't.
b. Does UETA's error rule help the restaurant? Why or why not? (Consider who is an "individual" under that rule.)
c. Write two sentences the restaurant could add to its purchase-order terms, or tell its vendors, to reduce the risk of this happening again.
d. The restaurant's operations manager wants to paste the vendor contract and the tool's order logs into a public AI chatbot to ask whether the restaurant has to pay. Following the book's rules for using AI on legal questions, explain what the manager should do instead, and what the chatbot is and isn't useful for here.

## Short Case Summaries

- ***Nationwide Mutual Insurance Co. v. Darden*, 503 U.S. 318 (1992).** When a federal statute uses "employee" without a helpful definition, courts apply the common-law agency factors, with the hiring party's right to control the manner and means of the work at the center. *(Agency relationships: employees and contractors)*
- ***Dynamex Operations West, Inc. v. Superior Court*, 4 Cal. 5th 903 (2018).** For California wage orders, a worker is presumed to be an employee unless the business proves all three parts of the ABC test. *(Agency relationships: the ABC test)*
- ***Tarnowski v. Resop*, 236 Minn. 33, 51 N.W.2d 801 (1952).** An agent who took a secret commission from the sellers had to turn it over to his principal, and pay the principal's other losses, even though the principal had already recovered from the sellers. *(Duties of agents: loyalty)*
- ***Hoddeson v. Koos Bros.*, 47 N.J. Super. 224, 135 A.2d 702 (App. Div. 1957).** A customer who paid an apparent salesman, who turned out to be an impostor, couldn't rely on apparent authority, because the appearance of authority must come from the principal's own conduct. *(Contract liability: apparent authority)*
- ***Watteau v. Fenwick*, [1893] 1 Q.B. 346.** A tavern owner who did not disclose that he was a manager and not the owner bought cigars on credit, in violation of the real owner's instructions. The undisclosed owner was still liable for the purchase. *(Contract liability: undisclosed principals)*
- ***Fruit v. Schreiner*, 502 P.2d 133 (Alaska 1972).** An insurance salesman required to attend a sales convention, who crashed while driving back from looking for fellow agents at a bar late at night, was within the scope of his employment. *(Tort liability: business travel)*
- ***Ira S. Bushey & Sons, Inc. v. United States*, 398 F.2d 167 (2d Cir. 1968).** The government was liable for a drunken sailor's flooding of a drydock, because the conduct was a characteristic risk of the employer's enterprise, even though it served no purpose of the employer. *(Tort liability: scope of employment)*
- ***New York Central & Hudson River Railroad Co. v. United States*, 212 U.S. 481 (1909).** A corporation can be criminally liable for crimes its agents commit within the scope of their authority. *(Crime liability)*
- ***Moffatt v. Air Canada*, 2024 BCCRT 149 (B.C. Civ. Resol. Trib.).** An airline was liable for its website chatbot's misstatement of its bereavement fare policy; the chatbot was part of the airline's website, not a separate entity. *(Tech Focus)*

## Summary

Agency is a fiduciary relationship in which an agent agrees to act for a principal and subject to the principal's control. Employees are agents whose work the employer controls in detail. Independent contractors control their own methods, and the hiring business generally isn't liable for their torts. Courts decide which is which by looking at the actual relationship, with control at the center, and some states use a stricter ABC test that presumes workers are employees. Labels and tax forms don't decide the question.

Agencies are usually formed by agreement, but they can also arise by ratification, by estoppel, or by operation of law. The equal dignity rule requires written authority for an agent to sign contracts that must be in writing. Agents owe principals duties of performance, notification, loyalty, obedience, and accounting, and an agent who takes a secret profit must turn it over. Principals owe agents compensation, reimbursement and indemnification, cooperation, and safe working conditions.

A principal is bound by an agent's contracts made with actual authority, express or implied, and by contracts made with apparent authority, which arises from the principal's own words or conduct. A principal can also become bound by ratifying an unauthorized deal. Whether the agent is also bound depends on whether the principal was disclosed, partially disclosed, or undisclosed, and on whether the agent had authority. Software that forms contracts is treated as a tool of the business that uses it, and an AI system is not a legal agent at all, though courts and legislatures are only beginning to work out what that means when AI tools act beyond their instructions.

Under *respondeat superior*, an employer is liable for employees' torts within the scope of employment, even without fault of its own. Minor detours stay within the scope; frolics don't, though an employee may reenter it on the way back. *Bushey* asks whether the harm was a characteristic risk of the business, while the *Restatement (Third)* focuses on whether the employee was serving the employer at all. Employers can also be directly liable for negligent hiring, supervision, retention, or entrustment, and a corporation can be criminally liable for its agents' crimes. An agency ends by the parties' acts or by operation of law, but apparent authority can outlast it until third parties get notice.

The next chapter, [Employment and Labor Law](employment-law){.book-link}, takes up the employment relationship in detail: at-will employment and its limits, wage and hour laws, workplace safety, discrimination (including discrimination by AI hiring tools), and unions.

---

[^1]: *Restatement (Third) of Agency* § 1.01 (Am. L. Inst. 2006).

[^2]: *Nationwide Mut. Ins. Co. v. Darden*, 503 U.S. 318, 323–24 (1992).

[^3]: *Dynamex Operations W., Inc. v. Superior Court*, 4 Cal. 5th 903 (2018).

[^4]: Cal. Lab. Code § 2775.

[^5]: Employee or Independent Contractor Classification Under the Fair Labor Standards Act, 89 Fed. Reg. 1638 (Jan. 10, 2024) (codified at 29 C.F.R. pt. 795); U.S. Dep't of Labor, Wage & Hour Div., Field Assistance Bulletin No. 2025-1 (May 1, 2025); proposed rule announced Feb. 26, 2026, published in the Federal Register Feb. 27, 2026.

[^6]: *Tarnowski v. Resop*, 236 Minn. 33, 51 N.W.2d 801 (1952).

[^7]: *Restatement (Third) of Agency* § 2.03 (Am. L. Inst. 2006).

[^8]: *Hoddeson v. Koos Bros.*, 47 N.J. Super. 224, 135 A.2d 702 (App. Div. 1957).

[^9]: *Watteau v. Fenwick*, [1893] 1 Q.B. 346.

[^10]: *Restatement (Third) of Agency* § 2.06 (Am. L. Inst. 2006).

[^11]: *Restatement (Third) of Agency* § 6.10 (Am. L. Inst. 2006).

[^12]: Unif. Elec. Transactions Act § 2(6) (Unif. L. Comm'n 1999).

[^13]: *Restatement (Third) of Agency* § 7.07(2) (Am. L. Inst. 2006).

[^14]: *Fruit v. Schreiner*, 502 P.2d 133 (Alaska 1972).

[^15]: *N.Y. Cent. & Hudson River R.R. Co. v. United States*, 212 U.S. 481 (1909).

[^16]: *Restatement (Third) of Agency* § 3.07 (Am. L. Inst. 2006).

[^17]: *Restatement (Third) of Agency* § 1.04 cmt. e (Am. L. Inst. 2006).

[^18]: Unif. Elec. Transactions Act § 14 (Unif. L. Comm'n 1999).

[^19]: Unif. Elec. Transactions Act § 10(2) (Unif. L. Comm'n 1999).

[^20]: *Moffatt v. Air Canada*, 2024 BCCRT 149, ¶ 27.

[^21]: Cal. Civ. Code § 1714.46.
