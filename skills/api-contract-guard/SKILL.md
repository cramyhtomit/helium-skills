---
name: api-contract-guard
description: Rules for changing a FastAPI route or Pydantic model without breaking the web and mobile clients — find the callers first, keep changes additive for apps already shipped, and file the client-side work. Use automatically when a route path, method, request or response model, status code, or auth requirement changes, or when a client's API call is edited.
---

# API contract guard

The API has clients that are not in this diff and sometimes not in this repository. A change that
compiles, passes its tests, and breaks every phone in the field is the normal failure here.

## The contract is wider than the route signature

A **Pydantic response model is public**. Renaming a field, changing its type, or making an
optional field required is an API change even though no route moved and no test failed.

The full surface: path, method, path and query parameters, request body shape, response body
shape, field types and nullability, status codes, error body shape, auth requirement, pagination
shape, and enum values.

## Find the callers before you change it

Every time, before editing:

```bash
grep -rn "<the route path>" --include=*.ts --include=*.tsx --include=*.js .
grep -rn "<the field name>" --include=*.ts --include=*.tsx .
```

Search the web client and the mobile client separately — they are often the same call written
twice. A field name grep matters as much as the path: a client destructuring a field you renamed
gets `undefined`, not an error, and shows a blank where the value was.

If a client lives in another repository, say so and stop rather than assuming it does not exist.

## Web ships together. Mobile does not.

This is the rule that decides everything else.

- **The web SPA deploys with the API.** A breaking change is fine if the client change ships in
  the same release. Update both in the same commit.
- **The mobile app on someone's phone is a version you cannot force-update.** Old builds keep
  calling the old contract for as long as people postpone updating. For anything mobile calls,
  changes must be **additive**: add the new field, keep the old one populated, and only remove it
  after a deprecation window the user agrees to.

Do not let the web case set the rule for both. "We updated the client" is only an answer for the
client that ships with the API.

## Safe, and not safe

**Additive and safe:** a new optional response field; a new optional request field or query
parameter with a default; a new route; a widened accepted input.

**Breaking, and needs the treatment above:** removing or renaming a field or route; changing a
type; making a response field nullable, or a request field required; changing a status code or
the error body shape; adding or tightening auth; changing pagination; adding an enum value a
client's exhaustive switch does not handle.

Nullability is the one most often missed. A client that assumes a field is always present crashes
on `null` just as hard as on a missing field.

## When you find a break

- **Web client** — fix it in the same commit. It ships together, so a split leaves a window
  where main is broken.
- **Mobile client** — file it with `/he:add-issue` or `/he:add-feature`, and note the dependency in the
  item. Do not ship the API change until the additive path is in place, or you have shipped the
  outage yourself.
- **A change the user asked for that breaks a shipped app** — say so once, plainly, with the
  deprecation option, then do what they decide. It is their call, and it is only their call if
  they know.

## Before you finish

- The OpenAPI schema regenerated, and any client types regenerated from it.
- A test asserting the response shape, not only the status code. `assert r.status_code == 200`
  passes happily while the body is wrong.
- Contract changes named in the commit message, so `/he:review-branch` and the next reader can
  see them without diffing the models.
