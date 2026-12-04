# Questions — INIT-ORANGE-023

## Q1 of 5 — What a person actually does

- question: The success measure counts notices the service sent. Which action of a person should INIT-ORANGE-023 count instead?
- scenario: A send log can reach 70% while no visitor acts and no store changes its stock. The candidate cannot pick the counted action for you. The window stays the first 90 days.
- example: Success counts visitors who open the season notice in the same week their variety enters season, among those who had not stopped. At least 70% in the first 90 days. The count lands in an open record the store team cannot see. A send without an open does not count.
- recommendation: A — The job you kept is the visitor learning the season, not the mailer finishing a send. An open is that person's action. A store-team checkbox measures the other job and can pass while the visitor never looks.
- options:
  - A: Count visitors whose variety entered season, who had not stopped, and who open the season notice in that same week. Success stays at least 70%. The count lands in an open record the store team cannot see. Pros: Opening is the visitor's own action, and 70% stays the bar you already set. Cons: NotifyHub must report opens, which the candidate does not have today.
  - B: Count store teams who, after receiving that week's count, record that they used it to plan stock. Success is at least 70% of store-weeks in the first 90 days. Pros: It matches the stock-planning job and needs no mail tracking. Cons: A store that never writes the record fails the measure even when visitors were told.
  - C: Keep counting notices the service sent, at 70% in the same week. Pros: It matches the outline number and needs no new signal. Cons: It stays a count of what the product did, so this candidate cannot pass the success bar.
- raiser: product-manager
- blocks: true
- answer: Count visitors whose variety entered season, who had not stopped, and who open the season notice in that same week. Success stays at least 70%. The count lands in an open record the store team cannot see.
- round: 1
- applies-to: 1

## Q2 of 5 — When season waiting fails

- question: A watch shows it is waiting for the season. After what duration does that wait become a visible failure?
- scenario: A variety can be months from season. The candidate shows "waiting for season" until a date and says that wait is not a failure. The bar needs a duration, after which an unanswered wait is a failure the visitor can see. The candidate cannot pick that duration for you.
- example: If no notice has been sent by 7 days after the season-start date, the visitor sees that the notice failed. Before that date, the watch shows it is waiting for the season and that wait is not a failure.
- recommendation: B — Seven days after the season date is long enough for one hard week and short enough that a missed notice does not sit there as "still waiting." Thirty days from signup fails watches whose season is honestly later. Leaving the wait unbounded keeps the finding.
- options:
  - A: The season wait is not a request-wait. Only the save has a bound: 10 seconds, then a visible failure. Before the season date the page shows waiting and that is not a failure. Pros: A future season is not a timeout. Cons: The wait still has no duration, so the waiting finding stays.
  - B: If no notice has been sent by 7 days after the season-start date, the visitor sees that the notice failed. Before that date, waiting is not a failure. Pros: The bound is a duration tied to when the notice was owed. Cons: A notice on day 8 counts as failure even if the variety is still in season.
  - C: If no notice has been sent by 30 days after the visitor added the watch, the visitor sees failure. Pros: One clock from signup. Cons: A variety whose season is later than 30 days fails while it is still out of season.
- raiser: product-manager
- blocks: true
- answer: If no notice has been sent by 7 days after the season-start date, the visitor sees that the notice failed. Before that date, waiting is not a failure.
- round: 1
- applies-to: 1

## Q3 of 5 — Who else receives the notice

- question: A visitor can type an address that belongs to someone else. What happens to that person?
- scenario: The visitor types the address. The candidate sends the season notice to that address and never names the person who actually reads it. Spec would otherwise guess whether a stranger can be mailed. The candidate cannot accept that exposure for you.
- example: No season notice is sent until the address opens a confirmation message. If that message is never opened, no season notice is sent. A person who did not open the confirmation does not receive the season notice.
- recommendation: B — The success count is already an open. Using the first open to confirm the address stops a stranger receiving the season notice, which a second identical typing does not.
- options:
  - A: A person at the typed address can receive the season notice even when they never asked. Name them as affected. No confirmation step. Pros: The visitor who typed a good address is not blocked. Cons: A mistype delivers a season notice to a stranger.
  - B: No season notice until that address opens a confirmation message. If it is never opened, no season notice is sent. Pros: A stranger who ignores the message gets no season notice. Cons: Visitors who never open the confirmation also get no season notice, so the 70% open bar starts from a smaller set.
  - C: The visitor types the address twice and both must match. No message to the inbox before the season notice. Pros: Catches a one-off typo without an extra email. Cons: Two identical typos still reach a stranger.
- raiser: product-manager
- blocks: true
- answer: No season notice until that address opens a confirmation message. If it is never opened, no season notice is sent.
- round: 1
- applies-to: 1

## Q4 of 5 — How many send attempts

- question: NotifyHub does not accept the season notice. How many attempts are allowed, and what does the visitor see?
- scenario: The candidate says a refused notice "may" be tried again inside that week. Spec would guess whether a second attempt happens and what the visitor sees. You already set failure at 7 days after the season-start date. The candidate cannot choose the retry for you.
- example: Up to 3 attempts, all inside the 7 days after the season-start date. The visitor sees failure only after the third refusal or when the 7 days end, whichever comes first. A send that arrives is not attempted again.
- recommendation: B — Three attempts inside the 7 days survive one refusal without a week of repeats. One attempt makes a single NotifyHub miss look like a missed season. An uncapped retry does not tell spec when to stop.
- options:
  - A: One attempt only. If NotifyHub does not accept it, the visitor sees failure when the 7 days are up, and that watch is not an open. No second attempt. Pros: The word "may" is gone and the outcome is fixed. Cons: One NotifyHub refusal loses the notice for that season.
  - B: Up to 3 attempts, all inside the 7 days after the season-start date. The visitor sees failure only after the third refusal or when the 7 days end, whichever comes first. Pros: A single refusal does not lose the season, and the bound matches the wait you just set. Cons: The visitor can receive the same notice more than once if an earlier attempt actually arrived.
  - C: Keep trying until the 7 days end, with no cap on how many attempts. Pros: The best chance the notice arrives inside the bound. Cons: A stuck sender can hammer the address for a week.
- raiser: product-manager
- blocks: true
- answer: Up to 3 attempts, all inside the 7 days after the season-start date. The visitor sees failure only after the third refusal or when the 7 days end, whichever comes first.
- round: 1
- applies-to: 1

## Q5 of 5 — Draft a rival or promote

- question: Draft the rival, or promote candidate 1 without one?
- scenario: Candidate 1 is the only shape and it is ready to hand over. A rival would do the same two jobs and drop the separate confirmation message: the season notice is the only email, and opening that notice is the success count. The weekly count stays. You have not decided whether to draft that rival. Candidate 1 cannot choose to skip the comparison for you.
- example: Draft a rival that sends one season notice and no separate confirmation. Opening that notice is the success count. Each store still gets the weekly count with no email addresses. The confirmation message is not sent.
- recommendation: A — One ready candidate has not been compared with another shape. The rival removes the confirmation email, which is a real cost (a second message and a stranger who can receive it), and it still tells the visitor when the variety is in season.
- options:
  - A: Draft the rival. One season notice, no separate confirmation. Opening that notice is the success count. The weekly count stays. Pros: It removes the confirmation email and still does both jobs. Cons: It reopens the confirmation rule you already set on candidate 1.
  - B: Promote candidate 1 and do not draft a rival. Pros: The confirmation rule you set stays, and there is no second shape to compare. Cons: The confirmation email and the open record are never compared with a smaller send.
- raiser: product-manager
- blocks: false
- answer: Draft the rival. One season notice, no separate confirmation. Opening that notice is the success count. The weekly count stays.
- round: 1
- applies-to: 2

## Q6 of 9 — Season notice without confirmation

- question: Candidate 2 has no confirmation email. Does the person at the typed address receive the season notice anyway?
- scenario: Candidate 2 sends one season notice and no confirmation. A person at a mistyped address receives that notice even though they never asked. The file says you have not decided this. Candidate 2 cannot accept that exposure for you.
- example: No confirmation is sent. The person at the typed address receives the season notice even if they did not ask. A mistype delivers the season notice to that person. The weekly count still has no email addresses.
- recommendation: A — You asked for a rival that removes the confirmation. This is the cost of that removal. Putting the confirmation back makes candidate 2 the same send as candidate 1.
- options:
  - A: Yes. No confirmation is sent. The person at the typed address receives the season notice even if they did not ask. Pros: One email, which is the cost the rival removes. Cons: A mistype delivers the season notice to a stranger.
  - B: No. Do not send the season notice until that address opens a confirmation. Pros: A stranger who never opens the confirmation gets no season notice. Cons: The confirmation email is back, so this rival no longer removes that cost.
  - C: Drop this rival. Do not send a season notice to an address that has not been confirmed, and do not keep a no-confirmation shape. Pros: Candidate 1's confirmation rule stands alone. Cons: There is no smaller send to compare.
- raiser: product-manager
- blocks: true
- answer: Yes. No confirmation is sent. The person at the typed address receives the season notice even if they did not ask.
- round: 2
- applies-to: 2

## Q7 of 9 — What candidate 2 counts

- question: What does candidate 2 count, and where does that count land?
- scenario: Candidate 2 says success is visitors opening the one season notice, at least 70% in the first 90 days, stored in an open record the store team cannot see. That record is not a decision you have made for this shape. A send log can hit 70% while nobody opens the notice. Candidate 2 cannot pick the counted action for you.
- example: Count visitors who open the season notice in that same week. At least 70% over the first 90 days. The count lands in an open record kept 90 days. Store staff cannot see it. A send that is not opened does not count.
- recommendation: A — Opening is the visitor's action. Counting sends repeats the failure that moved the other shape off the send log. The open record is the cost of being able to count that action, and store staff still do not see it.
- options:
  - A: Count visitors who open the season notice in that same week. At least 70% over the first 90 days. The count lands in an open record kept 90 days. Store staff cannot see it. Pros: The count is the visitor's action. Cons: NotifyHub must report opens, and the record is another store of personal data.
  - B: Count notices the service sent, at least 70% in that same week, in the send log. No open record. Pros: No open tracking. Cons: The count is what the product sent, so this shape cannot pass the success bar.
  - C: Do not set a success count on candidate 2. Pros: Nothing new is logged. Cons: The shape has no measurable visitor outcome.
- raiser: product-manager
- blocks: true
- answer: Count visitors who open the season notice in that same week. At least 70% over the first 90 days. The count lands in an open record kept 90 days. Store staff cannot see it.
- round: 2
- applies-to: 2

## Q8 of 9 — When season waiting fails on candidate 2

- question: A watch shows it is waiting for the season. After what duration does that wait become a visible failure on candidate 2?
- scenario: The variety can be months from season. Candidate 2 shows waiting until a season-start date and also writes a 7-day failure, while D-19 says you have not decided that bound. Spec would guess when the visitor sees failure. Candidate 2 cannot pick that duration for you.
- example: If no season notice has been accepted by 7 days after the season-start date, the visitor sees that the notice failed. Before that date, the watch shows it is waiting for the season and that wait is not a failure. One attempt is made. There is no second attempt.
- recommendation: B — Seven days after the season date is a duration tied to when the notice was owed. Thirty days from signup fails a variety that is still out of season. Leaving the wait unbounded keeps the finding. This is the bound you already set on candidate 1, so the two shapes stay apart on the confirmation email.
- options:
  - A: Only the save has a bound: 10 seconds, then a visible failure. Before the season date the page shows waiting and that is not a failure. There is no duration after the season date. Pros: A future season is not a timeout. Cons: The season wait still has no duration, so an unanswered notice can sit as still waiting.
  - B: If no notice has been accepted by 7 days after the season-start date, the visitor sees that the notice failed. Before that date, waiting is not a failure. One send attempt. Pros: The bound is a duration tied to when the notice was owed, and it matches the bound on candidate 1. Cons: A notice on day 8 counts as failure even if the variety is still in season.
  - C: If no notice has been accepted by 30 days after the visitor added the watch, the visitor sees failure. Pros: One clock from signup. Cons: A variety whose season is later than 30 days fails while it is still out of season.
- raiser: product-manager
- blocks: true
- answer: If no notice has been accepted by 7 days after the season-start date, the visitor sees that the notice failed. Before that date, waiting is not a failure. One send attempt.
- round: 2
- applies-to: 2

## Q9 of 9 — Which candidate do you promote?

- question: Which candidate do you promote, and why in your own words?
- scenario: Candidates 1 and 2 are both ready to hand over. They do the same two jobs. Candidate 1 sends a confirmation and no season notice until that address opens it (REQ-15). Candidate 2 sends one season notice and no confirmation, including to a person who did not ask (D-17). This run cannot pick the winner.
- example: Promote candidate 1. No season notice until the address opens the confirmation. Success stays visitors who open the season notice in that same week, at least 70% in the first 90 days, in an open record store staff cannot see. The weekly count still has no email addresses.
- recommendation: A — Candidate 1 REQ-15 blocks the season notice until the address opens a confirmation. Candidate 2 D-17 delivers that notice to a person who did not ask.
- options:
  - A: Promote candidate 1. Confirmation first. No season notice until that address opens it. The weekly count stays. Pros: A mistype does not deliver the season notice. The 70% open count and the 7-day failure bound stay. Cons: Visitors who never open the confirmation get no season notice, and NotifyHub sends a second email.
  - B: Promote candidate 2. One season notice, no confirmation. Opening that notice is the 70% count. The weekly count stays. Pros: One email. The open count and the 7-day bound stay, with a single send attempt. Cons: A mistyped address receives the season notice (D-17).
  - C: Neither — revise. Do not promote either file. Pros: You can change a user-visible outcome before either shape is chosen. Cons: Both files stay unpromoted until a later run.
- raiser: product-manager
- blocks: false
- answer: Promote candidate 1. Confirmation first. No season notice until that address opens it. The weekly count stays.
- round: 2
- applies-to: 1, 2
