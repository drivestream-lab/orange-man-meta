---
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.6
profile: github
kind: initiative
repo: drivestream-lab/orange-man-meta
role: product-manager
lane: pm
model: grok-4.7
---

# INIT-ORANGE-023

## summary

A visitor learns when a wanted variety comes into season, and can stop further notices. Each store team gets a weekly count of varieties watched at that store, with no email addresses, so they can plan stock. Both jobs stay together (D-01). The shape is a season notice plus that weekly count (D-02).

Success is the visitor opening that notice in the same week, at least 70% over the first 90 days (D-14). No season notice is sent until the address opens a confirmation (D-16). A missed notice fails visibly 7 days after the season-start date, after at most 3 attempts (D-15, D-19).

INIT-ORANGE-001 is reversed in part: a season watch is stored, and an email is collected with no account (D-03, D-04). Echoed names are not kept. The public web page stays the only client (D-05).

This confirmation shape is the one promoted (D-21). A rival with one season notice and no confirmation was drafted and not chosen (D-20).

Legal has confirmed consent to collect an email address and send a season notice (A-01). Demand is assumed (A-02): fewer than 25 new watches in the first 60 days fails the initiative. Visitors opening the notice is assumed (A-03). Which store a watch belongs to, and what marks a variety as entering season, stay open (OQ-01, OQ-02).

## intent

Today a visitor finds a variety only by coming back, and a store team plans stock without a count of what visitors are waiting for. After this, a visitor who asked hears in the week the variety enters season unless they have stopped, and each store team can plan from a weekly count of watches at that store.

## job

1. **know-in-season.** A visitor learns that a variety they want has come into season, without having to remember to come back, and can stop further notices.
2. **plan-stock.** A store team decides what to stock from what visitors at that store are waiting for.

Shapes considered:

| Shape | Jobs | Verdict |
|---|---|---|
| Season notice and weekly count | both | Chosen. The visitor hears without returning, and the store plans from the same waiting. |
| Return visit and weekly count | both | Not chosen. A visitor who does not return never learns the season. |
| Visitor notice only | know-in-season | Not chosen. The store job would have no source in this initiative. |
| Store count only | plan-stock | Not chosen. Visitors would still have no way to hear the season. |
| No-build | none | Not chosen. Both jobs stay unmet. |

## why-now

No trigger. Nothing is dated or tied to a season already underway. If nothing ships, harm is low: visitors keep finding a variety only if they happen to check, and store teams keep planning stock without a count of what people are waiting for.

## success-measure

The actor is the visitor. Count visitors who had not stopped, whose variety entered season during the first 90 days, and who open the season notice in that same week. Success is at least 70% of those visitors. A send that is not opened does not count. The count lands in the open record (CTR-04). Store staff cannot see that record.

Separate kill count, not the success measure: new watches visitors add in the first 60 days. The initiative fails if that count is under 25 (A-02).

## actors

- **Visitor** — adds a variety and an email address, and stops further notices. No account and no sign-in.
- **Person at the address** — opens the confirmation message, or does not. A season notice is not sent until that open happens. This person is the visitor when the address is theirs, and is someone else when the address was mistyped.
- **Store team** — reads the weekly count for their store and uses it to plan stock. They cannot read email addresses, the send log, or the open record.
- **NotifyHub** — sends the season notice. It receives the address for that send. The visitor did not type the notice body.
- **orange-man-web** — the public page where the visitor adds a variety and stops notices.
- **orange-man-api** — stores the watch and the address, records the send, and produces the weekly count.

Legal does not use the product. Legal confirms consent before any address is collected (A-01).

## capabilities

| ID | Capability | Journeys |
|---|---|---|
| CAP-01 | A visitor can ask to be told when a variety comes into season, and can stop further notices. | J-01, J-02 |
| CAP-02 | A visitor who has not stopped, and whose address opened the confirmation, opens a season notice in the week that variety enters season. | J-03 |
| CAP-03 | A store team receives a weekly count of varieties watched at their store, without email addresses. | J-04 |

## requirements

| ID | CAP | Condition | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | The visitor submits one variety name and one email address, and Legal has allowed collection (A-01). | The visitor sees that this variety will be watched, and a later visit does not show another visitor's watch. | live |
| REQ-02 | CAP-01 | The visitor submits a blank variety, a blank address, or an address with no `@`. | The visitor sees that nothing was watched, and no notice is sent for that submit. | unit |
| REQ-03 | CAP-01 | The visitor stops notices for a watch they added. | No season notice for that watch is sent after the stop. | live |
| REQ-04 | CAP-02 | The variety on an active watch enters season, the visitor has not stopped, and the address has opened the confirmation. | That visitor opens one season notice during that same week, naming the variety. That open counts toward the 70%. A send that is not opened does not count. | live |
| REQ-15 | CAP-02 | A watch is saved and the address has not opened a confirmation. | No season notice is sent. The person at the address receives only the confirmation. | live |
| REQ-16 | CAP-02 | The notice is missing the variety name or the address. | Nothing is sent. No open is recorded. | unit |
| REQ-17 | CAP-02 | NotifyHub has refused the notice 3 times, or 7 days have passed since the season-start date with no accepted send. | The visitor sees that the notice failed. No further attempt is made. | live |
| REQ-05 | CAP-02 | The visitor already stopped that watch before the variety enters season. | That visitor receives no season notice for that watch. | live |
| REQ-06 | CAP-03 | A week ends for a store. | That store team receives one count of varieties watched at that store for the week. The count includes no email address. | live |
| REQ-07 | CAP-03 | A store had no new or active watches that week. | That store team still receives a count that shows no varieties, and no email address. | inspection |

## journeys

| ID | Steps | CAPs |
|---|---|---|
| J-01 | 1. The visitor opens the public page and submits a variety and an email address. 2. The visitor sees that the variety will be watched. | CAP-01 |
| J-02 | 1. The visitor stops notices for that watch. 2. The visitor sees that notices have stopped. | CAP-01 |
| J-03 | 1. The address opens the confirmation. 2. The variety enters season while the watch is still active. 3. The visitor opens one notice that week naming the variety. | CAP-02 |
| J-04 | 1. The week ends. 2. The store team receives the count of varieties watched at their store and can plan stock from it. | CAP-03 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-02 | Empty or unusable variety or address. | Nothing is watched and no notice is sent for that submit. | A bad address must not become a watch. |
| REQ-08 | The visitor submits and the service does not accept the watch. | Within 10 seconds the visitor sees that the watch was not saved. | A silent submit looks like a saved watch. |
| REQ-09 | The visitor has submitted and the service has not yet confirmed. | The page shows a waiting state for at most 10 seconds, then REQ-08 if it is still unanswered. | Waiting with no bound looks like success. |
| REQ-10 | The visitor submits the same variety and address again while a watch is already active. | The visitor sees the existing watch. A second notice is not set up for that pair. | Repeat submits would double-count demand and double-send. |
| REQ-11 | Legal has not allowed collection, or has said no (A-01). | The visitor cannot save a watch, no address is stored, and no notice is sent. | The season notice is not allowed without that consent. |
| REQ-05 | The visitor stopped before the season. | No notice for that watch. | Stopping must actually stop mail. |
| REQ-12 | NotifyHub does not accept the notice. | The notice is attempted at most 3 times, all inside the 7 days after the season-start date. After the third refusal, or when those 7 days end, the visitor sees failure (REQ-17). No open is recorded for a send the visitor did not open. | A refused send must not count as the visitor opening the notice, and must not continue past the 7 days. |
| REQ-13 | The variety has not entered season. | The visitor sees the watch is still waiting for the season. That wait is not a failure. | Waiting before the season date is not a broken send. |
| REQ-17 | No notice has been sent by 7 days after the season-start date. | The visitor sees that the notice failed. | An unbounded wait looks like a notice still coming. |
| REQ-15 | The confirmation has not been opened. | No season notice is sent. | A mistyped address must not receive the season notice. |
| REQ-16 | The notice is only partly produced (variety name missing, or address missing). | Nothing is sent. No open is recorded. | A partial notice is not the season message. |
| REQ-07 | The store had an empty week. | The store still receives an empty count, with no addresses. | Silence would look like a missed week. |
| REQ-14 | The weekly count cannot be produced. | That store team sees no count for that week rather than a count that includes addresses or another store's watches. | A broken file must not leak addresses. |
| REQ-06 | The count is ready. | It names varieties and counts only. It never includes an email address. | The sheet is for stock, not a mailing list. |

## contracts

| ID | Provider | Consumer | Operation | Fields | Invariants | Errors |
|---|---|---|---|---|---|---|
| CTR-01 | orange-man-api | orange-man-web | Save a watch, confirm it, or stop it. | Variety name and email address in; a watched or stopped result out. No account id. | One active watch per visitor address and variety. A stop prevents later sends for that watch. Another visitor's watch is never returned. | Empty or unusable input is refused. No answer within 10 seconds is a failure on the page. |
| CTR-02 | NotifyHub | orange-man-api | Send the confirmation and the season notice. | Address and variety name. The season notice also carries the week the variety entered season. | No season notice is requested before the confirmation is opened. A send after stop is not requested. At most 3 attempts in the 7 days after the season-start date. | A refused send is not an open. Attempts stop at 3 refusals or at the end of those 7 days. |
| CTR-03 | orange-man-api | NotifyHub | Hand NotifyHub the weekly count to deliver. | Store, week, variety names, and counts. | No email address in the count. A store's count includes only that store's watches. An empty week is still handed over. | If the count cannot be built, that week is withheld rather than sent with addresses. |
| CTR-04 | NotifyHub | orange-man-api | Report that the season notice was opened. | Address, variety, and the time of the open. | One open counts per active watch per season entry. Store staff cannot read the open record. An open of the confirmation is not this record. | A send with no open is not a success. |

## nfr

- **Security.** No account and no sign-in. Stopping a watch is possible only for the visitor who holds the means returned when the watch was saved. One visitor's watch is never shown to another.
- **Reliability.** A save confirms or fails within 10 seconds (REQ-08, REQ-09). A season notice is attempted at most 3 times inside the 7 days after the season-start date (REQ-12, REQ-17).
- **Performance.** The visitor-visible bound on save is 10 seconds. The notice bound is 7 days after the season-start date. No separate latency target.
- **Observability.** The send log (CTR-02) records each attempt. The open record (CTR-04) records the visitor's open and is the success count. Store staff cannot read either record. The weekly count is the file the store team receives.
- **Privacy.** Email addresses are personal. The basis for storing an address, for the confirmation, and for the season notice is consent, and only after A-01 is confirmed. The open record is personal and uses the same consent. Counts in CTR-03 are not personal. The send log and the open record are kept 90 days, then removed. The address is kept until the visitor stops, then removed, and is not copied onto the weekly count. Variety names in the count are kept with that week's file.
- **Migration.** N/A. There is no existing watch store to move.
- **Rollback.** Notices can be turned off without deleting watches. While off, no notice is sent and the weekly count still reflects watches already stored. Turning notices on does not send for a week already closed.
- **Operations.** NotifyHub is the only sender of the confirmation, the season notice, and the weekly count. The weekly count is produced once per store per week. If Legal says no (A-01), collection and sending stay off.

Untrusted input:

| Input | Used where | Handling |
|---|---|---|
| Variety name | Stored on the watch, shown back to that visitor, named in the notice, named in the weekly count | Validated: non-empty, at most 80 characters, rejected otherwise (REQ-02). Escaped wherever it is shown or sent. |
| Email address | Stored on the watch, forwarded to NotifyHub for the send | Validated: non-empty and contains `@`, rejected otherwise (REQ-02). Not placed on the weekly count. Not shown to store staff. |

## constraints

- No accounts, sign-in, prices, payments, or checkout.
- The public web page is the only client. The weekly count is a file to store staff.
- An email address is not collected, and a notice is not sent, unless Legal has allowed it (A-01).
- The weekly count and the send log never include each other's sensitive parts: no addresses on the count, no store-staff access to the log.
- Notices stop when the visitor stops them, and a stopped watch is not sent.

## non-goals

- An account system so a visitor can hear about a season.
- A history of echoed variety names. A season watch is not that history.
- A mailing list for store staff.
- A new client besides the public web page.
- Shipping notices before Legal confirms consent.

Adjacent lines from INIT-ORANGE-001:

| Line | Effect |
|---|---|
| "Storing queries or showing history across visits." | Reversed in part. A season watch may be stored. Echoed names are still not kept as history. |
| "No accounts, sign-in, or identity check." | Reversed in part. An email address may be collected with no account and no sign-in. |
| "Accounts, payments, and any client other than the public web page." | Stands. The weekly count is a file to store staff, not a new client. |

No other live PRD is touched. This PRD does not supersede INIT-ORANGE-001.

## assumptions

| ID | Assumption | Evidence | REQs | If false | Confirm | Status |
|---|---|---|---|---|---|---|
| A-01 | Legal will name a consent that allows collecting an email address and sending a season notice through NotifyHub. | none | REQ-01, REQ-04, REQ-11 | Do not collect addresses and do not send notices. The weekly count can still be produced only from watches already allowed; with no consent, no watches are saved. | Legal, prd-gate | confirmed — Legal has confirmed to collect an email address and send a season notice. |
| A-02 | Visitors will add watches. The claim is assumed, not observed. The initiative fails if fewer than 25 new watches are added in the first 60 days. | assumed | REQ-01 | Stop the initiative. Do not treat a quiet 60 days as success on the strength of the mailer. | PM, release | open |
| A-03 | Visitors will open the season notice. The claim is assumed. Evidence is weak. | assumed | REQ-04 | The 70% open count fails and the shape does not meet its success measure. | PM, release | open |

## decisions

| ID | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| D-01 | Keep both jobs in this initiative or split them. | Keep both. Visitor job only. Store count only. | Keep both. | The store count is a read of the same waiting. Splitting it leaves that job with no source. | Outline, "One initiative or two" |
| D-02 | Which shape does both jobs. | Season notice plus weekly count. Season only on a return visit, plus the count. No-build. Visitor-only and store-only were the split shapes from D-01. | Season notice plus weekly count. | A return-only notice fails the visitor who does not come back. No-build leaves both jobs unmet. | Outline, "How both jobs get done" |
| D-03 | Whether INIT-ORANGE-001's stored-history line changes. | Reverse in part (store a watch, not echo history). Leave it standing. | Reversed in part. | The chosen shape needs a watch that outlives the visit. Echo history stays excluded. | Outline, "What changes in INIT-ORANGE-001" |
| D-04 | Whether INIT-ORANGE-001's no-identity line changes. | Allow an email with no account. Leave the line standing. | Reversed in part. | Without a way to reach the visitor, the season notice cannot be sent. | Outline, "What changes in INIT-ORANGE-001" |
| D-05 | Whether the public-web-only client line changes. | New client for the count. File to store staff, line stands. | Stands. | The count is a file, not a new product client. | Outline, "What changes in INIT-ORANGE-001" |
| D-06 | NotifyHub receives the season notice and the address. | Accept. Reject the outside send. | Accept. | The visitor notice is the chosen shape. Dropping NotifyHub drops that notice. | Outline, "Who else sees or receives this" |
| D-07 | The store team receives a weekly count they did not enter. | Accept, counts only. Do not send the count. | Accept, counts only. | The store job is that count. Addresses stay off it. | Outline, "Who else sees or receives this" |
| D-08 | Keep the email and the watch on our server. | Accept. Do not store. | Accept. Store staff see counts, not addresses. | Both the notice and the count need the watch after the visit ends. | Outline, "Who else sees or receives this" |
| D-09 | Send the season notice through NotifyHub. | Accept. Do not send. | Accept. | Same acceptance as D-06. The address goes to NotifyHub for the send only. | Outline, "Who else sees or receives this" |
| D-10 | Send each store the weekly count. | Accept. Do not send. | Accept. | Same acceptance as D-07. | Outline, "Who else sees or receives this" |
| D-11 | Keep a send log of notices. | Count in a server send log store staff cannot see. Do not log. | Log, hidden from store staff. | The 70% count has to land somewhere the success window can be read, and the PM accepted that log with the threshold. | Outline, "What we count, and when this fails" |
| D-12 | Success and kill thresholds. Superseded for the counted action by D-14. The kill count stands. | 70% in the same week over 90 days, kill under 25 watches in 60 days. 90% and 100 watches. 50% within 14 days and 10 watches in 90 days. | 70% and 25, counted then as notices sent. | Seventy percent in the same week was the threshold. The counted action was later changed because a send is not the visitor's action. | Outline, "What we count, and when this fails" |
| D-13 | How the variety name and the email address are handled when stored, shown, or forwarded. | Accept any string. Validate and escape. | Validate and escape, as in the nfr table. | Both values are typed by the visitor and then stored, shown, or forwarded. | write-prd, input handling |
| D-14 | What the success count measures. | Visitors who open the notice. Store teams who record that they used the count. Notices the service sent. | Visitors who open the season notice in that same week, at least 70%, first 90 days, in an open record store staff cannot see. | Opening is the visitor's action. A send log can reach 70% while nobody acts. | Readiness, "What a person actually does" |
| D-15 | When waiting for the season becomes a visible failure. | No duration, only the 10-second save. 7 days after the season-start date. 30 days after the watch is added. | 7 days after the season-start date with no notice sent. Before that date, waiting is not a failure. | The bound is a duration tied to when the notice was owed. A future season is not a timeout from signup. | Readiness, "When season waiting fails" |
| D-16 | What a person at the typed address receives. | The season notice even if they never asked. A confirmation first, and no season notice until they open it. The visitor types the address twice. | No season notice until that address opens a confirmation. If it is never opened, no season notice is sent. | A mistype must not deliver the season notice to a stranger. The success count is already an open. | Readiness, "Who else receives the notice" |
| D-17 | Send the confirmation through NotifyHub. | Send it. Do not send it. | Send it. The address holder sees the confirmation. NotifyHub holds the address for that send. | D-16 cannot happen unless the confirmation is sent. | Readiness, "Who else receives the notice" |
| D-18 | Keep an open record of season-notice opens. | Keep it, hidden from store staff. Do not record opens. | Keep it for 90 days. Store staff cannot see it. | D-14 needs a place for the 70% count that is the visitor's open, not the send. | Readiness, "What a person actually does" |
| D-19 | How many times a refused notice is attempted. | One attempt. Up to 3 attempts inside the 7 days. Attempts until the 7 days end, with no cap. | Up to 3 attempts, all inside the 7 days after the season-start date. The visitor sees failure after the third refusal or when those 7 days end. | One refusal should not lose the season. An uncapped retry has no stop. | Readiness, "How many send attempts" |
| D-20 | Red-team verdict on a one-notice rival. | Keep the confirmation, then the season notice. Send one season notice and no confirmation. | Keep the confirmation. The rival was drafted and not promoted. Opening the season notice stays the success count, and the weekly count stays. | The rival removes the confirmation message. A mistype would then receive the season notice. The promoted shape does not. | Promote, "Which candidate do you promote" |
| D-21 | Which shape to promote. | Confirmation first. One season notice and no confirmation. Neither. | Confirmation first. No season notice until that address opens it. The weekly count stays. | Promote candidate 1. Confirmation first. No season notice until that address opens it. The weekly count stays. | Promote, "Which candidate do you promote" |

### Challenge

| Check | Verdict | Evidence |
|---|---|---|
| C1 | asked | Two jobs. The PM kept both (D-01). |
| C2 | settled | No trigger. Harm if nothing ships is low. |
| C3 | asked | The PM chose a season notice plus a weekly count (D-02). |
| C4 | asked | The PM accepted server storage, NotifyHub, the weekly count, and the send log (D-06 through D-11). |
| C5 | asked | Two INIT-ORANGE-001 lines reversed in part; the client line stands (D-03, D-04, D-05). |
| C6 | asked | Kill is under 25 new watches in 60 days. Demand is assumed (D-12, A-02). Consent is A-01. |
| C7 | asked | Success is 70% of visitors who open the notice in that same week, first 90 days, in the open record (D-14). The earlier send-log count is D-12, superseded. Opening is assumed (A-03). |

## seams

| Actor | Repo | Owns |
|---|---|---|
| Visitor | — | Adds a variety and an address, opens the season notice, and stops notices. |
| Person at the address | — | Opens the confirmation, or does not. |
| Store team | — | Reads the weekly count and plans stock. |
| NotifyHub | — | Delivers the confirmation, the season notice, and the weekly count. Reports opens. Not a drivestream-lab repo. |
| Web page | orange-man-web | Submit, waiting and failure, and stop. |
| API | orange-man-api | Watch store, stop, notice request, send log, open record, weekly count. |

## open-questions

| ID | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OQ-01 | How does a watch belong to a store, so the weekly count can be per store? | PM | no | spec | The visitor names one store when they add the variety. That store is the only one that counts the watch. |
| OQ-02 | What marks a variety as entering season, and who sets that date? | PM | no | spec | A season-start date is already known per variety. The notice is owed from that date. Waiting before that date is not a failure. Failure is 7 days after that date with no accepted send (D-15). |

## manifest

```json
{
  "id": "INIT-ORANGE-023",
  "candidate": null,
  "supersedes": null,
  "read": [
    "docs/outline/INIT-ORANGE-023.md",
    "docs/prd/INIT-ORANGE-001.md",
    "docs/prd/INIT-ORANGE-023/1.md",
    "docs/readiness/INIT-ORANGE-023/questions.md",
    "docs/readiness/INIT-ORANGE-023/report.md",
    "config/service-catalog-drivestream-lab.yaml"
  ],
  "outline_questions": ["Q1", "Q2", "Q3", "Q4", "Q5"],
  "ids": {
    "caps": [
      {"id": "CAP-01", "journeys": ["J-01", "J-02"]},
      {"id": "CAP-02", "journeys": ["J-03"]},
      {"id": "CAP-03", "journeys": ["J-04"]}
    ],
    "reqs": [
      {"id": "REQ-01", "cap": "CAP-01", "evidence": "live", "journeys": ["J-01"]},
      {"id": "REQ-02", "cap": "CAP-01", "evidence": "unit", "journeys": ["J-01"]},
      {"id": "REQ-03", "cap": "CAP-01", "evidence": "live", "journeys": ["J-02"]},
      {"id": "REQ-04", "cap": "CAP-02", "evidence": "live", "journeys": ["J-03"]},
      {"id": "REQ-05", "cap": "CAP-02", "evidence": "live", "journeys": ["J-03"]},
      {"id": "REQ-06", "cap": "CAP-03", "evidence": "live", "journeys": ["J-04"]},
      {"id": "REQ-07", "cap": "CAP-03", "evidence": "inspection", "journeys": ["J-04"]},
      {"id": "REQ-08", "cap": "CAP-01", "evidence": "live", "journeys": ["J-01"]},
      {"id": "REQ-09", "cap": "CAP-01", "evidence": "live", "journeys": ["J-01"]},
      {"id": "REQ-10", "cap": "CAP-01", "evidence": "unit", "journeys": ["J-01"]},
      {"id": "REQ-11", "cap": "CAP-01", "evidence": "inspection", "journeys": ["J-01"]},
      {"id": "REQ-12", "cap": "CAP-02", "evidence": "live", "journeys": ["J-03"]},
      {"id": "REQ-13", "cap": "CAP-02", "evidence": "inspection", "journeys": ["J-03"]},
      {"id": "REQ-14", "cap": "CAP-03", "evidence": "inspection", "journeys": ["J-04"]},
      {"id": "REQ-15", "cap": "CAP-02", "evidence": "live", "journeys": ["J-03"]},
      {"id": "REQ-16", "cap": "CAP-02", "evidence": "unit", "journeys": ["J-03"]},
      {"id": "REQ-17", "cap": "CAP-02", "evidence": "live", "journeys": ["J-03"]}
    ],
    "journeys": ["J-01", "J-02", "J-03", "J-04"],
    "contracts": [
      {"id": "CTR-01", "provider": "orange-man-api", "consumer": "orange-man-web"},
      {"id": "CTR-02", "provider": "NotifyHub", "consumer": "orange-man-api"},
      {"id": "CTR-03", "provider": "orange-man-api", "consumer": "NotifyHub"},
      {"id": "CTR-04", "provider": "NotifyHub", "consumer": "orange-man-api"}
    ],
    "open_questions": [
      {"id": "OQ-01", "owner": "PM", "blocking": false, "required_by": "spec", "default": "The visitor names one store when they add the variety. That store is the only one that counts the watch."},
      {"id": "OQ-02", "owner": "PM", "blocking": false, "required_by": "spec", "default": "A season-start date is already known per variety. Failure is 7 days after that date with no accepted send."}
    ]
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-08",
      "empty": "REQ-02",
      "unavailable": "REQ-11",
      "waiting": {"req": "REQ-09", "bound": "10 seconds"},
      "repeat": "REQ-10",
      "unauthorized": "n/a: no accounts; a visitor only stops a watch they hold the means for",
      "partial": "n/a: a save is accepted or refused as a whole"
    },
    "CAP-02": {
      "error": "REQ-12",
      "empty": "n/a: a notice is not owed until a variety has entered season",
      "unavailable": "REQ-12",
      "waiting": {"req": "REQ-17", "bound": "7 days"},
      "repeat": "REQ-05",
      "unauthorized": "n/a: no account gate on opening a notice already requested",
      "partial": "REQ-16"
    },
    "CAP-03": {
      "error": "REQ-14",
      "empty": "REQ-07",
      "unavailable": "REQ-14",
      "waiting": "n/a: the count is produced at week end, not awaited by the visitor",
      "repeat": "n/a: one count per store per week",
      "unauthorized": "REQ-06",
      "partial": "REQ-14"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "visitors who had not stopped and whose variety entered season, opening the season notice in that same week",
    "threshold": "at least 70%",
    "window": "first 90 days",
    "lands_in": "CTR-04"
  },
  "data_flows": [
    {
      "data": "email address and watched variety",
      "from": "visitor",
      "to": "server-store",
      "who_can_see": "orange-man-api; store team sees counts only, not addresses",
      "retention": "until the visitor stops, then the address is removed",
      "basis": "consent",
      "decision": "D-08"
    },
    {
      "data": "season notice to the visitor email",
      "from": "orange-man-api",
      "to": "third-party",
      "who_can_see": "NotifyHub, for the send",
      "retention": "for the send; not kept as a store mailing list",
      "basis": "consent",
      "decision": "D-09"
    },
    {
      "data": "weekly per-store variety counts",
      "from": "orange-man-api",
      "to": "message",
      "who_can_see": "store team for that store",
      "retention": "kept with that week's file",
      "basis": "not-personal",
      "decision": "D-10"
    },
    {
      "data": "send log of season notices",
      "from": "orange-man-api",
      "to": "log",
      "who_can_see": "the service that sends; not store staff",
      "retention": "90 days, then removed",
      "basis": "legitimate-interest",
      "decision": "D-11"
    },
    {
      "data": "confirmation message to the typed address",
      "from": "orange-man-api",
      "to": "third-party",
      "who_can_see": "NotifyHub, for the send; the person at the address",
      "retention": "for the send; not kept as a store mailing list",
      "basis": "consent",
      "decision": "D-17"
    },
    {
      "data": "open record of season-notice opens",
      "from": "NotifyHub",
      "to": "log",
      "who_can_see": "orange-man-api; not store staff",
      "retention": "90 days, then removed",
      "basis": "consent",
      "decision": "D-18"
    }
  ],
  "untrusted_input": [
    {
      "input": "variety name",
      "used_where": "stored, shown to that visitor, named in the notice and the weekly count",
      "handling": "validated",
      "decision": "D-13"
    },
    {
      "input": "email address",
      "used_where": "stored and forwarded to NotifyHub",
      "handling": "validated",
      "decision": "D-13"
    }
  ],
  "nfr": {
    "areas": {
      "security": "specified",
      "reliability": "specified",
      "performance": "specified",
      "observability": "specified",
      "privacy": "specified",
      "migration": "n/a",
      "rollback": "specified",
      "operations": "specified"
    }
  },
  "adjacent": [
    {
      "prd": "INIT-ORANGE-001",
      "line": "Storing queries or showing history across visits.",
      "effect": "reversed-in-part",
      "decision": "D-03"
    },
    {
      "prd": "INIT-ORANGE-001",
      "line": "No accounts, sign-in, or identity check.",
      "effect": "reversed-in-part",
      "decision": "D-04"
    },
    {
      "prd": "INIT-ORANGE-001",
      "line": "Accounts, payments, and any client other than the public web page.",
      "effect": "stands",
      "decision": "D-05"
    }
  ],
  "exposures": [
    {"what": "season notice email", "who": "NotifyHub", "decision": "D-06"},
    {"what": "weekly count of varieties watched at that store", "who": "store team", "decision": "D-07"},
    {"what": "confirmation message", "who": "person at the typed address", "decision": "D-16"}
  ],
  "assumptions": [
    {
      "id": "A-01",
      "evidence": "none",
      "kills_shape": true,
      "confirm_by": {"who": "Legal", "stage": "prd-gate"},
      "status": "confirmed",
      "status_note": "Legal has confirmed to collect an email address and send a season notice."
    },
    {
      "id": "A-02",
      "evidence": "assumed",
      "kills_shape": true,
      "confirm_by": {"who": "PM", "stage": "release"},
      "status": "open"
    },
    {
      "id": "A-03",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {"who": "PM", "stage": "release"},
      "status": "open"
    }
  ],
  "decisions": [
    {"id": "D-01", "kind": "scope", "source_stage": "outline", "q": "Q1"},
    {"id": "D-02", "kind": "shape", "source_stage": "outline", "q": "Q2"},
    {"id": "D-03", "kind": "adjacent-change", "source_stage": "outline", "q": "Q3"},
    {"id": "D-04", "kind": "adjacent-change", "source_stage": "outline", "q": "Q3"},
    {"id": "D-05", "kind": "adjacent-change", "source_stage": "outline", "q": "Q3"},
    {"id": "D-06", "kind": "exposure", "source_stage": "outline", "q": "Q4"},
    {"id": "D-07", "kind": "exposure", "source_stage": "outline", "q": "Q4"},
    {"id": "D-08", "kind": "data-flow", "source_stage": "outline", "q": "Q4"},
    {"id": "D-09", "kind": "data-flow", "source_stage": "outline", "q": "Q4"},
    {"id": "D-10", "kind": "data-flow", "source_stage": "outline", "q": "Q4"},
    {"id": "D-11", "kind": "data-flow", "source_stage": "outline", "q": "Q5"},
    {"id": "D-12", "kind": "success", "source_stage": "outline", "q": "Q5", "replaced_by": "D-14"},
    {"id": "D-13", "kind": "user-visible", "source_stage": "write-prd"},
    {"id": "D-14", "kind": "success", "source_stage": "readiness", "q": "Q1"},
    {"id": "D-15", "kind": "user-visible", "source_stage": "readiness", "q": "Q2"},
    {"id": "D-16", "kind": "exposure", "source_stage": "readiness", "q": "Q3"},
    {"id": "D-17", "kind": "data-flow", "source_stage": "readiness", "q": "Q3"},
    {"id": "D-18", "kind": "data-flow", "source_stage": "readiness", "q": "Q1"},
    {"id": "D-19", "kind": "user-visible", "source_stage": "readiness", "q": "Q4"},
    {"id": "D-20", "kind": "scope", "source_stage": "promote", "q": "Q9"},
    {"id": "D-21", "kind": "promote", "source_stage": "promote", "q": "Q9"}
  ],
  "challenge": {
    "C1": "asked",
    "C2": "settled",
    "C3": "asked",
    "C4": "asked",
    "C5": "asked",
    "C6": "asked",
    "C7": "asked"
  },
  "promote": {
    "q": "Q9",
    "chosen_n": 1,
    "readiness_recommended": 1,
    "why": "Promote candidate 1. Confirmation first. No season notice until that address opens it. The weekly count stays.",
    "answers": []
  },
  "handoff": {"stage": "write-prd", "outcome": "promoted", "next": "prd-pr-action"}
}
```
