title: What software development can learn from military orders
date: 2026-12-15
tldr: A user story carries the work but not the reason for it, and at train scale the reason is lost in the handoffs. Six mission-command practices fit a scaled agile train without touching the story format.

A large software program tends to fail in a particular way.
The work is sliced into user stories, estimated, prioritised, and delivered.
Six months later the people building it can say what they are building but not why, and the people who asked cannot say whether the result is what they meant.

The failure is not in the story.
A story was designed as a token for a conversation, and in a small team the conversation carries the purpose.
At the scale of a modern program the conversation stops happening, and nothing replaces it.
That is the gap this article is about, and it is the gap that military orders were developed to close.

## What a user story is good for

A user story is a short statement of something a user wants, written in the form Mike Cohn popularised: "As a [type of user], I [need/want/am required] to [do something], so that [reason or benefit]" (Mountain Goat Software, user stories guide).
It is deliberately incomplete.
Ron Jeffries described three parts: card, conversation, and confirmation.
"The card does not contain all the information that makes up the requirement. Instead, the card has just enough text to identify the requirement, and to remind everyone what the story is" (Jeffries, "Essential XP: Card, Conversation, Confirmation", 30 August 2001).
Cohn's guide makes the same point: "That sentence is a reminder to have a conversation; the full requirement emerges through the conversation that follows".

That design works when the conversation happens.
Extreme Programming assumed a customer in the room, and with that customer present the card is a good index to a rich discussion.
It also fits the tools: a backlog of cards is cheap to sort, estimate, and prioritise, which is why the format survived.

## Where size breaks it

The Scaled Agile Framework organises large programs into Agile Release Trains: "a long-lived team of Agile teams" of 50 to 125 people working on one or more solutions (Scaled Agile, ART).
At that size there is no single room.
Intent moves through handoffs: product manager to product owner, epic owner to team, team to team, planning interval to planning interval (SAFe calls it a PI).
Each handoff drops something, and the first thing it drops is the reason.

The result is recognisable.
A team delivers exactly what the story says and misses the point.
A program ships every committed objective and the customer's problem is still there.
Nobody is lying and nobody is incompetent; the purpose simply did not survive the trip.

## What a military order is

An army has the same coordination problem at a larger scale, and has had two hundred years to work on it.
A commander cannot explain a plan to every soldier, and the plan will be wrong by the time it reaches them.
So the order separates what the force must achieve from how it will be done.

An order is "a communication—verbal, written, or signaled—that conveys instructions from superiors to subordinates", and the standard form has five paragraphs: situation, mission, execution, sustainment, and command and signal (*ADP 6-0, Command and Control*, July 2026, para 1-70).
The doctrine that governs it is called mission command; its German ancestor is *Auftragstaktik*.

"Mission orders are directives that emphasize to subordinates the results to be attained, not how they are to achieve them" (ADP 6-0, para 1-71).
The limit on the issuer is explicit: "Mission orders do not contain directives to a subordinate that dictate how a task is to be accomplished. That is the province of the subordinate" (ADP 6-0, para 1-73).

The durable part is the intent.
It is "a clear and concise expression of the purpose of the operation and the desired objective and military end state", and doctrine fills that in with three parts: the operation's purpose, its key tasks, and the conditions that define the end state (*ADP 6-0*, para 1-66; *FM 5-0, Planning and Orders Production*, November 2024, para 1-70).
The Marine Corps explains why it outranks the task: "Of the two, the intent is predominant. While a situation may change, making the task obsolete, the intent is more lasting and continues to guide our actions" (*MCDP 1, Warfighting*, 1997, p. 89).

Moltke the Elder had put the reason behind it a century and a half earlier: strategy is "a system of expedients" (in Daniel J. Hughes, ed., *Moltke on the Art of War*, 1993, p. 124).
Plans meet reality, and the person nearest the reality has the best information.
So the order pushes judgement down and pushes purpose up.

The obligation runs both ways.
"Mission tactics serves as a contract between senior and subordinate" (MCDP 1, p. 88): the senior supplies guidance and resources without prescribing the method; the subordinate acts within the intent without exceeding authority.
ADP 6-0 states the duty on the subordinate's side: "It is the duty of subordinates to exercise initiative to achieve their commander's intent" (para 1-45).

## What a scaled agile train already does

SAFe is one answer to the coordination problem, and it is closer to military practice than its critics allow.

PI Planning is "a cadence-based event for the entire ART that aligns teams and stakeholders to a shared mission and vision", typically two days every 8 to 12 weeks (Scaled Agile, PI Planning).
The output is a set of PI Objectives: "the business and technical goals that teams and trains intend to achieve in the upcoming PI", either committed or uncommitted (Scaled Agile, PI Objectives).
Inspect and Adapt closes each interval with a system demo, a measurement review, and a problem-solving workshop (Scaled Agile, I&A).

That is planning, briefing, and after-action review with better slides.
What is missing is the part Army doctrine is built around: making the purpose portable, and checking that it arrived.

## Habit one: intent above the plan

SAFe already uses the word.
Epics are "significant solution development initiatives", and "stakeholders must align on the intent and definition of the epic" (Scaled Agile, Epic).
It does not have the method.
SAFe asks for business and technical goals, and an objective that names a deliverable — "SSO for the enterprise tier" — is a task, not an end state.
The difference is easy to miss, because an objective scores the same either way at the end of the PI.

That three-part intent fits in six lines and can sit above any epic:

> **Purpose:** enterprise buyers must be able to keep our product behind their own identity provider.
>
> **Key tasks:** an administrator connects it without our help; existing accounts survive; a failed login is diagnosable.
>
> **End state:** a customer's IT administrator is live in under an hour, and we hold no password for those users.

The test is simple: if the work changes but this block does not, the block is intent.
If the block changes every time the backlog changes, it is a plan wearing a hat.

There is a second half to the habit.
ADP 6-0 expects subordinates to understand the commander's intent two echelons up (para 1-46).
Translated: a team should be able to say why its PI Objective matters to the portfolio, not only to its product owner.
Publishing that line costs one paragraph; nothing in the ceremony asks for it, so it does not happen.

## Habit two: name a main effort

Armies do not treat all objectives as equal.
A commander designates "a main effort", "a designated subordinate unit whose mission at a given point in time is most critical to overall mission success" (FM 5-0, para 1-38, drawing on ADP 3-0).
The main effort "is weighted with the preponderance of combat power", and supporting efforts get "the minimum assets necessary" (FM 5-0, paras 1-39 and 1-40).
The commander may shift the main effort when circumstances change.

SAFe asks for a set of objectives and a commitment to them.
It does not ask which one wins when two teams need the same architect in the same sprint, except through a dependency negotiation.
The answer is then settled by seniority or noise.

Naming a main effort per PI forces the trade into the open.
It also makes the risk explicit: the supporting objectives are deliberately under-resourced, and somebody accepts that risk in writing.
This is the part of mission command that costs a manager something, because it names a loser.
That is why it is the first habit to be dropped.

## Habit three: a backbrief before commitment

The army does not trust a briefing to have arrived.
After issuing an order, it runs a confirmation brief in which "subordinate leaders brief their understanding of the commander's intent, the specific tasks assigned and their purposes, and the relationship of tasks to other elements" (FM 5-0, para 5-184).
Acknowledgement of an order means "it has been received and understood" (FM 5-0, figure D-2), not merely opened.

PI Planning ends with a plan review and a confidence vote.
Both ask whether the plan is feasible: are the dependencies cleared, are the dates possible, does the train believe in it.
Neither asks a team to say, in its own words, what the point of its objectives is.

A backbrief does, and it takes five minutes per team.
The product owner and a developer tell the epic owner three things: the purpose as they understand it, the tasks they have taken, and the condition that will tell them it worked.
The epic owner listens for the sentence that has drifted.
Stephen Bungay's business version of the practice is the same: the backbrief is the main defence against the gap between what a leader meant and what a team understood (*The Art of Action*, 2011).
This is the cheapest check in the whole framework, because it happens before any code is written.

## Habit four: say what must be reported

An army limits reporting on purpose.
A commander's critical information requirement is "specific information identified by the commander as being essential to facilitate timely decision making" (FM 5-0, para 1-92), and doctrine keeps the list short so that people can remember and act on it.

A 125-person train has impediments, dependencies, and a sync meeting, but no agreed answer to the question that matters: what is bad enough to interrupt someone today?
Bad news then travels at the speed of the next ceremony.

The fix is a list of three to five report triggers, each tied to a decision, not to a status.
"Tell the RTE the same day if the end state is likely to slip by more than one sprint."
"Tell product management immediately if a dependency cannot be met inside the PI."
The list also says what not to report, which is the part that keeps it usable.

## Habit five: change is a new order, not a silent edit

Armies issue a fragmentary order "as needed to change or modify an order or to execute a branch or sequel" (FM 5-0, para D-10).
It is abbreviated, it refers to the base order, and it is a document with a date.
The original intent is still on the record, so a change can be seen as a change.

Software changes are silent edits.
A ticket is rewritten, an objective is reworded, and six weeks later nobody can reconstruct what was originally wanted or why.
The habit worth copying is small: when the purpose or end state changes, re-issue the intent block with a version and one line of reason; when only the tasks change, leave the intent alone.
That single rule makes intent drift visible, and it costs a minute.

## Habit six: compare the result with the intent

The US Army reviews training events by comparing what was supposed to happen with what happened, asking why they differed, and fixing what can be fixed (TC 25-20, *A Leader's Guide to After-Action Reviews*, 1993).
SAFe's Inspect and Adapt already does something close: it is "focusing on what has actually happened over the last PI rather than what was supposed to happen" (Scaled Agile, I&A).

That sentence is the tell.
The plan is deliberately dropped from the comparison, which removes the most useful question: was the intent right, and did the plan serve it?
A review that compares the result with the original end state will find errors of intent as well as errors of execution.

## What does not transfer

The obvious objection to all of this is that software teams are not armies, and it is correct.
The practices above are the ones that survive the difference; the rest should stay in the army.

**The authority.** An order assumes obedience and a commander who can compel. Software teams are supposed to be self-organising, and the Agile principles ask organisations to give teams "the environment and support they need, and trust them to get the job done" (Principles behind the Agile Manifesto, 2001). Import the content of intent, not the rank.

**The ceremony.** PI Planning already costs two days per train per interval. A five-paragraph order per ticket would add paperwork to the one place where the story format is genuinely efficient.

**The single commander.** An army gives each operation one accountable commander; a SAFe train has product management, a release train engineer, business owners, architects, and epic owners. If nobody owns the intent block, it becomes nobody's problem. The practice only works with a named author.

**The confidence that the format does the work.** Eitan Shamir's *Transforming Command* (Stanford University Press, 2011) compares the US, British, and Israeli armies and finds a widening gap between the German concept and what the three armies practise: the German method grew inside a particular education system, officer corps, and social structure. Copying the forms without that foundation produces the vocabulary without the behaviour. A train that adopts "intent" while tolerating no deviation has added a word, not a practice.

## How thin the evidence is

The evidence is thin on both sides.
Practitioners report that user stories and templates improve their productivity and the quality of their work, and the same study notes that, as of 2016, there was "no scientific evidence on the effectiveness of user stories" (Lucassen et al., REFSQ 2016).
No published controlled trial compares mission command with SAFe, and the evidence for mission command itself is historical and case-based rather than experimental.
The case here therefore rests on mechanism — a purpose that travels, and a check that it arrived — and on the Army's long experience, not on measurement.
What would turn it into measurement: two PIs of intent blocks and backbriefs on one train, compared with a second train on the same portfolio for rework, dependency breaks, and the number of objectives rewritten mid-PI.

## The minimal package

For a train that wants to try this without a reorganisation:

1. Write a purpose, key tasks, and end state for each epic, in six lines, with a named owner. Leave the stories alone.
2. Mark one PI Objective as the main effort and say what it takes from the others.
3. Add a five-minute backbrief per team at the end of PI Planning.
4. Publish three to five report triggers for the interval.
5. Version the intent block, and re-issue it only when the purpose changes.
6. At Inspect and Adapt, compare the result with the intent, not only with the plan.

None of that touches how teams write user stories.
All of it addresses the thing that breaks at scale: a purpose that was clear in one room and gone by the next.

## Verdict

A user story answers the question "who wants what".
At small scale that is nearly enough, because the answer to "why" is in the room.
At large scale it is not enough, and the missing answer is exactly what a military order puts in writing.

What the six practices have in common is that each costs minutes and none of them touches the backlog.
The expensive part is not writing the intent block.
It is the habit of checking that the purpose arrived, and that is the part worth paying for.

What would change this verdict: a train that publishes intent blocks and runs the backbrief, and still finds teams deciding against the epic owner's stated intent.
At that point the missing element is not information but trust, and no format supplies it.

How confident am I in the claims?

- That intent is the element most often lost in handoffs at train scale: about 85%.
- That these habits improve alignment in a SAFe train: about 70%.
- That they measurably improve delivery or throughput: about 30%. Alignment is easier to show than speed.
- That adopting the vocabulary without the trust does more harm than good: about 80%. Mission command is a contract, and a contract needs two willing sides.

## Sources

**Doctrine (primary)**

- US Department of the Army, *ADP 6-0: Command and Control*, 07 July 2026 (order and five-paragraph format, para 1-70; mission orders, paras 1-71 and 1-73; content of intent, para 1-66; disciplined initiative, para 1-45; intent two echelons up, para 1-46). [Original](https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN47032-ADP_6-0-000-WEB-1.pdf) · [Archived](https://web.archive.org/web/20261207201439/https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN47032-ADP_6-0-000-WEB-1.pdf)
- US Department of the Army, *FM 5-0: Planning and Orders Production*, November 2024, including Change 1 (mission statement and OPORD format, figure D-2; commander's intent, paras 1-69 and 1-70; main effort, paras 1-38 to 1-40; CCIR, para 1-92; confirmation brief, para 5-184; fragmentary order, para D-10). [Original](https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN44590-FM_5-0-001-WEB-3.pdf) · [Archived](https://web.archive.org/web/20261116022242/https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN44590-FM_5-0-001-WEB-3.pdf)
- US Marine Corps, *MCDP 1: Warfighting*, 1997 (mission tactics, pp. 87–88; commander's intent, p. 89). [Original](https://www.marines.mil/Portals/1/Publications/MCDP%201%20Warfighting.pdf) · [Archived](https://web.archive.org/web/20261208045444/https://www.marines.mil/Portals/1/Publications/MCDP%201%20Warfighting.pdf)
- US Department of the Army, *TC 25-20: A Leader's Guide to After-Action Reviews*, 30 September 1993 (no stable public copy; the HSDL copy is blocked to automated retrieval).

**History and business**

- Helmuth von Moltke, "Über Strategie" (1871), in Daniel J. Hughes (ed.), *Moltke on the Art of War: Selected Writings*, Presidio, 1993, p. 124. [Original](https://archive.org/details/moltkeonartofwar0000molt)
- Eitan Shamir, *Transforming Command: The Pursuit of Mission Command in the U.S., British, and Israeli Armies*, Stanford University Press, 2011. [Original](https://doi.org/10.1515/9780804777704)
- Stephen Bungay, *The Art of Action: How Leaders Close the Gaps Between Plans, Actions and Results*, Nicholas Brealey, 2011 (directed opportunism; briefing and backbrief). [Original](https://www.hachette.co.uk/titles/stephen-bungay/the-art-of-action/9781857885590/) · [Archived](https://web.archive.org/web/20260310185947/https://www.hachette.co.uk/titles/stephen-bungay/the-art-of-action/9781857885590/)

**SAFe**

- Scaled Agile, "PI Planning" (cadence-based event for the entire ART; two days every 8–12 weeks). [Original](https://scaledagileframework.com/pi-planning/) · [Archived](https://web.archive.org/web/20250203205247/https://scaledagileframework.com/pi-planning/)
- Scaled Agile, "PI Objectives" (goals for the upcoming PI; committed or uncommitted). [Original](https://scaledagileframework.com/pi-objectives/) · [Archived](https://web.archive.org/web/20241213233137/https://scaledagileframework.com/pi-objectives/)
- Scaled Agile, "Agile Release Train" (long-lived team of Agile teams; 50–125 people). [Original](https://scaledagileframework.com/agile-release-train/) · [Archived](https://web.archive.org/web/20250207115201/https://scaledagileframework.com/agile-release-train/)
- Scaled Agile, "Epic" (significant solution development initiative; stakeholders align on the intent). [Original](https://scaledagileframework.com/epic/) · [Archived](https://web.archive.org/web/20250202125337/https://scaledagileframework.com/epic/)
- Scaled Agile, "Inspect and Adapt" (system demo, measurement review, problem-solving workshop; focus on what happened rather than what was supposed to happen). [Original](https://scaledagileframework.com/inspect-and-adapt/) · [Archived](https://web.archive.org/web/20250102100439/https://scaledagileframework.com/inspect-and-adapt/)
- Scaled Agile, "System Demo" (integrated view of features; objective measure of progress). [Original](https://scaledagileframework.com/system-demo/) · [Archived](https://web.archive.org/web/20250102100433/https://scaledagileframework.com/system-demo/)

**Software**

- Ron Jeffries, "Essential XP: Card, Conversation, Confirmation", 30 August 2001. [Original](https://ronjeffries.com/xprog/articles/expcardconversationconfirmation/) · [Archived](https://web.archive.org/web/20261115044147/https://ronjeffries.com/xprog/articles/expcardconversationconfirmation/)
- Mike Cohn, user stories guide, Mountain Goat Software (template; "a reminder to have a conversation"). [Original](https://www.mountaingoatsoftware.com/agile/user-stories) · [Archived](https://web.archive.org/web/20261116163450/https://www.mountaingoatsoftware.com/agile/user-stories)
- Garm Lucassen, Fabiano Dalpiaz, Jan Martijn E. M. van der Werf and Sjaak Brinkkemper, "The Use and Effectiveness of User Stories in Practice", REFSQ 2016, LNCS 9619, pp. 205–222. [Original](https://link.springer.com/chapter/10.1007/978-3-319-30282-9_14) · [Archived](https://web.archive.org/web/20230113145608/https://link.springer.com/chapter/10.1007/978-3-319-30282-9_14)
- *Principles behind the Agile Manifesto*, 2001. [Original](https://agilemanifesto.org/principles.html) · [Archived](https://web.archive.org/web/20261210205158/https://agilemanifesto.org/principles.html)
