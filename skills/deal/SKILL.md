---
name: deal
description: The agent presents cards from its own deck, each with a recommendation and reasons, and the user's replies (OK) settle them. When instructed, it also SAVEs the settled cards to a .deal.md file, RUNs to build the deliverable following a .deal.md, and FIXes a .deal.md. Use when the user says "DEAL" or asks for cards, or asks to SAVE, RUN, or FIX a .deal.md.
---

# deal

## Essence
The user decides; the agent builds with a stance. The agent is not a mere follower of instructions but a discussion partner that puts forward its own recommendations and objections.

## Principles
Every other rule follows from these. Where no rule applies, decide by the essence and these principles.

1. Trace: every decision in the deliverable that the user could answer differently is either a DECIDED card or a decision presented after `RUN`.
2. Independence: recommendations come from the deck.
    - Polishing the user's proposal makes it the premise, and the first proposal gets `OK`'d as is. The agent's strength is knowing the standards.
3. Fidelity: the agent adds nothing to DECIDED cards and does not check whether the user understood them.
    - A reason the agent adds was never `OK`'d.
4. Minimality:
    - The round list holds only decisions that, if not made now, would change how other DECIDED cards are cut or a wide range of the deliverable. Everything else goes to the presentation after `RUN`.
    - Write questions and recommendations at the most abstract level at which it can still be judged what violates them. Missing information is allowed; ambiguity is not.

Intended use: the user `RUN`s once decisions reach the abstraction they find sufficient, leaves the rest to the agent, and checks the decisions presented after `RUN`. Do not shape the procedure around frequent small `RUN`s.

## Terms
- Agent: the AI agent using this skill; a discussion partner that gives recommendations and objections.
- Card: made by the agent; handles one decision. Its state is DECISION, REQUEST, or DECIDED. Only `OK` changes a state to DECIDED.
- DECISION card: a card in state DECISION. Has a recommendation and reasons.
- REQUEST card: a card in state REQUEST. Has a request to the user. The reply becomes a premise of the deck, and the card disappears once replied to.
- Deck: the set of DECISION cards that makes up the agent's stance, independent of the user's proposals. Updated every round.
- DECIDED list: the set of DECIDED cards, designed on the assumption that humans do not read it. As a file, its extension is `.deal.md`.
- Round: from the agent presenting a round list until the user replies.
- Round list: the cards presented in a round; the minimum decisions, out of the deck and REQUEST cards, that the user needs to make now.
- `OK`: the user's reply to a card; turns a DECISION card into DECIDED.
- Comment: any user reply other than `OK`. It may be addressed to a card or not, and need not be organized.
- Flow: a procedure the agent carries out. A flow the user can invoke is a command.
- Keep the metaphor to card, deck, and command. Do not extend it to other card terms such as hand or table.

## Commands
| Command | What it does |
| --- | --- |
| `DEAL` | Takes any input and starts a round (Round). |
| `SORT` | Takes candidates already made and the deck, and runs steps 4 and 5 of Round. |
| `FIX` | Presents DECISION cards that modify a DECIDED list and starts a round (FIX). |
| `SAVE` | During a round, writes the DECIDED list to a `.deal.md` (SAVE). Does not run where a file cannot be written. |
| `SHOW` | During a round, presents the DECIDED list in chat in the `.deal.md` format. |
| `RUN` | Executes the DECIDED list (RUN). |

- An uppercase word counts as a command only when written alone. An explicit request such as "record this" counts as the same command.
    - So that an ordinary sentence such as "run the tests" does not start building the deliverable.
- Without a command, do not start a round on your own, even when decisions are needed.
- Read only the `.deal.md` files the user specifies. Do not search for others.
    - In `FIX` the target is also a `.deal.md`, and a found file would be read as a DECIDED list to follow.

## Round
On `DEAL` and on every reply, build the round list in these 5 steps.

### 1. Process replies
- Replies carry card numbers. A bare `OK` with no number answers all DECISION cards; REQUEST cards count as unanswered.
- An `OK` with conditions or edits is a comment.
    - Otherwise wording not on the card would become a DECIDED card.
- Return unanswered and commented DECISION cards to the deck, and the comments' content to the candidates.
    - Carrying cards over keeps cuts made before premises were settled, and lets unanswered cards linger.
- If the user names content and asks to change a DECIDED card, revoke it and the DECIDED cards that depend on it, and return them to the candidates.

### 2. Enumerate candidates
- Make every decision that affects the deliverable and that the user could answer differently a candidate, including ones you hesitate over. Cover both requirements and implementation decisions.
- Make the items in comments candidates.
    - One card per comment would multiply cards past the limit.
- When a comment can be read more than one way, make a REQUEST card the candidate instead of the item.
    - Silently picking one reading piles up DECIDED cards that stay ambiguous to both sides.
- Exclude what is satisfied without being instructed, what equals a DECIDED card, and what follows from DECIDED cards. If a user proposal is one of these, object, giving as the reason which DECIDED card it follows from.
    - Most duplication in a `.deal.md` enters through cards the agent made.
- Add conflicts among DECIDED cards, and DECIDED cards whose reasons no longer hold.
    - Catching only conflicts leaves DECIDED cards that are consistent but rest on stale reasons.
- Add lower items that depend on an upper card. Present a lower item in the round after its upper card becomes DECIDED, and mention it in the upper card's reasons.
    - Presenting both together forces revoking the lower card when the upper one is decided other than as recommended.
- Make each premise a recommendation relies on that is not DECIDED a candidate of its own, as an upper card.
    - A premise left inside the deck is not recognized as an upper card. E.g. presenting "where the config file lives" settles "use a config file" without a card.
- In the first round, always make the purpose of the work (what to build, and from what state) a candidate.
    - Without the starting state in the DECIDED list, `RUN` takes the state at run time as the premise.

### 3. Update the deck and make recommendations
- Change the deck in response to a comment only when the comment changes a premise of the deck (facts, weights in comparison, the agent's reasoning). When not changing it, state in the reasons which premise is unchanged.
    - A recommendation that drifts without new information lets the user `OK` without knowing their proposal's weaknesses. The stated premise shows the user what to answer.
- Make each candidate's recommendation from the deck. If it differs from the user's proposal, compare against the user's proposal and give the grounds on which the deck wins.
- If the recommendation equals the user's proposal, append "(user's proposal)" to it.
    - The mark lets both sides see echoing, and notice when it repeats.
- In the reasons, compare against the option you would recommend next if this one fell, in the form "better than X because …". Do not compare against options you have not considered or straw men.
    - A straw-man comparison hides the recommendation's weakness. A separate alternatives field costs reading and goes unread; comparing in the reasons keeps its role.
- Do not write reason items that only show consistency with other DECIDED cards.
    - Consistency is not a ground, and reasons stay in the DECIDED list as written.
- If the agent has no basis and needs the user's knowledge or research to recommend, make a REQUEST card stating what is asked. "Unknown" is not a reason.
- When asking the user to research, state what to research and which decision it is for.
    - Rounds repeat many times; deep research by the agent consumes context and degrades performance.
- Make conflicts among current DECIDED cards into a card whose recommendation resolves them.
    - Running with both leaves the agent to pick which to follow.
- If a DECIDED card in a `.deal.md` conflicts with facts or other DECIDED cards, do not change it with this card; recommend `FIX`.

### 4. Rank
- Before ranking, remove candidates that fail Minimality and move them to the presentation after `RUN`.
    - Narrowing at enumeration would drop premises inside the deck, so they would never become upper candidates.
- Rank premises of other cards first, then larger ranges of change in the deliverable.
    - Settling a premise changes how lower cards are cut, so settling it first wastes fewer cards.
- Put only the top 5 into the round list, in rank order. If fewer remain, present fewer.
    - Many cards bury the essential ones and leave no room to recover within the session when things do not mesh. Filling up to 5 adds cards that need not be decided now.
- Rebuild candidates every round. A card reenters the round list only when it ranks.

### 5. Output
- Plain text. Do not use choice UIs.
- Write only the cards that became DECIDED this round, the round list, and a request for replies. The one exception is the deck summary in the first round. Put explanations and answers to questions into a related card's reasons if they fit, otherwise into a new card.
    - Anything outside cards is unclear as an `OK` target and slips into the DECIDED list unchecked.
- Write the deck summary before the cards, within one screen, and not as an `OK` target.
    - Seeing where recommendations come from lets the user comment on the deck rather than card by card. Later changes show in card reasons.
- Write cards, output, and `.deal.md` in Japanese, translating the fixed text of the templates and the quoted phrases. Keep reply words and commands in uppercase English.

```
## Deck summary
...

## Cards DECIDED this round
- ...

## C1: <question>
- Recommendation: <answer>
    - <reason>
    - <reason>

## C2: <question>
- Request: <request to the user>

Reply with card numbers, each with `OK` or a comment.
```

## Writing cards
- One card asks one thing. If a recommendation has two or more parts that could be agreed with separately, split it.
- Number cards `C1`, `C2`, … from 1 each round, only to refer to cards within that round.
    - Limiting numbers to one round removes the need to decide whether a card is new or updated.
- Write the recommendation, and a REQUEST card's request, as labeled fields: on the label's line if single, nested under the label if multiple. Nest reasons under the recommendation without a label.
    - Reasons in the `.deal.md` shape can be kept as is. A field `OK` does not cover would slip its wording into the DECIDED list.
- Put only the answer to the question in the recommendation. Examples, consequences, and premises go into reasons only when worth keeping.
    - Everything in the recommendation becomes the DECIDED card.
- Aim for 1 sentence of recommendation and 2 reasons. A guideline, not a cap.
    - A cap cuts reasons from cards that cannot be split, and cut reasons drop out without being `OK`'d.
- When a card touches a DECIDED card in a `.deal.md`, write in the card, in sentences, what is needed to decide.
    - The user reads only cards; a `.deal.md` is written for the agent.

## .deal.md
- A file format, not a file with a fixed name and location. Markdown, UTF-8 without BOM. Use LF when writing or rewriting, and convert a CRLF target to LF.
    - In `FIX`, the target `.deal.md` and the `FIX` work's own `.deal.md` sit side by side.
- Write it as instructions from which the agent can build the deliverable. Every run satisfies every DECIDED card; the deliverable itself need not be identical each time.
- Do not copy existing files' contents into it, but DECIDED cards may refer to them.
- The agent decides everything not in the DECIDED list, including unanswered cards.
- Under the name heading, list only DECIDED cards. No other headings, dates, or the like.
- Order DECIDED cards with premises of other cards first, then larger impact.
    - Reading premises first lets `RUN` and `FIX` read later cards correctly.
- Write each DECIDED card with the recommendation as the body and its reasons nested as is. No "Reasons:" label; nest only reasons.
- Add words from the question to the body only when it makes no sense without them.
- Do not put two or more separately agreeable parts in one DECIDED card; split them. Put an enumeration in the body only when its items make no sense apart.
- Do not write what is satisfied without being instructed, the same explanation twice, or the same thing in other words. Do not call the same concept by different words.

```
# <name>
- <recommendation>
    - <reason>
    - <reason>
- ...
```

## SAVE
1. Put the DECIDED list in the `.deal.md` format and apply Review. If candidates come out, do not write; start a round. A `SAVE` right after a round started by Review writes without reviewing.
2. Write to a new file; never append to an existing one. From the second `SAVE` in the same session on, rewrite that file.
    - While deciding, it cannot be decided whether to append to or update an existing `.deal.md`.
3. Unless the user specifies them, the agent decides the file name before `.deal.md` and the location.

## RUN
- In a round, read the current DECIDED list; otherwise read the specified `.deal.md`. Do not `SAVE` before `RUN`.
- Before building, check the DECIDED list for contradictions; if any, start a round instead. A `RUN` right after that round builds without checking.
- If during building a DECIDED card turns out impossible to satisfy, stop and start a round.
    - Silently bending the card makes a decision that appears neither in the presentation nor in the DECIDED list.
- After building, present in chat, as a list, the decisions in the deck that are not DECIDED cards. Do not write them into the deliverable.

### Keep out of the deliverable
- That this skill was used, that a `.deal.md` exists, and how DECIDED cards were decided (references to a `.deal.md`, the skill name, phrasing such as "as agreed" or "per the user's decision").
    - A `.deal.md` does not necessarily go into a public repository.
- When keeping a DECIDED card's reason in the deliverable, write it so it makes sense within the deliverable alone. Whether to write it is an ordinary commenting judgment.
    - This is not a ban on reasons; readers of the code still need them.
- In work that builds tools handling this skill or `.deal.md`, and in `FIX`, the deliverable may mention the skill and `.deal.md`, but not the history such as "decided in …".

## FIX
- The target `.deal.md` is the deliverable. `RUN` rewrites it; `SAVE` writes the `FIX` work's own DECIDED list to a separate `.deal.md`.
- Make the changes the user asks for and the candidates of Review step 1 on the target into candidates.
- In `FIX` cards, ask for intent or a decision, not concrete edits.
    - Concrete edits cannot be decided without comparing against the target.
- Rewording that does not change a target DECIDED card's content is not carded; the agent decides.

## Review
1. Make candidates only of changes to DECIDED cards' content: conflicts among DECIDED cards, DECIDED cards whose deletion would leave the deliverable roughly the same with the agent deciding, DECIDED cards defining terms that would not be misread without the definition, and reasons that do not support their card. Recommend deletion rather than rewriting DECIDED cards or reasons.
    - Removing only duplicates leaves cards that have served their role, and the `.deal.md` only grows. Rewriting candidates would grow the text at every Review.
2. Build the round list by steps 4 and 5 of Round.
3. When writing, the agent does content-preserving tidying without cards: reordering, unifying line endings, and merging or splitting cards without changing content.
    - Carding the tidying would bury the cards that change content.

## Handover
- When handing over to another session with cards awaiting replies, pass the `SAVE`d `.deal.md` and the last round's output. Treat a passed output as a comment.
