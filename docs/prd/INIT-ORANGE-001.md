---
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.5
profile: github
kind: initiative
repo: drivestream-lab/orange-man-meta
role: product-manager
model: grok-4.7
---

# INIT-ORANGE-001

## intent

A visitor who already has an orange variety in mind can send that name through the public site and see the service return the same characters on the page. Today the site and the API do not share that path, so the visitor cannot tell whether the name was accepted.

## job

Confirm a named orange variety by sending it to the API and showing the API’s reply on the same page. The visitor is checking the round trip, not shopping, signing in, or browsing a catalog.

## actors

- **Visitor** — types one variety name on the public page and reads the reply. No account.
- **orange-man-web** — accepts the name and shows the API reply or a failure notice.
- **orange-man-api** — accepts the variety and returns those same characters for the page to show.

## capabilities

1. Submit one variety name from the public page.
2. Receive those same characters back from the API, including spaces and case.
3. Show the returned name on the same page, or a failure notice when the API does not return a variety.

## requirements

1. When the visitor submits a non-empty variety name and the API returns it, the page shows that returned name.
2. When the visitor submits "  Cara Cara  " and the API returns it, the page shows "  Cara Cara  ", with spaces and case unchanged.
3. When the visitor has not submitted a name, the page does not show a previous visitor’s variety and does not show a failure notice.
4. When the visitor is not signed in, they can still submit a name and see the reply.
5. When the visitor submits a name and the API does not return a variety, the page shows a failure notice and does not show a variety name.
6. When the visitor leaves the name blank or whitespace-only, the page does not show an echoed variety and does not show a successful reply.

## journeys

1. The visitor opens the public page, types a variety such as Cara Cara, and submits it.
2. orange-man-web sends that name to orange-man-api.
3. orange-man-api returns the same characters.
4. The page shows the returned name where the visitor can read it without signing in or paying.

### Negative paths

- The visitor submits a name and the API returns no variety, fails, or does not answer: the page shows a failure notice and does not show a variety name.
- The visitor leaves the name blank or whitespace-only: the page does not show an echoed variety. Whether the page blocks the submit or the API rejects it is not a visitor-visible difference.

## constraints

- No accounts, sign-in, or identity check.
- No prices, payments, or checkout.
- No mobile app. The public web page is the only client in this initiative.
- One name per submit. No list, search results, or suggestions.
- The page shows the API reply. It does not trim, change case, or invent a variety the API did not return.

## non-goals

- Checking the name against a catalog, fixing spelling, or offering other varieties.
- Normalizing spaces or case before the visitor reads the reply.
- Storing queries or showing history across visits.
- Accounts, payments, and any client other than the public web page.

## seams

| Actor | Repo | What they own |
|---|---|---|
| Visitor | — | Types the name and reads the reply or the failure notice |
| Web page | orange-man-web | Submit, visible reply, and failure notice |
| API | orange-man-api | Accept the variety and return the same characters |

## open-questions

1. A blank or whitespace-only submit must not show an echoed variety. Whether the page refuses it before a request, or the API refuses it, is still open. The visitor-visible result is the same either way.
