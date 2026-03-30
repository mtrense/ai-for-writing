# AI for the Rest of Us

A practical guide for non-engineers who want to get better, more reliable results from AI tools — with minimal exposure to engineering tools and concepts.

## Project purpose

This project is a knowledge base that helps writers, communicators, strategists, and other non-technical professionals move beyond basic chat interactions toward more structured, repeatable AI workflows. It presents a progressive path:

1. **Conversational patterns** — improving results within a standard chat interface (prompt structure, role-setting, iterative refinement)
2. **Markdown as a shared language** — why markdown is the lingua franca of human-AI collaboration, how to read and write it, and how to convert between markdown and the formats readers already use (Word, Google Docs, PDF, etc.) so work flows freely in both directions
3. **File-based workflows** — working with documents as inputs and outputs rather than ephemeral chat messages
4. **Review checkpoints** — building in human review steps so the AI doesn't run away with bad assumptions
5. **Version control** — using checkpoints and rollback so you can experiment with confidence, knowing you can always return to a known-good state
6. **Closed control loops** — techniques where output is checked against criteria and revised before being accepted
7. **Tool-assisted workflows** — introducing Claude Code as a VS Code extension for readers who want to go further (this is the one place we ask readers to step outside their comfort zone, and the guide should be honest about that while showing why it's worth it — but VS Code provides a familiar, visual environment that's far less intimidating than a bare terminal)

Not every reader needs every level. Conversational patterns and file-based workflows may be all you need — and that's a perfectly good place to stop. The guide should help readers judge which level matches their actual work, not push everyone toward the most advanced techniques.

## Audience

Non-engineers. People who write, edit, plan, and communicate for a living. They are comfortable with text and documents but not with terminals, code, or developer tooling. Every recommendation must optimize for **least friction** — if a technique requires setup, the guide walks through it step by step with no assumed technical knowledge. The guide covers two tools only: **Claude** (web, desktop, and mobile apps) for conversational and file-based workflows, and **Claude Code as a VS Code extension** for tool-assisted workflows. The terminal/CLI version of Claude Code is out of scope.

## Writing principles

- **Plain language.** No jargon without immediate explanation. Prefer concrete examples over abstract descriptions.
- **Show, don't just tell.** Every technique should include a before/after example or a walkthrough the reader can follow.
- **Progressive disclosure.** Start simple. Introduce complexity only when the reader has context for why it helps.
- **Honest about tradeoffs.** More structured workflows take more setup. Say so, and help the reader judge when the payoff is worth it.
- **Focused tool set.** All demonstrations use Claude — either the chat interface (web, desktop, or mobile) or Claude Code as a VS Code extension. This keeps the learning path narrow and concrete. Concepts may generalize to other AI tools, but examples should stick to these two.
- **Know when to put the AI down.** Some tasks are too high-stakes, too ambiguous, or simply faster to do by hand. The guide should help readers recognise when AI isn't the right tool, not just how to use it better.
- **Friendly, learning-oriented tone.** Write like a knowledgeable colleague sharing what they've figured out — not like a textbook or a marketing page. Emphasise partnership: the reader and the AI are collaborating, and the reader is always in charge. Encourage curiosity and experimentation over perfection.

## Content structure

Content is organized as a learning path. Each section builds on the previous one and can stand alone as a reference.

The project `README.md` should provide a structured overview of all available content with links, serving as the main entry point and navigation aid for readers.

Formats may include:
- Guides (step-by-step walkthroughs)
- Patterns (reusable templates for common tasks)
- Examples (real before/after demonstrations)
- Reference material (quick-lookup cheat sheets)

## When contributing to this project

- Write for the reader, not for other AI practitioners.
- Test every technique you document — if it doesn't reliably work, don't include it.
- When introducing Claude Code, show the VS Code extension setup path starting from zero. Do not teach the CLI — the VS Code extension is the only supported entry point for this audience.
- Avoid assuming the reader knows what a terminal, CLI, API, or prompt engineering means without explaining it first.
- Keep files focused. One concept or technique per document. Prefer many short files over few long ones.
- Use markdown. It's the shared format between humans and AI, and teaching readers to be comfortable with it is a core goal of this guide — not a side note. When discussing file formats, always address the round-trip: how to get existing work *into* markdown and how to get finished markdown *out* to formats colleagues expect (Word, PDF, Google Docs, etc.).
- **Date version-sensitive content.** AI tools change fast. When documenting specific tool steps, UI details, or feature availability, note the date or version. This helps readers (and future contributors) spot instructions that may need updating.
