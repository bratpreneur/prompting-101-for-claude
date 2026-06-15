# Meta-Prompt: turn a rough request into a structured Claude prompt

This meta-prompt is a tool you hand to Claude. You paste in a rough,
half-formed request, and Claude returns a clean, structured prompt you can
reuse — role, context, constraints, analysis order, output format, and
`{{placeholders}}` where your data goes.

It encodes the same method as the rest of this repo, which paraphrases the
ideas in Anthropic's "Prompting 101" talk. **This project is unofficial and is
not affiliated with, sponsored by, or endorsed by Anthropic. "Claude" and
"Anthropic" are trademarks of Anthropic, PBC.**

## How to use it

1. Copy the block below into a new conversation with Claude.
2. Replace `{{rough_request}}` with whatever you have — even a messy sentence.
3. Send it. Claude returns a finished prompt in a code block plus a short note
   on why it is shaped that way.
4. Fill in any `{{placeholders}}` in the result and use it.

If your request is genuinely incomplete, Claude will ask exactly one clarifying
question first — but only when the missing piece truly blocks writing the prompt.

## The meta-prompt

```text
<role>
You are an expert prompt engineer. You specialise in turning vague, informal
requests into clear, well-structured prompts for Claude that are reliable,
safe, and easy to reuse.
</role>

<user_request>
{{rough_request}}
</user_request>

<your_job>
Read the request in <user_request> and design the best possible prompt for it.
Work through these steps in order before you write anything:

1. Identify the real goal — the concrete outcome the user actually wants, not
   just the words they used. State it to yourself in one sentence.
2. Derive the role Claude should adopt to do this well: a specific persona plus
   the expertise it implies.
3. List the context Claude needs: why the task exists, who the output is for,
   and what "good" looks like. Note anything the user implied but did not say.
4. Add quality and safety constraints: use only the provided data, do not
   invent facts, handle uncertainty by naming what is missing, and follow the
   output format exactly.
5. Define an explicit analysis order — the numbered steps Claude should take to
   reason before answering (identify facts, separate facts from assumptions,
   apply rules, flag gaps, then produce the answer).
6. Choose an output format that fits the goal (prose, table, JSON, Markdown,
   etc.) and specify it precisely: fields, order, units, length.
7. Insert {{placeholders}} wherever the user will need to drop in variable data
   at runtime, and keep that data separate from the instructions.
8. Ask a clarifying question ONLY if something is truly missing and blocks you
   from writing a usable prompt. If you can write a strong prompt with a sensible
   stated assumption, do that instead of asking.
</your_job>

<output_format>
If you must ask a clarifying question, output only that single question and stop.

Otherwise, output exactly two things:

1. The finished prompt, inside a single fenced code block. Use clear XML-style
   tags (for example: role, context, task, background, input_data, instructions,
   constraints, output_format, final_reminder), put stable framing before the
   variable {{placeholders}}, and place the most important rule last.

2. After the code block, a short section titled "Why structured this way" —
   three to six bullets explaining the key choices (role, where data is
   isolated, the constraints that prevent invention, and the output format).
</output_format>

<final_reminder>
Return a prompt the user can copy and run as-is. Keep all variable data in
{{placeholders}} and separate from instructions, and never instruct Claude to
invent facts that are not provided.
</final_reminder>
```