---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.5
profile: github
kind: initiative
repo: drivestream-lab/orange-man-meta
role: product-manager
model: grok-4.7
---

# Questions — INIT-ORANGE-001

Both candidates are handover yes. No new blocking question. Q3’s list is in candidate 2. Q1 and Q2 are in candidate 1. Blank-submit enforcement stays non-blocking HOW. This run recommends promote candidate 1. The PM may name another `n`.

## Q3

- question: Which variety names are on the short list?
- scenario: The visitor opens the page before choosing. The names they can pick are the product.
- example: The page lists Cara Cara, Navel, and Blood, in that order. The visitor can choose only one of those three.
- recommendation: A — a fixed list of three names gives a real choice without an unbounded catalog
- options:
  - A: The list is Cara Cara, Navel, and Blood, in that order. Pros: The visitor can choose among real names. Cons: Those three names are a product bet.
  - B: The list is only Navel. Pros: Nothing to get wrong. Cons: There is no choice.
  - C: The page shows as many names as someone adds later. Pros: No name is left out. Cons: The list is no longer short, and the spec still has to guess.
- raiser: product-manager
- blocks: true
- answer: A — The page lists Cara Cara, Navel, and Blood, in that order. The visitor can choose only one of those three.
- round: 2

- question: Who refuses a blank or whitespace-only submit?
- scenario: The visitor leaves the name blank or whitespace-only.
- example: The page does not show an echoed variety. The page may refuse the submit, or the API may refuse it.
- recommendation: leave open — the visitor-visible result is already settled
- options:
  - A: The page refuses the submit and sends no request. Pros: No failed round trip. Cons: The API never sees the empty name.
  - B: The API refuses the empty name. Pros: One refusal rule. Cons: The page depends on that response.
  - C: Either actor may refuse it. Pros: Spec can choose. Cons: Two places can drift.
- raiser: product-manager
- blocks: false
- answer:
- round: 1

## Q1

- question: When the round trip does not return a variety, what does the visitor read?
- scenario: The visitor submitted a name and the API returned no variety, failed, or did not answer.
- example: When the visitor submits a name and the API does not return a variety, the page shows a failure notice and does not show a variety name.
- recommendation: A
- options:
  - A: Show a failure notice and no variety name. Pros: The visitor can tell the attempt failed. Cons: The page must carry a failure state.
  - B: Show no reply, same as before any submit. Pros: Nothing new to write. Cons: Failure looks like the visitor never submitted.
  - C: Show the typed name in the reply area. Pros: The visitor still sees their text. Cons: It looks like a successful echo.
- raiser: product-manager
- blocks: true
- answer: A — When the visitor submits a name and the API does not return a variety, the page shows a failure notice and does not show a variety name.
- round: 1

## Q2

- question: Does the visible reply keep the typed spaces and case?
- scenario: The visitor submits a non-empty name that includes leading or trailing spaces, or mixed case, and the API returns a variety.
- example: When the visitor submits "  Cara Cara  ", the page shows "  Cara Cara  ", the same characters the API returned, with spaces and case unchanged.
- recommendation: A
- options:
  - A: The visible reply keeps the submitted characters, including spaces and case. Pros: The job stays an echo. Cons: Messy typing is what the visitor reads.
  - B: The visible reply drops leading and trailing spaces and keeps case. Pros: The name looks tidy. Cons: The page is no longer a pure echo.
  - C: The visible reply is trimmed and lowercased. Pros: One canonical form. Cons: The visitor cannot see what they typed.
- raiser: product-manager
- blocks: true
- answer: A — When the visitor submits "  Cara Cara  ", the page shows "  Cara Cara  ", the same characters the API returned, with spaces and case unchanged.
- round: 1
