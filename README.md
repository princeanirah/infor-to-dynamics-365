# Moving from Infor to Dynamics 365

How do you move a company onto a new ERP without stopping the trucks?

Larkmoor Kitchen Co. makes pots and pans, packs them, and ships them to big retailers. It runs on Dynamics 365. It just bought a company that makes baking pans. That one has a plant, a warehouse and a small custom shop, 140 people in all, and it runs on Infor SyteLine.

This is the plan to bring the plant and the warehouse over in eight months, from September 2027 to May 2028, and to leave the custom shop where it is for now.

## What the company does

| Step | What happens |
| --- | --- |
| **Make** | Sheets of metal are cut, pressed and coated, and the handles go on. Dynamics keeps the parts list, the production orders and what each pan cost. |
| **Pack** | Someone checks the glass lid, boxes the pan, and labels it the way that retailer wants. |
| **Ship** | The warehouse picks the order, loads the pallets and books the truck. The retailer gets a ship notice before the truck arrives. |
| **Get paid** | The invoice goes out when the truck leaves. A late or wrong shipment can bring a fine. |

The company it bought works the same way. So on the weekend we switch, we check stock, orders and labels before a single truck leaves.

## Eight months, one weekend

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/the-move-phone.png">
  <img src="images/the-move.png" alt="September, find out. October, decide. November, clean up. December, holiday orders. January, set up. February, try it. March, rehearse. April 28, load. May 1, live.">
</picture>

May 1 is a Monday, and April isn't the end of a quarter. Year-end comes eight weeks later, while the extra help is still at its strongest.

The AI helper in our [2027 plan](https://github.com/princeanirah/erp-operating-plan) waits. When the company buys a business, that comes first.

## What moves, and what stays

| What | What we do with it |
| --- | --- |
| **Customers, vendors and items** | Only what was used in the last two years: 1,310 of 2,140 customers, 420 of 980 vendors, 7,900 of 18,600 items. |
| **Stock** | Counted by hand on Saturday, April 29, then loaded. |
| **Open orders** | Every sales order and purchase order that is not finished. |
| **Unpaid invoices** | What customers owe us, and what we owe. |
| **Account balances** | Two years of monthly totals, not every entry. |
| **Old history** | Stays in a copy people can read but not change, for seven years. |
| **The custom shop** | Fifteen people who build pans to order. It is the hardest site to move and 6% of sales, so it stays on Infor for now. We look again in January 2029. |
| **22 custom screens and reports** | Dynamics already does 14. Nobody uses 5. We build 3. |

## What it costs

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/the-cost-phone.png">
  <img src="images/the-cost.png" alt="$470,000 before we go live, $150,000 for the six months after, and $124,000 held back. Together, $744,000.">
</picture>

The move is worth $242,500 a year, so it pays for itself in about 3 years. Turning off the old system is only $50,000 of that. The rest is buying together ($110,000) and not typing the same things into two systems ($82,500).

**What makes it grow**

| What goes wrong | What it costs, and what we do about it |
| --- | --- |
| **We go live a month late** | **$52,000**<br>The partner's team waits, and we pay for both systems. The second date is agreed before we need it. |
| **Bad data shows up late** | **$30,000**<br>So the first practice load is in November, not March. |
| **One more round of testing** | **$25,000**<br>Testers get the days off from their normal job, so a round finishes. |
| **We copy an old custom screen** | **$20,000**<br>Each. "We always did it this way" isn't a reason. |
| **The partner swaps a person** | **$10,000**<br>Someone who knows our system is always there. Anyone new overlaps for two weeks, and we split that cost. |

The ERP manager can approve the first $50,000 of extra cost, with the reason in writing. After that, it goes to the CFO and the CEO, with what we would drop instead.

## The weekend

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/the-weekend-phone.png">
  <img src="images/the-weekend.png" alt="Friday, April 28, stop. Saturday, count. Sunday, decide. Monday, May 1, ship.">
</picture>

Eight people each check one thing. One no, and we wait.

- Until Sunday at 3 p.m., going back is easy. Nothing in Infor has changed since Friday, so we unlock it and Monday is a normal day.
- After the first truck leaves on Monday, there is no going back. We fix it where it is.
- If the answer is no, we try again the weekend of June 2. If that is a no too, we wait until year-end is closed.

## The six months after

Orders and invoices break first, and customers see both. So the help is in the budget before we start: 600 hours, more than half of it in May and June. It ends when all four of these are true:

1. Two month-ends closed by business day 5.
2. 98.5% of retailer orders go through with no hands.
3. Thirty days with nothing that stops everyone.
4. Every open problem has a name and a date.

## What happens to the old system

The custom shop keeps using it, for $24,000 a year. The other two sites can only read it, and four people can look up seven years of history. Their connections are cut the same hour, because two systems that both take orders is how one order ships twice.

## If you want the detail

| Page | The question it answers |
|---|---|
| [How the move works](how-the-move-works.md) | Who owns what, what happens hour by hour, and where does every dollar go? |
| [If the old system is SAP](if-its-sap.md) | What changes, and what stays the same? |
| [The plan on six pages](moving-from-infor-to-dynamics-365.pdf) (PDF, best on a computer) | What does the whole plan look like, ready to print? |

My other projects cover the pieces around it: [proving no data got lost](https://github.com/princeanirah/d365-data-migration-lab), [running the ERP all year](https://github.com/princeanirah/erp-operating-plan), and [what it costs and who we pay](https://github.com/princeanirah/erp-budget-and-partners).

This is a sample. Larkmoor, the bakeware company and the numbers are made up. The process is the real one, and the license prices are Microsoft's list prices from December 2026.

## Who did what

I decide what gets built, I test it, and I stand behind it. AI tools like Claude help me draft scripts and documents. The decisions and the troubleshooting are mine.

Prince Anirah
