---
name: prompt-builder
description: >-
  Builds finished, copy-pasteable Claude prompts using the Anthropic method (role,
  business context, stable info before variable data, data separated from instructions,
  explicit reasoning order, imposed output format, an escape hatch for uncertainty).
  Use this skill WHENEVER the user asks to create, write, generate, draft, improve, fix,
  structure, refactor or optimize a prompt — in English ("write/generate a prompt for X",
  "make me a prompt", "improve this prompt", "turn this into a prompt", "structure this
  prompt") or in French ("génère-moi / fais-moi un prompt", "écris un prompt pour",
  "améliore ce prompt", "transforme ça en prompt", "structure ce prompt"). Covers system
  prompts, agent prompts, extraction / classification / rewrite / review prompts, and
  reusable templates — even when the request is vague, the Anthropic method is not named,
  or the user just pastes a rough draft and asks to make it better. When in doubt and a
  prompt is plausibly the deliverable, trigger this skill rather than answering ad hoc.
license: MIT
---

# Prompt Builder

This skill turns a vague ask ("make me a prompt for X") into a **finished, copy-pasteable, production-ready Claude prompt**. It is an action tool that produces the deliverable — not a lecture on prompting.

Why it exists: a good prompt is more than a request. It gives Claude a role, the business context, the data isolated from the instructions, an explicit reasoning order, constraints, an exact output format, and an escape hatch when information is missing. Improvising those blocks every time yields uneven prompts. This skill makes them systematic.

## 1. Decide: ship or ask 1-2 questions

Judge whether the request is clear enough. **Default to shipping** — a usable first draft beats an interrogation.

Ask a question (1 or 2 max) **only** when an ambiguity truly blocks drafting, typically:
- **Prompt target** — is it a *system prompt*, a one-off user prompt, or a *reusable template* to parameterize?
- **Output format** — JSON, Markdown, prose, table, verdict tag? (only if it changes the whole structure)
- **A datum the prompt is meaningless without** (e.g. "summarize" — for whom, in how many words?).

If you can pick a reasonable default, pick it, ship, and flag the assumption in one line. Don't wait on details you can leave as a `{{placeholder}}`.

## 2. Pick the prompt shape

Match the structure to the task — don't slap a heavy template onto a simple ask:

| Request type | Prompt shape that pulls its weight |
|---|---|
| Simple one-off task | `<task>` + `<output_format>`, the rest optional |
| Analysis / extraction / classification | Stable schema or label set in `<background>`, data in `<input_data>`, explicit reasoning order, strict `<output_format>` |
| Rewrite / edit | `<task>` + tone/length `<constraints>`; source text isolated in `<input_data>` |
| Review / judge / scoring | Criteria or rubric in `<background>`, `<instructions>` with a fixed evaluation order, verdict + confidence in `<output_format>` |
| Agent / system prompt | `<role>` + behavior + `<constraints>` + tool-use rules + edge cases |
| Reusable template | Full scaffold with marked `{{placeholders}}` |

## 3. Build with the XML scaffold

Claude reads explicit structure well. Use XML-style tags, but **include only blocks that pull their weight** — an empty or decorative block is noise.

```xml
<role>You are [precise role and its expertise].</role>

<context>
[Why the task exists; the business/product/user stakes; what "good" looks like.]
</context>

<task>Your task is to [concrete expected outcome].</task>

<background>
[STABLE info: rules, definitions, document structure, scoring grid, conventions.
Put this BEFORE the variable data — it is cache-friendly and stops Claude guessing.]
</background>

<input_data>
[VARIABLE data to analyze, isolated from the instructions. For a template, put
placeholders here: {{transcript}}, {{user_message}}, {{csv_rows}}.]
</input_data>

<instructions>
1. First identify the explicit facts.
2. Separate facts from assumptions.
3. Apply the rules from <background>.
4. Flag any ambiguity or missing data.
5. Produce the answer in the required format.
</instructions>

<constraints>
- Do not invent information or assume data that is absent.
- If a conclusion is uncertain, say so and give a confidence level.
- Follow the output format exactly.
</constraints>

<examples>
[1-3 examples ONLY if the task is subjective, has edge cases, or the output
style matters. Otherwise omit — examples are powerful but token-costly.]
</examples>

<output_format>
[The exact format: JSON schema, Markdown template, verdict tag, etc.]
</output_format>

<final_reminder>
[Restate the 1-2 critical rules, right before the answer.]
</final_reminder>
```

## 4. Claude-specific reflexes

- **Data ≠ instructions** — never mix them in one block (clarity + prompt-injection safety).
- **Stable context first, variable data last** — better caching, fewer guesses. (Prompt caching is a generic Claude best practice; you don't need to know the model.)
- **Explicit reasoning order** — telling Claude what to look at first measurably improves accuracy on analysis/extraction.
- **Impose the output format** whenever the output is consumed by code or a human in a hurry. Show the literal schema or template, not a description of it.
- **Escape hatch for uncertainty** — always allow "undetermined / low confidence / missing info" instead of forcing an answer.
- **Examples are costly** — reserve them for subjective tasks or genuine edge cases.
- **Model-agnostic by default** — don't hardcode a model name in the generated prompt unless the user is writing an explicit API call.
- **Reason with the model, don't shout at it** — a short "do X first because Y" lands better than a stack of ALL-CAPS MUSTs.

## 5. Quality gate (self-check before delivering)

- [ ] Role and task are unambiguous.
- [ ] Data is separated from instructions.
- [ ] Important rules are explicit, and the *why* is stated.
- [ ] Output format is imposed.
- [ ] The "missing info / uncertain" case is covered.
- [ ] No empty or decorative block; nothing forces Claude to invent.
- [ ] Every fenced code block opens and closes correctly.

## 6. Delivery format

Always deliver in this shape:

1. The finished prompt in **one fenced code block** (`xml` or `text`), copyable in one go, with `{{placeholders}}` visible.
2. Below it, **3-5 lines max** of "why structured this way": what the key choices (role, order, format, guardrails) buy you. Not a wall of text.
3. If you made a default assumption (step 1), state it in one line.

Answer in the user's language (FR or EN). The *generated* prompt may target another language if the task requires it — ask only if that is genuinely unclear.

## Example

**User input (EN):** "write me a prompt that turns my meeting notes into a list of action items"
*(FR equivalent: « fais-moi un prompt qui transforme mes notes de réunion en liste d'actions »)*

**Delivered prompt:**

```xml
<role>You are a chief-of-staff who distills meeting notes into clear action items.</role>

<context>
The notes below are raw, unstructured jottings from a team meeting. The output
will be pasted into a task tracker and assigned the same day, so each item must
stand on its own. Accuracy beats completeness.
</context>

<task>
Extract every action item from the meeting notes as a checklist.
</task>

<background>
A valid action item has: a clear action (starts with a verb), an owner if one is
named, and a due date if one is mentioned. Decisions, FYIs, and open questions
are NOT action items — keep them out of the checklist.
</background>

<input_data>
{{meeting_notes}}
</input_data>

<instructions>
1. First read the notes and locate every commitment or task someone agreed to do.
2. For each one, identify the action, the owner (if named), and the due date (if named).
3. Reword the action as a self-contained instruction a stranger could execute.
4. If an owner or due date is not stated, leave it blank — do not guess.
</instructions>

<constraints>
- Do not invent owners, dates, or tasks that are not in the notes.
- Each item starts with an action verb.
</constraints>

<output_format>
## Action items
- [ ] [action] — owner: [name or "unassigned"] — due: [date or "—"]

## Decisions & FYIs (not actionable)
- [point] (or "none")
</output_format>

<final_reminder>
Use only what is in the notes. Blank owner/date is fine; a guessed one is not.
</final_reminder>
```

**Why structured this way:** `role` + `context` set the stakes (items get assigned the same day, so each must stand alone). `background` defines "action item" up front as stable info, so Claude stops guessing what counts. The numbered `instructions` give an extraction order — find commitments first, then attributes, then reword — which raises accuracy. `output_format` is a fixed checklist a tracker can ingest, and the blank-don't-guess rule plus the `final_reminder` form the escape hatch against fabricated owners and dates.
