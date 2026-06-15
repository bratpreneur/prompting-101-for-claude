# Prompt Quality Checklist

Run through this before you ship a prompt to Claude. If you can't tick a box, that's usually where the model will surprise you. This checklist distills the principles from Anthropic's "Prompting 101" method — see [`method/prompting-101.md`](method/prompting-101.md) for the reasoning behind each item, and [`common-mistakes.md`](common-mistakes.md) for the failure modes these checks prevent.

> This is an unofficial, community-maintained checklist. It is not affiliated with, sponsored by, or endorsed by Anthropic, and it paraphrases the ideas in Anthropic's "Prompting 101" material in our own words. "Claude" and "Anthropic" are trademarks of Anthropic, PBC.

## Role and task
- [ ] **The role is clear.** The prompt states who Claude is acting as (e.g. "You are a support-ticket triager") so its tone, depth, and priorities are anchored.
- [ ] **The task is clear.** There is one unambiguous primary goal, stated as an instruction, not hinted at.

## Context and inputs
- [ ] **Business context is given.** Claude knows *why* the task matters and how the output will be used, so it can make sensible judgment calls.
- [ ] **Data is separated from instructions.** Inputs (documents, user text, records) live in their own clearly delimited block (e.g. XML tags), never blended into the instructions. See [`templates/prompt-template.xml`](templates/prompt-template.xml).

## Rules and reasoning
- [ ] **Important rules are explicit.** Constraints, edge cases, and "do not" boundaries are written out rather than assumed.
- [ ] **Analysis order is indicated.** When the task has steps, the prompt says what to do first, second, and last (e.g. "First extract the dates, then classify, then summarize").

## Output
- [ ] **Output format is imposed.** The shape of the answer is specified — JSON schema, a heading layout, a single word, a table — so results are predictable and parseable.

## Honesty and uncertainty
- [ ] **Uncertainty cases are handled.** The prompt allows answers like "undetermined" or "low confidence" instead of forcing a confident guess.
- [ ] **Missing-information behavior is defined.** Claude is told what to do when the data needed isn't present (ask, flag it, return a default, or skip).
- [ ] **The prompt never forces the model to invent.** Nothing in the wording pressures Claude to produce a fact, value, or citation it cannot ground in the provided input.

## Before you call it done
- [ ] You ran the prompt on at least one real input and read the output critically.
- [ ] You tried an awkward or empty input to see how it degrades.