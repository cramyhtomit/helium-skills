---
name: project-language
description: Maintain project-language.md, the glossary of what this project's own nouns mean. Use when a domain term is being defined, when the user uses a vague or overloaded word for something specific, when code and conversation disagree about what a thing is called, or when another skill needs the project's vocabulary.
---

# Project language

`project-language.md` at the repo root is the glossary of the nouns this project actually uses.
The developer is the domain expert; this file is where their vocabulary gets written down so an
agent reading the repo cold uses the same words to mean the same things.

It is a glossary and nothing else. No implementation details, no architecture, no plans, no
scratch notes. Those belong in `CLAUDE.md`, `project_architecture/`, or a feature file.

## The format

```markdown
# Project Language

<One or two sentences: what this project is, in domain terms.>

## Terms

**Order**
A customer's committed request for goods, priced and payable.
_Avoid:_ purchase, transaction

**Invoice**
A request for payment sent to a customer after delivery.
_Avoid:_ bill, payment request

**Customer**
A person or organization that places Orders. Distinct from a User, who signs in.
_Avoid:_ client, buyer, account
```

Four rules:

- **Be opinionated.** When several words exist for one concept, pick one and list the rest under
  `_Avoid:_`. A glossary that permits synonyms has not done its job.
- **Define what it IS, not what it does.** One or two sentences, hard stop.
- **Only this project's own nouns.** Timeouts, retries, repositories, and DTOs are general
  programming concepts — they belong nowhere near this file, however often the code uses them.
  The test: would a competent developer joining a *different* project already know this word?
  Then leave it out.
- **Group under subheadings** once natural clusters appear. A flat list is fine until it isn't.

## What to do during a session

**Challenge conflicts immediately.** If the user uses a term in a way the glossary contradicts,
say so on the spot: "The glossary defines *cancellation* as the customer withdrawing before
dispatch, but you seem to mean a refund after delivery — which is it?"

**Sharpen fuzzy words.** When a word is doing too many jobs, propose a precise one: "You said
*account* — do you mean the Customer or the User? Those are different things here."

**Cross-check against the code.** When the user describes how something works, check whether the
code agrees. A contradiction is worth raising: "Your code only cancels whole Orders, but you just
described cancelling single lines — which is right?" Often the answer reveals a missing term.

**Write it down the moment it settles.** Update `project-language.md` in that turn, not at the
end of the session. A term agreed and not recorded is a term that will be re-litigated.

**Let it stay small.** A glossary of eight sharp terms beats forty vague ones. Add a term when
getting it wrong would cause a real mistake; leave it out otherwise.

## Where it comes from

`/he:ready-steady-begin` seeds this file during its scan of an existing codebase, from the nouns
the code actually keeps using. That first draft is a proposal — it was written by reading code,
not by knowing the business — so walk the user through it and let them correct it. Their
corrections are the valuable part.

Link it from `CLAUDE.md` with one line rather than inlining the glossary, so it costs a pointer
per turn instead of the whole file.

$ARGUMENTS
