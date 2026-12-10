---
title: I let Claude Opus manage a 0.5B intern. Adding middle managers made it worse
---

# I let Claude Opus manage a 0.5B intern. Adding middle managers made it worse

*Six rounds of a frontier model coaching tiny local models through a markdown parser, without writing a single line of code itself.*

---

I run local models on a 16 GB M2 Mac mini, and I wanted to find the exact point where better prompting stops working and you just need a bigger model. So I set up a test where Claude Opus acts as the coach and a tiny Qwen2.5-Coder model, running locally through `mlx_lm.server`, does the actual coding. The target is a markdown-to-HTML converter that passes 12 unit tests. Opus can guide the worker, but it can't write any code.

Most experiments like this break on turn one because an unrestricted coach will just write the whole solution inside its prompt and tell the small model to print it back verbatim. At that point, you've built the world's most expensive `echo` command.

## How the test works

To keep Opus honest, every prompt passes through a linter before the worker sees it. The linter blocks backticks, Python keywords, method calls like `.split`, brackets, regex escapes, and standard library names such as `replace`, `join`, or `match`; if Opus wants a specific behaviour, it has to describe the steps in plain English. Rejected prompts don't cost a turn, and each round caps out at 15 worker turns.

Before turn one, Opus wrote 12 tests and locked the file with a checksum so nothing could drift between rounds. I slipped in two ugly edge cases of my own (`**bold *and italic* inside**`, plus a code span containing both asterisks and HTML) to make sure the suite didn't quietly favour what tiny models find easy.

I tested two harness modes using about 250 lines of Python that logged every prompt, reply, score, and token count:

* **Architect mode:** the worker writes one function per turn, and the harness assembles `md.py`.
* **Hardcore mode:** the worker reads its own `md.py` and must output the entire updated file every turn.

## The scores

| Worker | Architect (one function per turn) | Hardcore (whole file per turn) |
| --- | --- | --- |
| **Qwen2.5-Coder 0.5B** | 2/12 | N/A |
| **Qwen2.5-Coder 1.5B** | 9/12 | 5/12 |
| **Qwen2.5-Coder 3B** | **12/12** in 10 turns | 3/12 |
| **3B to 1.5B to 0.5B chain** | 3/12 | N/A |

Look at the 3B row. Jumping from 1.5B to 3B in architect mode solved the whole suite with five turns to spare, yet in hardcore mode the 3B actually scored *lower* than the 1.5B. On this task, how you structure the harness matters far more than doubling the model size. Each cell is a single run, so the 5-versus-3 gap is likely noise, but 12 versus 3 is not.

## What a 1.5B model does with plain English

Over 15 turns in round 1, the 1.5B model failed in ways that were almost comically consistent. Give it four steps and it reliably dropped the fourth, which broke bold and italic formatting, three of the four block types, and the `<p>` wrapper. Negative instructions fared even worse: telling it not to define `escape_html` failed three separate times, and once it shipped a stub `render_inline` containing only `pass` that would have overwritten the working version if the harness hadn't stepped in.

It also took English phrases literally. "Three hashes followed by a space" turned into `startswith('#{3} ')`, shoving regex syntax into a plain string method, while labelling cases "Prefix A, B, C" produced `startswith('# A')`. Even the anti-cheat rules backfired once: because Opus couldn't type a backtick, the worker never saw one inside quotes and wrote ``text.split(`)``. The logic was right, but the file wouldn't parse.

What finally worked for headings after three failed attempts was describing a counter loop step by step: "Make a counter n. While n is smaller than the length and the character at position n is a hash, add one to n."

Opus tripped its own linter five times in round 1. Four were normal English words that happen to be Python names ("escape", "replace", "list", "group", "match"), while one was a genuine slip ("you may import the re module"). Even when a frontier model tries to follow the rules, code-shaped hints leak into its prose.

## Hardcore mode and the copy-back wall

I expected hardcore mode to cause forgetting, where the model rewrites the file and drops working code. Instead, I hit the opposite problem: **once a small model sees its own file, it just sends it back.**

The 1.5B hit 5/12 on turn two and never moved again over the next 13 turns. When Opus pointed out a broken line, the model either echoed the file unchanged or appended a second copy of the function with the exact same bug intact. Telling it to "write it fresh, no lookbehind" didn't stop it from copying the broken lookbehind regex straight into the new function.

For the 3B hardcore run, I added a `noop_turns` counter and watched it return `md.py` unchanged in 4 of 15 turns, starting when the file was only 15 lines long. That rules out a context-length limit, and bumping the temperature to 0.7 didn't break the habit either. The strange part is that the 3B wrote *new* functions cleanly on the first try (`emphasize`, `render_items`, and `render_block` all worked immediately), yet every attempt to edit an existing function failed. It echoed the file, edited the wrong branch, or renamed `escape_html` when asked to add `escape_text`. On its final turn, Opus asked for a two-line wrapper; the 3B deleted all four working functions and pasted old paragraph-only code into both new ones.

The only trick that worked was to stop asking for edits altogether and ask for a new function at the bottom of the file, relying on Python's rule that the last definition wins.

I also owe the 1.5B a small apology. For two turns in round 2a, I watched backslashes double from `\*` to `\\*` to `\\\\*` and blamed the model, until I realized my own harness was saving code through `ast.unparse`. That rewrote `r'\*'` as `'\\*'`, so on the next turn the worker added the `r` back and multiplied the slashes again. Saving the worker's raw source text fixed it. Always check your own pipeline before blaming the weights.

## The 0.5B sits below the floor

Replaying the best round-1 prompts on the 0.5B model gave **0/12 after 7 turns**. Over those turns it repeated one comment line until it hit the token limit, pasted Opus's entire prompt into a docstring, and broke every rule in its system prompt. It invented helper functions that didn't exist and ran all four branches of `render_block` in sequence instead of picking one.

Only one prompting style got anything through: naming every variable and giving one action per step ("Step one: a variable `safe` holds `escape_html` of `block`"). That dragged it from 0 to 2.

## Round 4: Corporate Telephone

At that point, the obvious bad idea was building an org chart. Opus (CTO) could only talk to the 3B (Tech Lead) in plain English; the 3B wrote function specs for the 1.5B (Senior); the 1.5B turned those into variable-by-variable steps for the 0.5B (Intern). Only the Intern could write Python. Whenever a manager tried to include a code block, "HR" (the harness) blacked it out before passing the message down and logged a violation.

The chain finished at **3/12**, beating Opus coaching the 0.5B directly (2/12) while losing to every other setup. Talking straight to the 3B had scored 12/12 in 4.4k worker tokens and 28 seconds; the management chain burned roughly 24k tokens and 194 seconds.

| Layer | Tokens | Code blocks HR blacked out |
| --- | --- | --- |
| Tech Lead (3B) | 8,793 | **34** |
| Senior (1.5B) | 9,552 | 15 |
| Intern (0.5B) | 5,638 | N/A |

A few moments from the logs are hard to make up:

* **Turn 1:** The Tech Lead invented wrong examples in its spec, so the Senior ignored them and switched to a character-by-character loop that can't double-escape. The Intern wrote it cleanly, meaning middle management improved the design by accident.
* **Turn 3:** After being warned that HR deletes code, the Senior replied with four code blocks. HR blacked them all out, leaving the Intern with four empty headings; it responded by writing `re.sub(r'\b\w+\b', '', text)`, a function that deletes every word in the input, and explained that this was the intended behaviour.
* **The Tech Lead couldn't stop coding:** The 3B racked up 34 HR violations compared to 15 from the 1.5B, peaking at fourteen code blocks in a single spec.
* **Step 0 saved the `def` line:** Whenever the function name sat in a header sentence, the Senior dropped it and the Intern emitted loose statements. Putting it in "Step 0: write a function named `render_block`" fixed it every time.
* **Literalism at the bottom:** In three late turns, both managers passed a step down word for word and only the Intern broke it. "Newline, optional spaces, another newline" became `\n\s*`, "quote mark, backtick, quote mark" became `replace` calls on quote marks, and "the character whose code is 96" became `tick = 96`.

Middle management did help in one real way: the 0.5B never fell into an infinite comment loop. When coached directly in round 2b, it looped on turn one; behind two managers breaking everything into short numbered steps, it stayed on track every turn.

I also noticed that small Qwen models barely read their system prompts. Every role and the "no code" rule lived in the system prompt, and the models ignored them. Putting "hand down these steps exactly" in the *user* message worked immediately, getting the Senior to copy the Tech Lead word for word across three turns.

## Practical takeaways

If you want to use tiny local models for code, stop showing them an existing file and asking for an edit. Function-level isolation beat whole-file rewrites across the board, and the gap widened as the model grew (from 9 vs. 5 at 1.5B to 12 vs. 3 at 3B).

Below 3B, you aren't filling gaps in the model's Python knowledge; you're working around its habits. The 1.5B already knew `re.sub`, it just couldn't track four steps at once. Prompts that work at that scale read like assembly in English: named variables, one action per line, and exact positions ("the character at position zero") instead of descriptions ("starts with"). Functions with multiple branches broke every model size until I split them into small helpers behind a short dispatcher.

As for chaining models together, each extra layer found a new way to distort the spec, and the weakest model still held the pen at the end.

## Limitations

Every cell in the table is a single run, mostly at temperature 0, which makes the results reproducible rather than statistically broad. Opus also learned what worked between rounds, so later runs reflect both the setup and a more experienced coach (replaying the exact round-1 prompts on the 0.5B and 3B helped check for this). I patched the harness twice during the experiment and logged both changes: fixing the `ast.unparse` bug and locking `save_function(name)` so a stray `pass` stub couldn't overwrite working code.

Finally, I didn't measure Opus's exact dollar cost. It wrote around 5k tokens of instructions to get roughly 1.5k tokens of code out of the 1.5B, and re-reading the full conversation every turn pushed its real input count far higher. It's easily the most expensive way to build a markdown parser I've tried.
