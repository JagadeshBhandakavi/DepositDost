# DepositDost

**A signed, photographed record of the flat on move-in day, so the deposit argument at move-out is already settled before it starts.**

Rental deposit protection for Indian tenants. Student Track project, Bangalore, December 2026.

---

## The problem

A tenant in India hands over six to ten months' rent before getting the keys. On a Rs 35,000 Bengaluru flat that is Rs 2.1 to 3.5 lakh. Nothing about the flat is written down in that moment: no photographs, no meter reading, no record of what was already broken.

Two years later the deduction list arrives. Repainting, labour, a month's rent for notice on a flat the tenant has already left. The tenant's only defence is memory, and the landlord has photos.

- Rs 1.26 lakh crore sits in deposits across six metros (NoBroker study, July 2026). Mumbai is Rs 41,156 crore of that, Bengaluru Rs 31,628 crore.
- In Bengaluru, past twelve months: 35% get the full deposit back, 40% lose money, 18% end up in a real dispute.
- 75% of Bengaluru tenants have turned down a flat they liked because the deposit was too large.
- 2.17 crore urban households rent (Census 2011, so a floor).

One case, reported by Livemint in September 2026: a tenant in Bidadi paid Rs 1.30 lakh, lived there two years, and got Rs 19,000 back. Rs 1.11 lakh was withheld for repainting, labour and a month's rent.

## The myth that keeps tenants quiet

Every blog about renting, and every notice template, says the law caps deposits at two months' rent. It does not.

The two-month cap comes from the Model Tenancy Act 2021, which is a draft law. States may copy it or ignore it, and only a few copied it. Tamil Nadu and Andhra Pradesh went with three months. Karnataka, Maharashtra, Delhi, Telangana and West Bengal passed no statutory cap at all.

So a tenant who quotes the cap at the counter has quoted nothing. The owner's lawyer needs one sentence to end it, and the tenant is back where they started, minus the fee.

That is why DepositDost is not a legal opinion. It is the record that makes one unnecessary.

## How it works

One tenancy, three moments, one file.

**1. MoveIn Record.** Ten guided minutes, room by room: the cupboard, the meter reading, the ceiling, the wall behind the bed. Each photo is dated and location-stamped. Both sides sign over OTP before they leave the flat. Output: a locked PDF that both parties keep and neither can edit later.

**2. Clause Truth.** The rental agreement is read against the state's actual law, clause by clause. It marks what is void, what is legal but unfair, and where the law will not help the tenant, so they can walk away before signing.

**3. Exit Settlement.** The landlord's deduction list is checked line by line against the move-in photos and against a wear table (paint is good for three years, appliances five to eight). The reply carries the relevant photos and one number to settle on.

DepositDost never holds the tenant's money and never goes to court for them. It ends the argument early, while everyone is still being polite. That is also why it works when the landlord never opens the app: his own OTP signature is the thing that binds the record, and the PDF is in both inboxes.

Price: Rs 499 once, at move-in, covering the whole tenancy. Operators (PG and co-living chains) pay Rs 40 per bed per month.

## State rule packs

Six packs are written. Each one holds the state's deposit cap status, the clauses that are void or unenforceable, the notice and refund timelines, and the letter template for that state.

| Pack | Deposit cap in state law | Note |
| --- | --- | --- |
| Karnataka | No statutory cap | Model Act not adopted. Bengaluru practice is six to ten months. |
| Maharashtra | No statutory cap | Model Act not adopted. |
| Delhi | No statutory cap | Rent Control Act governs, no two-month cap. |
| Telangana | No statutory cap | Model Act not adopted. |
| Uttar Pradesh | Three months | Adopted with a three-month cap. |
| Tamil Nadu | Three months | Adopted with a three-month cap. |

Next packs: West Bengal, Gujarat, Haryana, Punjab, Kerala, Rajasthan (all currently no statutory cap).

These packs are our reading of the statutes and rules, prepared with legal review planned before any letter ships. Nothing in this repository is legal advice.

## Stack

Next.js (mobile-first web app), PostgreSQL, S3-compatible object storage for photos, server-side OCR to read the agreement, state rule packs and the wear table held as plain data files, PDF generation for the signed report.

The verdicts are rule-based, not model-based. The OCR reads the contract; the rules file decides the answer. That means every rejection can be traced to a specific line of law, which matters if the landlord asks why.

## Roadmap

| Quarter | Milestone |
| --- | --- |
| Q1 | 500 tenancies, one co-living operator live |
| Q2 | 5,000 tenancies, first paying tenant cohort |
| Q3-Q4 | 25,000 tenancies, three cities, two more states |

Raising Rs 50 lakh for eighteen months: one engineer, one ops, legal review of every rule pack, the operator pilot, and runway.

## Status, honestly

Built: the guided capture flow, six state rule packs, the wear table, the settlement letter templates.

Not built yet: the Clause Truth reader in front of a live agreement, the operator dashboard, and the API for deposit-cover insurers. No legal review has been signed off, so no output is described as legal advice.

## Author

Jagadeshwara Bhandakavi, Bangalore. Solo founder, student. Building in the city where I can test it myself.

Contact: jagadeshwarabhandakavi@gmail.com
