---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.6
profile: github
kind: initiative
repo: drivestream-lab/orange-man-meta
role: product-manager
lane: pm
model: grok-4.7
---

# Readiness — INIT-ORANGE-023

## impact

Two shapes are scored. Both are handover yes. Candidate 1 sends a confirmation and no season notice until that address opens it. Candidate 2 sends one season notice and no confirmation, including to a person who did not ask. Q8 is now D-19 on candidate 2. Q9 promotes candidate 1.

## grounding

Catalogue seams only. `orange-man-web` takes the variety and the address. `orange-man-api` stores the watch and hands messages to NotifyHub. NotifyHub sends the season notice and the weekly count. On candidate 1 it also sends a confirmation. On candidate 2 it does not. Store teams read the count. Legal still confirms consent before any address is collected (A-01 on each file).

## questions

Q1–Q4 are decisions on candidate 1. Q5 asked for the rival. Q6, Q7, and Q8 are decisions on candidate 2 (D-17, D-14, D-15, D-19). Q9 promotes candidate 1. No blocking answer is empty.

## eval

### Candidate 1

`prd_lint.py` passed. Material FAILs: 0. Critical: 0. Handover: **yes**.

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | why-now: "No trigger. Nothing is dated"; job names know-in-season and plan-stock |
| R2 | PASS | CAP-02 lists REQ-04; REQ-04 cites CAP-02 |
| R3 | PASS | REQ-04 result "That visitor opens one season notice during that same week" |
| R4 | PASS | CAP-02 waiting bound "7 days"; REQ-17 "The visitor sees that the notice failed." |
| R5 | PASS | actors: "Person at the address — opens the confirmation message, or does not." |
| R6 | PASS | CTR-03 consumer "NotifyHub" |
| R7 | PASS | Migration "N/A. There is no existing watch store to move." |
| R7a | PASS | Variety name "Validated: non-empty, at most 80 characters" |
| R7b | PASS | "The send log and the open record are kept 90 days, then removed." |
| R8 | PASS | A-01 evidence none, Legal at prd-gate, status open |
| R9 | PASS | OQ-01 has owner PM, blocking no, required-by spec, and a default |
| R10 | PASS | "Storing queries or showing history across visits." reversed in part |
| R11 | PASS | REQ-06 "That store team receives one count of varieties watched at that store for the week." |
| R12 | PASS | OQ-01 "How does a watch belong to a store" |
| R13 | PASS | seams map the web page to orange-man-web and the API to orange-man-api |
| R14 | PASS | CAP-02 lists J-03 and J-03 is defined |
| R15 | PASS | "who open the season notice in that same week. Success is at least 70%" |

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-15 "No season notice is sent." |
| V2 | PASS | none | Reversed INIT-ORANGE-001 lines are named; the client line stands |
| V3 | PASS | none | REQ-17 result "The visitor sees that the notice failed." |
| V4 | PASS | none | success-measure lands in "the open record (CTR-04)" |
| V5 | PASS | none | summary cites D-01 and D-14, not a walk-time paper |
| V6 | N/A | none | absent — this file is not the rival |
| H1 | PASS | none | REQ-04 "That visitor opens one season notice" matches the counted open |

### Candidate 2

`prd_lint.py` passed. Material FAILs: 0. Critical: 0. Handover: **yes**.

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | why-now: "No trigger. Nothing is dated"; both jobs are named |
| R2 | PASS | CAP-02 lists REQ-04; REQ-04 cites CAP-02 |
| R3 | PASS | REQ-04 "That visitor opens one season notice during that same week" |
| R4 | PASS | waiting bound "7 days"; REQ-13 "The visitor sees that the notice failed." |
| R5 | PASS | "Person at the address — receives the season notice." |
| R6 | PASS | CTR-03 consumer "NotifyHub" |
| R7 | PASS | Migration "N/A. There is no existing watch store to move." |
| R7a | PASS | Variety name "Validated: non-empty, at most 80 characters" and escaped where shown |
| R7b | PASS | "The send log and the open record are kept 90 days, then removed." |
| R8 | PASS | A-01 evidence none, Legal at prd-gate |
| R9 | PASS | OQ-01 and OQ-02 have owner, blocking, required-by, and a default |
| R10 | PASS | "Storing queries or showing history across visits." reversed in part |
| R11 | PASS | REQ-06 "The count includes no email address." |
| R12 | PASS | constraints: "No confirmation message is sent." |
| R13 | PASS | seams map the web page to orange-man-web and the API to orange-man-api |
| R14 | PASS | CAP-02 lists J-03 and J-03 is defined |
| R15 | PASS | "who open the season notice in that same week. Success is at least 70%" |

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-04 "No other email is sent for that watch." |
| V2 | PASS | none | Reversed INIT-ORANGE-001 lines are named; the client line stands |
| V3 | PASS | none | REQ-13 result "The visitor sees that the notice failed." |
| V4 | PASS | none | success-measure lands in "the open record (CTR-04)" |
| V5 | PASS | none | D-16 source is Readiness, "Draft a rival or promote" |
| V6 | PASS | none | constraints "No confirmation message is sent" and both jobs remain |
| H1 | PASS | none | REQ-04 matches the counted open in the open record (CTR-04) |

Material FAILs: 0. Critical: 0. Handover: **yes**.

### Comparison

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Emails | Confirmation, then one season notice | One season notice |
| Mistyped address | No season notice until the confirmation is opened | Receives the season notice (D-17) |
| Success | Visitor opens the season notice | Same open count (D-14, D-15) |
| Season-wait failure | 7 days after the season-start date (D-15), up to 3 attempts | 7 days after the season-start date (D-19), one attempt |
| Handover | yes | yes |

### Recommendation

1. Candidate 1 REQ-15 sends no season notice until the address opens a confirmation.
2. Candidate 2 D-17 sends that notice to a person who did not ask.
3. Both files are handover yes on the same jobs, and Q9 promotes candidate 1.

Promote candidate 1.

## red-team

Kept from the round that named this rival.

1. **Why.** If this job did not exist, visitors would find a variety only by coming back, and store teams would plan stock with no count of waiting. Assumed, not observed (A-02).
2. **Simplicity.** No-build leaves both jobs unmet. A return-only notice fails the visitor who does not come back.
3. **Tradeoff.** The notice-plus-confirmation shape stores the email, sends two messages through NotifyHub, and keeps an open record. This rival drops the confirmation message.
4. **Assumption.** Assumption: visitors will open the season notice. Evidence: Weak.
5. **Failure.** Hard. A notice already sent cannot be unsent.
6. **Alternative path.** The rival is now candidate 2: one season notice, no confirmation, open is the success count, weekly count stays. It removes the confirmation message.

## manifest

```json
{
  "id": "INIT-ORANGE-023",
  "round": 2,
  "read": [
    "docs/prd/INIT-ORANGE-023/1.md",
    "docs/prd/INIT-ORANGE-023/2.md",
    "docs/prd/INIT-ORANGE-001.md",
    "config/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-ORANGE-023/questions.md",
    "docs/readiness/INIT-ORANGE-023/report.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "why-now: \"No trigger. Nothing is dated\""},
        "R2": {"verdict": "PASS", "quote": "CAP-02 lists REQ-04; REQ-04 cites CAP-02"},
        "R3": {"verdict": "PASS", "quote": "REQ-04 \"That visitor opens one season notice during that same week\""},
        "R4": {"verdict": "PASS", "quote": "CAP-02 waiting bound \"7 days\"; REQ-17 \"The visitor sees that the notice failed.\""},
        "R5": {"verdict": "PASS", "quote": "\"Person at the address — opens the confirmation message, or does not.\""},
        "R6": {"verdict": "PASS", "quote": "CTR-03 consumer \"NotifyHub\""},
        "R7": {"verdict": "PASS", "material": false, "quote": "Migration \"N/A. There is no existing watch store to move.\""},
        "R7a": {"verdict": "PASS", "quote": "Variety name \"Validated: non-empty, at most 80 characters\""},
        "R7b": {"verdict": "PASS", "quote": "\"The send log and the open record are kept 90 days, then removed.\""},
        "R8": {"verdict": "PASS", "quote": "A-01 evidence none, Legal at prd-gate, status open"},
        "R9": {"verdict": "PASS", "quote": "OQ-01 owner PM, blocking no, required-by spec, with a default"},
        "R10": {"verdict": "PASS", "quote": "\"Storing queries or showing history across visits.\" reversed in part"},
        "R11": {"verdict": "PASS", "quote": "REQ-06 \"That store team receives one count of varieties watched at that store for the week.\""},
        "R12": {"verdict": "PASS", "quote": "OQ-01 \"How does a watch belong to a store\""},
        "R13": {"verdict": "PASS", "quote": "seams map the web page to orange-man-web and the API to orange-man-api"},
        "R14": {"verdict": "PASS", "quote": "CAP-02 lists J-03 and J-03 is defined"},
        "R15": {"verdict": "PASS", "quote": "\"who open the season notice in that same week. Success is at least 70%\""},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-15 \"No season notice is sent.\""},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "reversed INIT-ORANGE-001 lines are named; the client line stands"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-17 \"The visitor sees that the notice failed.\""},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "success-measure lands in \"the open record (CTR-04)\""},
        "V5": {"verdict": "PASS", "severity": "none", "quote": "summary cites D-01 and D-14, not a walk-time paper"},
        "V6": {"verdict": "N/A", "severity": "none", "quote": "absent — candidate 1 is not the rival"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "REQ-04 matches success.counted as the visitor opening the notice"}
      },
      "adjacent_checks": [
        {"prd": "INIT-ORANGE-001", "line": "Storing queries or showing history across visits.", "declared_effect": "reversed-in-part", "holds": true, "prose_id": "D-03", "quote": "D-03 reversed in part: a season watch is stored and echo history stays excluded"},
        {"prd": "INIT-ORANGE-001", "line": "No accounts, sign-in, or identity check.", "declared_effect": "reversed-in-part", "holds": true, "prose_id": "D-04", "quote": "D-04 reversed in part: an email is collected with no account"},
        {"prd": "INIT-ORANGE-001", "line": "Accounts, payments, and any client other than the public web page.", "declared_effect": "stands", "holds": true, "prose_id": "D-05", "quote": "D-05 stands: the weekly count is a file, not a new client"}
      ],
      "exposure_checks": [
        {"what": "season notice email", "holds": true, "prose_id": "D-06", "quote": "D-06 Accept: NotifyHub receives the season notice and the address"},
        {"what": "weekly count of varieties watched at that store", "holds": true, "prose_id": "D-07", "quote": "D-07 Accept, counts only"},
        {"what": "confirmation message", "holds": true, "prose_id": "D-16", "quote": "D-16: no season notice until that address opens a confirmation"}
      ],
      "data_checks": [
        {"data": "email address and watched variety", "to": "server-store", "holds": true, "prose_id": "D-08", "quote": "the address is kept until the visitor stops, then removed"},
        {"data": "season notice to the visitor email", "to": "third-party", "holds": true, "prose_id": "D-09", "quote": "D-09 Accept: send the season notice through NotifyHub"},
        {"data": "weekly per-store variety counts", "to": "message", "holds": true, "prose_id": "D-10", "quote": "REQ-06: the count includes no email address"},
        {"data": "send log of season notices", "to": "log", "holds": true, "prose_id": "D-11", "quote": "the send log records each attempt and store staff cannot read it"},
        {"data": "confirmation message to the typed address", "to": "third-party", "holds": true, "prose_id": "D-17", "quote": "D-17: send the confirmation through NotifyHub"},
        {"data": "open record of season-notice opens", "to": "log", "holds": true, "prose_id": "D-18", "quote": "D-18: keep the open record 90 days, hidden from store staff"}
      ],
      "input_checks": [
        {"input": "variety name", "holds": true, "prose_id": "REQ-02", "quote": "REQ-02 rejects a blank variety"},
        {"input": "email address", "holds": true, "prose_id": "REQ-02", "quote": "REQ-02 rejects an address with no @"}
      ],
      "pending_decisions": []
    },
    {
      "n": 2,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "why-now: \"No trigger. Nothing is dated\""},
        "R2": {"verdict": "PASS", "quote": "CAP-02 lists REQ-04; REQ-04 cites CAP-02"},
        "R3": {"verdict": "PASS", "quote": "REQ-04 \"That visitor opens one season notice during that same week\""},
        "R4": {"verdict": "PASS", "quote": "waiting bound \"7 days\"; REQ-13 \"The visitor sees that the notice failed.\""},
        "R5": {"verdict": "PASS", "quote": "\"Person at the address — receives the season notice.\""},
        "R6": {"verdict": "PASS", "quote": "CTR-03 consumer \"NotifyHub\""},
        "R7": {"verdict": "PASS", "material": false, "quote": "Migration \"N/A. There is no existing watch store to move.\""},
        "R7a": {"verdict": "PASS", "quote": "Variety name \"Validated: non-empty, at most 80 characters\""},
        "R7b": {"verdict": "PASS", "quote": "\"The send log and the open record are kept 90 days, then removed.\""},
        "R8": {"verdict": "PASS", "quote": "A-01 evidence none, Legal at prd-gate"},
        "R9": {"verdict": "PASS", "quote": "OQ-01 and OQ-02 have owner, blocking, required-by, and a default"},
        "R10": {"verdict": "PASS", "quote": "\"Storing queries or showing history across visits.\" reversed in part"},
        "R11": {"verdict": "PASS", "quote": "REQ-06 \"The count includes no email address.\""},
        "R12": {"verdict": "PASS", "quote": "\"No confirmation message is sent.\""},
        "R13": {"verdict": "PASS", "quote": "seams map the web page to orange-man-web and the API to orange-man-api"},
        "R14": {"verdict": "PASS", "quote": "CAP-02 lists J-03 and J-03 is defined"},
        "R15": {"verdict": "PASS", "quote": "\"who open the season notice in that same week. Success is at least 70%\""},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-04 \"No other email is sent for that watch.\""},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "reversed INIT-ORANGE-001 lines are named; the client line stands"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-13 \"The visitor sees that the notice failed.\""},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "success-measure lands in \"the open record (CTR-04)\""},
        "V5": {"verdict": "PASS", "severity": "none", "quote": "D-16 source is Readiness, \"Draft a rival or promote\""},
        "V6": {"verdict": "PASS", "severity": "none", "quote": "\"No confirmation message is sent\" and both jobs remain"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "REQ-04 matches success.counted as the visitor opening the notice"}
      },
      "adjacent_checks": [
        {"prd": "INIT-ORANGE-001", "line": "Storing queries or showing history across visits.", "declared_effect": "reversed-in-part", "holds": true, "prose_id": "D-03", "quote": "D-03 reversed in part: a season watch is stored"},
        {"prd": "INIT-ORANGE-001", "line": "No accounts, sign-in, or identity check.", "declared_effect": "reversed-in-part", "holds": true, "prose_id": "D-04", "quote": "D-04 reversed in part: an email is collected with no account"},
        {"prd": "INIT-ORANGE-001", "line": "Accounts, payments, and any client other than the public web page.", "declared_effect": "stands", "holds": true, "prose_id": "D-05", "quote": "D-05 stands: the weekly count is a file, not a new client"}
      ],
      "exposure_checks": [
        {"what": "season notice email", "holds": true, "prose_id": "D-06", "quote": "D-06 Accept: NotifyHub receives the season notice and the address"},
        {"what": "weekly count of varieties watched at that store", "holds": true, "prose_id": "D-07", "quote": "D-07 Accept, counts only"},
        {"what": "season notice to a person who did not ask", "holds": true, "prose_id": "D-17", "quote": "D-17: they receive the season notice. The PM accepted this exposure"}
      ],
      "data_checks": [
        {"data": "email address and watched variety", "to": "server-store", "holds": true, "prose_id": "D-08", "quote": "the address is kept until the visitor stops, then removed"},
        {"data": "season notice to the typed address", "to": "third-party", "holds": true, "prose_id": "D-09", "quote": "D-09 Accept: the address goes to NotifyHub for that one send"},
        {"data": "weekly per-store variety counts", "to": "message", "holds": true, "prose_id": "D-10", "quote": "REQ-06 contains no email address"},
        {"data": "send log of the one season-notice attempt", "to": "log", "holds": true, "prose_id": "D-11", "quote": "D-11 log the one attempt, hidden from store staff"},
        {"data": "open record of season-notice opens", "to": "log", "holds": true, "prose_id": "D-15", "quote": "D-15: the open record is kept 90 days and hidden from store staff"}
      ],
      "input_checks": [
        {"input": "variety name", "holds": true, "prose_id": "REQ-02", "quote": "REQ-02 rejects a blank variety"},
        {"input": "email address", "holds": true, "prose_id": "REQ-02", "quote": "REQ-02 rejects an address with no @"}
      ],
      "pending_decisions": []
    }
  ],
  "red_team": {
    "verdict": "RIVAL",
    "rival_shape": "One season notice and no separate confirmation. Opening that notice is the success count. Each store still gets the weekly count with no email addresses. The visitor can still stop further notices.",
    "same_job": true,
    "assumption": "Visitors will open the season notice. Evidence: Weak.",
    "removes_cost": "confirmation message to the typed address"
  },
  "recommend": {
    "action": "promote",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "Candidate 1 REQ-15 sends no season notice until the address opens a confirmation."},
      {"id": "2", "text": "Candidate 2 D-17 sends that notice to a person who did not ask."},
      {"id": "3", "text": "Both files are handover yes on the same jobs, and Q9 promotes candidate 1."}
    ]
  },
  "promote_decision": {
    "q": "Q9",
    "chosen_n": 1,
    "why": "Promote candidate 1. Confirmation first. No season notice until that address opens it. The weekly count stays.",
    "answers": []
  },
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "pass", "next": "write-prd"}
}
```
