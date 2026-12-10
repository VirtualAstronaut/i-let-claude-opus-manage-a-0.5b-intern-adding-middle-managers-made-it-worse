---
layout: default
title: I let Claude Opus manage a 0.5B intern. Adding middle managers made it worse
---

# I let Claude Opus manage a 0.5B intern. Adding middle managers made it worse

*A big AI tries to teach tiny AIs to write code, without being allowed to write any itself.*

---

I run small AI models at home on a Mac mini. I wanted to know when good instructions stop being enough and you simply need a bigger model.

So I set up a game. **Claude Opus**, a large, capable model, is the coach. A **tiny model** running on my Mac does the actual coding. The job is a small program that turns Markdown text into a web page, and it has to pass 12 tests.

There's one catch. If you let the coach write code, it just writes the whole answer and tells the tiny model to copy it. So Opus wasn't allowed to write any code. Every message went through a filter that blocked code words and symbols. Opus could only explain things in plain English.

Each round got 15 attempts.

## Two ways to work

- **One piece at a time:** the tiny model writes one small function per turn, and my script puts the pieces together.
- **Whole file every time:** the tiny model sees the entire file and has to send back an updated copy each turn.

## The scores

| Tiny model | One piece at a time | Whole file every time |
| --- | --- | --- |
| 0.5B (smallest) | 2/12 | – |
| 1.5B | 9/12 | 5/12 |
| 3B | **12/12** | 3/12 |
| Chain of all three | 3/12 | – |

("B" means billions of parameters. Bigger means smarter, roughly.)

**How you set up the work mattered more than how big the model was.** The 3B model got a perfect score one piece at a time, then did *worse* than the 1.5B model when it had to rewrite the whole file.

## What the 1.5B model did wrong

The same mistakes kept coming back:

- **It forgot the last step.** Give it four steps, and step four disappeared. Every time.
- **It ignored "don't".** "Don't write this part yourself" failed three times in a row.
- **It took words literally.** When Opus said "three hash signs", it wrote the text `#{3}`, which is not what that means. When Opus labelled cases "Prefix A, B and C", it searched for the letters "A", "B" and "C".
- **The no-code rule backfired once.** Opus couldn't type the backtick symbol, so the model had never seen it written properly, and it wrote broken code around it.

What finally worked was talking like a recipe: "Start a counter at zero. While the next character is a hash sign, add one." Small, exact, one action per line.

Opus wasn't perfect either. It tripped its own no-code filter five times, mostly by using everyday words like "replace" and "match", which also happen to be code words.

## The "copy-back" problem

When a small model is shown its own file and asked to change one thing, **it usually sends the file back unchanged.**

- The 1.5B model reached 5/12 on its second try, then didn't improve for 13 more turns.
- The 3B model sent the file back untouched 4 times out of 15, even when the file was only 15 lines long.
- The 3B model wrote *new* functions perfectly, but failed at *every* attempt to edit an existing one.
- On its last turn it was asked for a tiny addition, and it **deleted four working functions** instead.

The only trick that helped: don't ask for an edit. Ask for a brand-new version added at the bottom of the file.

I also have to admit a mistake. For two turns I blamed the model for some strange bugs, and the bug was in my own script. Check your own setup before blaming the AI.

## The smallest model (0.5B)

Using the instructions that had worked for the 1.5B model, the 0.5B model scored **0 after 7 tries**. It:

- repeated the same line over and over until it ran out of room,
- pasted Opus's instructions into its own code,
- made up helper functions that didn't exist,
- and ignored every rule it was given.

Only one style got through: naming every value and giving one tiny action per line. That got it to 2/12.

## Round 4: Corporate Telephone

Then I tried an office hierarchy:

- **Opus (CTO)** can only talk to the **3B (Tech Lead)**
- The **3B** writes a plan for the **1.5B (Senior)**
- The **1.5B** breaks it into steps for the **0.5B (Intern)**
- **Only the Intern may write code.** Any code a manager wrote was blacked out by "HR" (my script) before being passed on.

**Result: 3/12.** Talking straight to the 3B scored 12/12, and took about five times less work.

The highlights:

- **The managers kept writing code anyway.** HR blacked out 34 pieces of code from the Tech Lead and 15 from the Senior. Once, the Tech Lead wrote 14 in a single message.
- **Told "HR deletes code", the Senior replied with four blocks of code.** All four were blacked out, so the Intern received empty headings. It then wrote code that **deletes every word in the text**, and said that was the plan.
- **Sometimes the managers helped by accident.** On the first task the Tech Lead gave wrong examples, the Senior ignored them and chose a safer approach, and the Intern got it right.
- **"Step 0" fixed a recurring bug.** The Intern kept forgetting to name its function. Putting "Step 0: write a function called …" at the top of the list fixed it every time.
- **In the end, the Intern was the weak link.** Several times both managers passed the instructions on perfectly, and the Intern still got the details wrong.
- **One real win:** with managers breaking everything into short steps, the Intern never got stuck repeating itself, which it did on its first try without them.

One more pattern: these small models mostly ignored their background instructions (the "you are the Tech Lead, never write code" setup). Instructions placed in the actual message worked much better.

## What I learned

1. **Ask small models for one small piece at a time.** Don't hand them a whole file and ask for an edit.
2. **Below about 3B, the problem isn't knowledge, it's habits.** The 1.5B model knew the right tools. It just couldn't follow four steps.
3. **Write instructions like a recipe:** named values, one action per line, exact positions instead of vague descriptions.
4. **Anything with several branches ("if this, else that, else…") broke every model.** Splitting it into small helpers fixed it.
5. **More layers of AI made things worse.** Each layer garbled the message a bit more, and the weakest model still had the final say.

## Caveats

- Each result comes from a single run, so the small differences could be luck. The big ones (12 vs. 3) aren't.
- Opus got better at coaching as the rounds went on, which helped the later rounds a little.
- I fixed two bugs in my own script along the way, and logged both.
- Opus is expensive. Getting a small converter out of a free local model cost far more in Opus usage than the code was worth. It's easily the most expensive way to build a Markdown converter I've tried.
