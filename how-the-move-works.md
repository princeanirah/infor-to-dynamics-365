# How the move works

- [Month by month](#month-by-month)
- [Who owns what](#who-owns-what)
- [Three practice runs](#three-practice-runs)
- [The weekend, hour by hour](#the-weekend-hour-by-hour)
- [Where every dollar goes](#where-every-dollar-goes)
- [The six months after](#the-six-months-after)
- [What happens to the old system](#what-happens-to-the-old-system)

## Month by month

| When | What happens |
| --- | --- |
| **September**<br>Find out | What they run, what connects to what, and who knows how it works.<br>**Done when:** one list, with a name on every line. |
| **October**<br>Decide | What Dynamics already does, what we build, and what we leave behind.<br>**Done when:** all 22 custom pieces have an answer. |
| **November**<br>Clean up | Doubles, dead items and old names. Then the first practice load.<br>**Done when:** we know what failed, and why. |
| **December** | Holiday orders. Nobody at the plant has time to test, so nobody is asked to. |
| **January**<br>Set up | Copy our own setup into the new company, then change what is different.<br>**Done when:** one order goes from the retailer to the invoice. |
| **February**<br>Try it | Twenty people do their own jobs in it for two weeks. Finance closes a practice month.<br>**Done when:** every job was done by the person who does it. |
| **March**<br>Rehearse | The whole weekend against the clock, March 17 to 19. Then everyone is trained.<br>**Done when:** it all fits inside 60 hours. |
| **April**<br>Load | Setup goes in on Wednesday, April 19. The data loads the weekend of April 28.<br>**Done when:** eight people say yes. |
| **May**<br>Live | Monday, May 1. First truck out at 5 a.m. |

The setup and the three pieces we build go in on Wednesday, April 19, on a normal code night. The weekend only loads data, so nothing changes for the people closing Larkmoor's own month.

## Who owns what

| Who | What is theirs |
| --- | --- |
| **CFO** | Pays for it, and settles what two departments can't. |
| **ERP manager** | The plan, the money, the partner, and the calls. |
| **Finance controller** | Balances and unpaid invoices. |
| **Their plant manager** | Items, stock and shipping. |
| **Customer service lead** | Customers and open orders, in F&O and CE. |
| **ERP admin** | Environments, the practice loads and the weekend. |
| **Two developers** | The three pieces we build, and what connects to them. |
| **EDI specialist** | The retailers, one at a time. |
| **Security analyst** | Who can see what, and the license each person needs. |
| **Microsoft partner** | Loads the data with us, and brings the people we don't have. |

Every kind of data has one owner, and it is someone who uses it. IT loads the data. IT doesn't decide what is right.

## Three practice runs

| When | The question |
| --- | --- |
| **November** | **Does the data load?**<br>Only our team and the partner. |
| **February** | **Can people do their day?**<br>Twenty people, two weeks, and one practice month-end. |
| **March 17 to 19** | **Can we do it in one weekend?**<br>Everyone, against the clock. We plan for 36 hours and we have 60. |

[Microsoft says](https://learn.microsoft.com/en-us/dynamics365/guidance/implementation-guide/prepare-go-live-cutover-strategy) to practice the switch several times, with the same data, tools and people, until it goes smoothly.

Everyone does their own job in the practice system twice before April. Two people at each site learn it first, and they are who the others ask.

## The weekend, hour by hour

On Wednesday, April 26, we ask if we should start at all. Then, in Central time:

| When | What happens |
| --- | --- |
| **Friday**<br>5 p.m. | The last truck leaves. Infor is locked for these two sites, so they can read it but not change it. We save a full copy. The custom shop keeps working. |
| **Friday**<br>8 p.m. | Customers, vendors and items were loaded the week before. Tonight only the changes go in. |
| **Saturday**<br>7 a.m. | Both sites count their stock. Stock and open orders load as each count is signed. |
| **Saturday**<br>6 p.m. | Unpaid invoices load, both ways. The totals match Infor to the cent, or we stop and find out why. |
| **Sunday**<br>9 a.m. | People check their own work against Infor. Not IT. |
| **Sunday**<br>3 p.m. | Go, or no-go. |
| **Sunday**<br>5 p.m. | EDI, bank files and label printers switch over. Off in the old system first, then on in the new one, so no order comes in twice. |
| **Monday**<br>5 a.m. | The first shift ships. |

April closes in Infor, by the people who know it. The balances move once the controller signs them.

**Sunday at 3 p.m., eight people say yes or no**

| What has to be true | Who says so |
| --- | --- |
| The stock is counted and loaded at both sites | **Their plant manager** |
| Every open order is there, and the count matches | **Customer service lead** |
| What we owe and what we are owed match to the cent | **Finance controller** |
| F&O and CE show the same customers | **ERP admin** |
| Everyone who works Monday can sign in | **Security analyst** |
| Labels and invoices print at both sites | **Warehouse lead** |
| Every retailer passed its test in UAT | **EDI specialist** |
| Every shift on Monday has a name to call | **ERP manager** |

## Where every dollar goes

| What we pay for | What it costs |
| --- | --- |
| **Microsoft partner, before May 1**<br>1,200 hours at $250 | $300,000 |
| **Add-ons and connections**<br>EDI, sales tax, bank files and labels for the new sites | $48,000 |
| **Scanners and printers**<br>Both sites | $36,000 |
| **Training, travel and cover**<br>Cover means paying someone to do a tester's normal job | $54,000 |
| **Licenses before May 1**<br>February to April | $21,000 |
| **A copy of the old system**<br>Seven years of history, to read only | $11,000 |
| **Microsoft partner, six months after**<br>600 hours at $250 | $150,000 |
| **Held back**<br>One dollar for every five we plan to spend | $124,000 |
| **Everything but salaries** | **$744,000** |

64 of the 125 people at the two sites sign in to Dynamics. Their licenses cost $7,000 a month. After the move, the new sites cost $126,000 a year to run, custom shop included, against $176,000 now.

## The six months after

| When | What the help looks like |
| --- | --- |
| **May**<br>200 hours | Someone stands on the floor at both sites. Two calls a day. |
| **June**<br>140 hours | One call a day. The first year-end close, with the partner on the phone. |
| **July**<br>100 hours | Three calls a week. The small fixes people asked for go in. |
| **August to October**<br>160 hours | One call a week, then the normal support line. |

If something breaks at night, it follows the same rules as [the rest of the year](https://github.com/princeanirah/erp-operating-plan/blob/main/roadmap-support-90-days.md#when-it-breaks).

## What happens to the old system

- **The custom shop keeps using it.** It costs $24,000 a year. We look again in January 2029.
- **The other two sites can only read it.** From Friday night, April 28. Everyone but four people loses access on October 31.
- **Seven years of history stay readable.** Our controller and our auditors asked for seven. Four people can look things up.
- **Their connections are cut the same hour.** EDI, bank files and printers. Two systems that both take orders is how one order ships twice.
- **We ask what we still own.** Before we stop paying for support, Infor tells us in writing what we can still use, and for how long.

## Before you use this at a real company

- Eight months works because Dynamics is already running and most of the setup gets copied. A company starting from nothing needs longer.
- The prices and hours are made up, except Microsoft's license prices. The $250 an hour is what Microsoft partners commonly charge.
- Seven years is what this company's auditors asked for. Ask yours.
- Look at your own calendar before you pick the weekend: closes, year-end, and the months your customers buy the most.

Back to [Moving from Infor to Dynamics 365](README.md). Larkmoor Kitchen Co. is a made-up company. The process is the real one.
