_Supply arrives in whole units. Demand does not._

## What management sees

A business runs as cycles inside cycles. Management decides what is committed. Team leads run the work against those commitments. The people do the work.

Management never does the work, and it never digs. It reads what the team leads commit and what they report. Since companies went online, it also reads what leaves a transaction: an order, an invoice, a closed ticket, a billed hour. Those records are good. Almost everything a business knows about itself is built from them.

Some of the load leaves no record at all. It has been the biggest relational problem in business since at least the day companies went online, and it is relational in both senses. It lives between people, the ones who decide and the ones who carry. And it lives between records, where no transaction reaches.

## The 0.2

Here is what it looks like on one team.

A platform team lead has four people committed. The work runs between 4.5 and 6.0 people's worth, most likely 5.2. At the most likely figure, the team is 1.2 people short.

The 1.2 splits in two. One whole person is a decision: hire one more and it moves. The other 0.2 is not. No headcount removes it. Four people leave the team 0.2 short, and five leave it 0.8 spare.

People come in whole people. Demand does not come in whole anything.

So the people carry the 0.2. They work above their rating, or work waits until it ages out. Neither leaves a transaction behind, so nothing built from transactions shows it to management.

## It can still be worked out

Management cannot see the 0.2. It can still work out how big it is.

Transactions cannot show it, so no calculation built on transactions finds it. The only one that works starts where the team lead stands: what was committed (four people), the whole unit it comes in (one person at a time), and the demand, given honestly as a range. That whole unit is the modulus, which is where process-modulus gets its name. Divide the demand by it, and what is left over is the part no decision reaches.

That is how management learns how busy the people are. It never learns it directly and never by digging. It works it out from figures the team leads already gave. And what stays unknown is smaller than people expect. The size of the gap is known. Only its split is missing: how much the people absorbed, and how much work waited.

## What a business files

process-modulus is an XML schema for writing this down. A filing is a business describing itself one layer at a time. A layer is a demand, the supply that meets it, and what the division leaves. 

The unit is a choice. The same team counted in people and counted in on-call weeks is two readings of one business, and their remainders land on different people.

What was committed, and what happened. Every supply is filed twice. The nameplate is what was committed, before the work. The jagged record is what happened, and its draw is what the supply actually served. Where the draw sits on the nameplate, the excess went unserved. Where it sits above, somebody absorbed it. Without the second record, a reader would take the commitment for what happened.

Whole units, and the time they run. Inside each of those, a supply divides two ways. In amount, it comes in whole units. The filing says who could change that unit: nobody (one person is one person), a counterparty, or the business itself. It also says who could hold a different number of them, and that answer is what makes a one-person shortfall a decision rather than a constraint. In time, a supply may run on a period and be live for only part of it. A shift line committed to 10 shifts a week is live 5 days of each week. Without that window, a reader would assume all seven days.

The demand is a range. It is filed as low, most likely, and high, with who stands behind it and what would narrow it. The platform team's narrows when support interrupts are time-recorded instead of estimated. A single figure would hide whether 5.2 is a measurement or a guess.

The fit. Every remainder lands in one of three places. It is clearance when the supply covers the demand wherever demand lands, interference when it falls short wherever demand lands, and transition when it depends on where demand lands. These are ISO 286's fit classes, the ones engineers use for a shaft in a hole, adopted as published. The platform team is in interference.

Who carries it? The filing names who hold the remainder, each with a share, in five kinds: booked, counterparty, customer, people and unrealized. Only booked leaves a transaction. 

The team working above its rating is people. The work that waited until it aged out is unrealized. Those two are the load nobody sees, and here they have names. The platform team files both, because its own slack says queued work survives a while and some of it ages out. Filing only people would say the team absorbed all of it.

A blank says which blank it is. None means somebody looked and there is nothing. Unmeasured means nobody measured it. Not applicable means the question does not arise here. An empty cell spells all three the same way, and the reader has to guess which one it meant. For the platform team, the size of the gap is worked out from the filing, and the split between the people and the waiting work is unmeasured. Nobody has measured the hours absorbed above the establishment, and the filing says so instead of writing a zero.

## Cycles nest again

Businesses nest. A group composes its members, and a holding composes the group. Each level is a cycle around the one below.

A composition is a filing too, signed by the parent. It says which of its members' layers are one layer, and what it removed so nothing counts twice. In the example filings, one member commissioned work from the other, and both filed it, honestly. The group removes it once. Both members counted the same physical shift line, so the group removes one whole line.

One cycle further up, the holding meets units that do not match. The US member counts GPUs and the holding counts GPU-hours. A month is 672 to 744 hours, so the conversion is itself a range, and so is every figure it converts.

A window is carried through a composition and never added. Each member's line is live 5 days a week. Added together, they would say the line runs 10 days a week. 

## The relational calculator

A validator checks the shape of a document. It cannot compare one element with another, or one document with another. Those rules need a calculator that works in relations.

So I used one. Postgres reads the filings themselves, with no extension and no superuser, and every rule a validator cannot reach is a query. Each query reads only what the documents filed. Like management, it never digs. What it knows of the people's load, it works out from the team leads' figures.

The queries walk one question at a time, each built on the one before: 

- How short is each layer, and is it short wherever demand lands?

- How much of the shortfall is a decision, and how much is left whatever anyone decides?

- What did each supply actually serve, and against what was committed?

- Who carried the gap?

- Can the shortfall at its worst go anywhere?

- What does a parent add up, and what does it take out?

- How do layers counted in different units meet?

- Is any layer reached two ways so that it counts twice up the chain of parents? No validator could check that one, even in principle.

The walk ends on the whole structure. One query lists every rule the schema states, how many rows it examined, and how many broke it. A rule that examined nothing still gets its row, so an empty column means something. Another lists every class of every classification. Each class is either exercised, reached by a document, or open, with the reason no document has reached it yet.

On the filings, nothing broke. Every rule has its row and every class has its standing. That is the proof, and anyone can run it again.

## Calibrated language

The part I care about most is the language.

Every word in process-modulus means one thing. A nameplate is what was committed. A draw is what was served. A remainder is what the division leaves, and the residue is the part no whole unit removes. A blank says which blank it is.

When the words are calibrated like that, a filing can go to another organization, which reads it and checks it with nothing from us. It holds across regimes too. The same four layers are filed in Portuguese by a microentity under Portugal's IES. An account code travels with the authority that defines it, because 6250 is one account in Spain's PGC and another in Sweden's BAS.

The receiver still decides. A filing does not tell anyone what to do. It tells them what is true and what nobody knows yet, without making them guess which is which. And the people carrying the 0.2 get a line of their own. It is not a transaction. It is a holder, people, with a share, or unmeasured, said plainly. That is what calibrated business language does. It lets a business say the true thing about the load nobody sees. 

process-modulus is open, in English and in European Portuguese

Originally published here: https://www.linkedin.com/pulse/load-nobody-sees-kenny-flegal-1jtfe/