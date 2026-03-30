# Example: Revise against a brief

This example provides two files you can attach to a Claude conversation to demonstrate how AI can revise a document against a style guide. It supports the "Revise against a brief" live demo in Session 1.

## The files

### `draft-memo.md` — A travel policy announcement

This memo announces a new travel policy. It's written in a stiff, bureaucratic tone that's common in corporate communications but hard to read:

- **Passive voice throughout.** "It has been determined," "employees are required to," "requests submitted outside this timeframe will be subject to." Nobody is doing anything — things are just happening.
- **Legalese.** "Herein," "no fewer than," "shall take effect," "pertaining to." This is a staff email, not a contract.
- **Impersonal language.** "All personnel," "employees must," "the organisation." It reads like it was written by a policy manual, not a person.
- **Long, dense sentences.** Several sentences run past 30 words, packing multiple ideas into a single clause-heavy structure that's easy to lose track of.
- **Buried actions.** The things people actually need to do (book 10 days ahead, submit expenses within 15 days) are wrapped in formal language instead of stated plainly.
- **Veiled compliance threat.** The memo ends with "non-compliance may result in disciplinary review" — the kind of passive threat that makes people feel talked down to rather than informed.

### `style-guide.md` — An internal communications style guide

This style guide describes how internal communications should sound. It directly contradicts the patterns used in the draft memo:

- **Active voice.** The guide says to name who decided and why, not hide behind "it has been determined."
- **Plain language.** "Use" not "utilise." "Before" not "prior to." "About" not "pertaining to." It includes a table of specific before/after rewrites.
- **"You" and "we."** Write to people, not about them. "You'll need to submit expenses" rather than "all employees are expected to submit."
- **Short sentences.** If a sentence has more than 25 words, split it.
- **Lead with what matters.** Put the most important information first — what's changing and what people need to do.
- **No legalese, no passive threats.** The guide explicitly calls out phrases like "shall take effect," "herein," and "non-compliance may result in" as things to avoid.

## Why the contrast works

The draft memo violates nearly every rule in the style guide. This is deliberate. When you attach both files to a Claude conversation and ask it to revise the memo to match the style guide, the result isn't cosmetic — it's a fundamentally different-sounding document. That makes for a compelling live demo where the audience can see real, visible changes rather than minor tweaks.

## How to use this in the demo

1. Open a Claude conversation (web or desktop app).
2. Attach both files to the conversation.
3. Type something like:

> I've attached a draft memo and our internal comms style guide. Please revise the memo to follow the style guide. Keep all the same information — just change the tone, structure, and language to match.

4. Walk through the output with the audience. Point out specific changes: passive to active voice, legalese replaced with plain language, long sentences broken up, "you" and "we" instead of "all personnel."
