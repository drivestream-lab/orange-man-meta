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

# Readiness — INIT-ORANGE-001

## impact

Catalogue only. No as-built check.

- **orange-man-web** cares on both candidates: the echo page on 1, the list page on 2.
- **orange-man-api** cares only on candidate 1, which returns the typed variety. Candidate 2 does not use it.
- **orange-man-meta** holds the candidates. It does not serve the visitor.

## grounding

Candidate 1 seams are the visitor, `orange-man-web`, and `orange-man-api`. Candidate 2 seams are the visitor and `orange-man-web`. Both match the catalogue. No seam conflict. This is not a map of the service trees.

## questions

No new blocking question. The list names are already in candidate 2: Cara Cara, Navel, and Blood, in that order. The echo answers are already in candidate 1. Log: `docs/readiness/INIT-ORANGE-001/questions.md`.

## eval

| n | Structure | Handover |
|---|---|---|
| 1 | Typed echo: capabilities, condition/result requirements, journey, negative paths, web and API seams, WHAT not HOW. Failure notice and unchanged characters are stated. | **yes** |
| 2 | List and choose: capabilities, condition/result requirements, journey, negative paths, page-only seam, WHAT not HOW. The list is Cara Cara, Navel, and Blood, in that order. | **yes** |

**Compare:** Candidate 1 is a visitor typing one variety and reading the API’s returned characters, including a failure notice when the API returns none. Candidate 2 is a visitor picking one of three fixed names on the page, with no API.

**Recommend:** promote candidate **1**. The initiative is the API echo of a typed variety. Candidate 2 never calls the API, so it does not do that job. The PM may name the other candidate anyway.
