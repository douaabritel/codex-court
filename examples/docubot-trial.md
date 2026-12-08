# Should DocuBot build employee search next?

DocuBot is a chatbot that answers employees’ questions using company documents and shows where each answer came from. In this fictional scenario, one developer has 10 workdays. Should she spend them improving those answers or build a feature that helps employees find the right colleague to ask?

## What the trial changed

The original plan was to build employee search first and run a two-week pilot. The trial surfaced a problem with that plan. If few people used the pilot, the developer wouldn’t know whether employees rarely needed help finding a colleague or whether the search had too few useful profiles.

All six jurors voted **REVISE**. The judge suggested asking engineers for recent examples of when they struggled to find the right colleague and checking whether volunteers’ profiles cover those topics. If both checks pass, run the pilot. Otherwise, spend the 10 days improving document search and citations.

Codex Court ran the trial below using the fictional scenario.

## Fictional user prompt

Put my next DocuBot milestone on trial. I have one developer and 10 workdays. Should I make semantic employee search the main milestone and run a two-week read-only pilot with one 30-person engineering team, or improve document retrieval and citations first? DocuBot already answers document questions with citations. Employee search works on synthetic profiles. A team lead is willing to recruit, but there is no approved directory feed, query log, or evidence of how often engineers struggle to find expertise. Staff would opt in to sharing work topics visible to pilot participants. No private data would be used. The team already uses Teams.

## Neutral brief

Proposition: prioritize semantic employee search and run the stated pilot. Alternative: improve document retrieval and citations first. The prompt supplies the existing workflow, prototype, willing lead, and constraints. Actual demand, profile coverage, search quality with real inputs, Teams friction, and the incremental value of improving document Q&A are unknown. All case facts are fictional.

## Prosecution opening

Spend the 10 developer days improving document retrieval and citations in the DocuBot workflow that already exists. The synthetic prototype demonstrates the concept, while a willing team lead gives us a path to recruitment. A two-week pilot still depends on enough engineers opting in with useful work topics and enough genuine expert-finding questions arising to evaluate the search. The main uncertainty is whether those questions recur often enough to make employee search the main milestone.

## Defense opening

Make semantic employee search the milestone and use the two-week, read-only pilot to learn whether engineers actually turn to it when they need expertise. The existing prototype and a team lead willing to recruit give one developer a credible starting point for a 10-day build, provided the pilot can use a small set of volunteered work topics shared with participants’ consent. Measure whether engineers use it for real questions and whether the results help them find someone they can contact. The main uncertainty is demand: we have no evidence that expert-finding happens often enough, or is hard enough in Teams, to justify prioritizing it over better document retrieval and citations.

## Prosecution rebuttal

The opt-in pilot could test the idea, but making employee search the main milestone commits the developer before the team has shown that it faces a recurring problem. With no approved directory feed, low pilot usage could reflect thin profile coverage, friction alongside Teams, or infrequent need. Improve document retrieval and citations first, and ask the willing team lead to collect recent real examples of engineers struggling to find an expert.

## Defense rebuttal

Use the willing lead to check opt-in coverage and collect recent, concrete examples of expert-finding before committing the bulk of the 10 days. If both checks pass, the pilot can show whether search helps engineers reach someone on real tasks. Sparse use would leave demand unresolved and give the maintainer a reason to hold off on a wider rollout.

## Independent ballots

| Lens | Ballot | Reason | What would change the vote |
|---|---|---|---|
| Customer | REVISE | Two weeks may yield too few real requests to show value. | Recent struggles to find expertise in Teams and opt-in profiles that cover those topics. |
| Engineer | REVISE | The 10-day build commitment comes before confirming usable inputs and recurring needs. | Concrete cases and enough relevant opt-in profiles to build and evaluate the pilot. |
| Operator | REVISE | Sparse use could reflect either infrequent demand or thin coverage. | Recurring cases and volunteer coverage before committing most of the milestone. |
| Accountant | REVISE | A quiet pilot could consume most of the developer budget and leave demand unresolved. | Multiple real cases and coverage for the topics those cases required. |
| Statistician | REVISE | Usage counts alone give no denominator for how often an expert was needed. | Document recurring cases and topic coverage, then count real opportunities, searches, and successful contacts. |
| Risk reviewer | REVISE | Unknown demand and profile coverage make an inconclusive pilot costly. | Recent slow or unresolved cases across several engineers and opt-in coverage for those cases. |

Tally: 6 REVISE, 0 UPHOLD, 0 ABSTAIN, 0 missing. REVISE has a strict majority of decisive ballots.

## Judge’s interpretation

**Prosecution.** Committing most of the 10 days before checking demand and volunteer coverage could produce a pilot whose results are hard to interpret. The payoff from improving document retrieval is also unquantified.

**Defense.** The prototype and willing team lead make a small test on real tasks feasible if both checks pass.

1. Gather recent cases where several engineers struggled to find expertise in Teams. Check whether opt-in profiles cover the topics those cases required.
2. If both checks pass, run the two-week read-only pilot. Count real opportunities to find an expert, searches performed, and successful contacts. A quiet pilot with few opportunities leaves demand unresolved.
3. If either check falls short, spend the milestone improving document retrieval and citations.

The advocates received summaries of both openings for rebuttal. Each juror received the same frozen record containing the full openings and rebuttals. This is a fictional review. No pilot was launched and no product changes were made.
