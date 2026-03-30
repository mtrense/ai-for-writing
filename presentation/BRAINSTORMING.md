# Presentation brainstorming: AI for the Rest of Us

**Format:** 2-hour session with Q&A
**Audience:** Writers, communicators, strategists, and other non-technical professionals
**Goal:** Move attendees from "AI is a chat toy" to "I have a repeatable workflow I can use on Monday"

## Core tension to resolve

The guide covers seven chapters across a progressive learning path. Two hours isn't enough to teach all of it at depth. The presentation needs to:

1. Cover enough ground that attendees leave with usable skills, not just awareness
2. Go deep enough on a few techniques that people actually *feel* the difference, not just hear about it
3. Leave room for questions — this audience will have a lot of them, and the questions are where real learning happens

## What to cut vs. keep

**Must include (the stuff people can use immediately):**
- Conversational patterns — this is where 80% of the value lives for most people
- Markdown basics — just enough that they stop being confused by AI output
- File-based workflows — the first big "level up" moment
- Review checkpoints — the single most important habit change

**Include lightly (show the idea, don't teach the mechanics):**
- Closed control loops — show one example, explain the principle, point to the guide
- Version control — mention the concept, show why it matters, don't teach naming conventions

**Skip or mention in passing:**
- Tool-assisted workflows (VS Code / Claude Code) — too much setup for a live session; mention it exists as a next step for people who want to go further. Could be a follow-up workshop.

## Proposed structure

### Opening — What this session is (and isn't) [10 min]

- **Hook:** Show a bad AI interaction (vague prompt, disappointing result) next to a good one (same task, structured approach). Let the audience see the gap before explaining it.
- **Frame the session:** "You're going to leave with three or four techniques you can try this week. Not a theory lecture."
- **Set expectations:** We're using Claude for examples, but the ideas work broadly. This isn't a product demo — it's a skill-building session.
- **Quick poll / show of hands:** How many people use AI at work? Daily? Are mostly satisfied with results? This calibrates the room and gets people participating early.

### Block 1 — Getting better results right now [30 min]

*Maps to: Chapters 1 and 2 (conversational patterns + markdown)*

**Core idea:** The gap between "meh" and "useful" is almost always in how you ask, not which tool you use.

Key points to demonstrate live:
- **Specificity wins.** Show the same task asked vaguely vs. with context, audience, and format specified. Do this live in Claude so people see the difference in real time.
- **Give it a role.** Quick demo: same editing request with and without a role. Show how the output changes.
- **Structure your request.** Introduce the context / task / format pattern. This is the one framework people should memorize.
- **Iterate, don't restart.** Show a two-turn refinement — first draft, specific feedback, better second draft. Contrast with the instinct to start over.

Markdown interlude (5 min within this block):
- "You've probably noticed AI responses have these marks in them — # and ** and - and so on. Here's what they mean."
- Cover headings, bold, lists — just enough to read AI output and use structure in requests.
- Frame as: "This is the language AI thinks in. A little of it makes your instructions much clearer."

**Activity option:** Have attendees try one technique on their phones/laptops. Give them a specific task: "Ask Claude to summarise [topic relevant to the audience] — first as a bare request, then using the context/task/format structure. Compare the results."

**Q&A break [5 min]** — catch questions while Block 1 is fresh.

### Block 2 — Working with real documents [25 min]

*Maps to: Chapter 3 (file-based workflows)*

**Core idea:** Chat is ephemeral. Files are where your real work lives. The moment you start giving AI your actual documents, everything changes.

Key points:
- **The shift:** Instead of describing what you want in words, hand it the actual document. Show the difference.
- **What Claude sees:** Quick clarification — it reads the text, not the formatting. Set expectations so people aren't surprised.
- **Live demo: revise against a brief.** Take a real-ish document (a draft memo, blog post, or comms piece), attach it along with a style guide or brief, and ask for targeted revision. Walk through the output.
- **Live demo: compare two versions.** Attach two drafts, ask Claude to identify what changed and assess whether changes improved clarity. This is a "wow" moment for editors.
- **Projects for persistent context.** Quick mention — if you use the same background docs repeatedly, Projects saves you from re-attaching every time.

**Transition:** "So now you're getting better results, and you're working with real documents. But here's the risk: the AI is *very willing* to do a lot of work very fast. And if it heads in the wrong direction, you've got a lot of output to untangle."

### Block 3 — Staying in control [25 min]

*Maps to: Chapters 4 and 6 (review checkpoints + closed control loops)*

**Core idea:** The most important skill isn't getting AI to produce more — it's building in the habit of checking before it goes too far.

Review checkpoints (15 min):
- **"Tell me your plan first."** The single most valuable sentence in AI work. Demo it live: give Claude a complex task, but ask for the plan before execution. Show how you can redirect before any work is wasted.
- **Staging big tasks.** Break a document rewrite into outline > section-by-section > full draft. Show how this prevents the "I asked for a small edit and got a complete rewrite" problem.
- **What to check at each stage.** Quick checklist: Did it understand the goal? Did it keep what should be kept? Did it make assumptions it shouldn't have?
- **Redirecting without starting over.** Show the technique: name what's working, be specific about what's not, use exception language ("keep everything except...").

Closed control loops (10 min):
- **The idea in one sentence:** "After you write it, review it against these criteria and fix anything that fails."
- **Live demo:** Give Claude a writing task with a self-review instruction baked in. Show how the output comes back already checked against specific criteria.
- **Reusable checklists.** Show a pre-built checklist for a common document type (email, brief, report). Explain that once you have one that works, you can reuse it every time.
- **What AI can vs. can't check.** Quick distinction: word count, jargon, format compliance = automate. Political sensitivity, strategic framing, whether it sounds like you = always human.

**Q&A break [5 min]**

### Block 4 — Putting it together + what's next [10 min]

- **Recap the workflow progression:**
  1. Ask clearly (conversational patterns)
  2. Work with real documents (file-based workflows)
  3. Check before accepting (review checkpoints + control loops)
- **The versioning idea (light touch):** "When you start doing more with AI, you'll want a way to get back to the version that worked. For now: save known-good copies before asking for big revisions. The guide covers this in depth."
- **Mention the next level:** "For people who work with lots of documents or want real version control, there's a tool-based workflow using VS Code and Claude Code. The guide has a full walkthrough. It's a bigger investment — maybe a future workshop."
- **The most important takeaway:** "The best workflow is the simplest one that actually solves your problem. If better prompting is enough, stop there. Let your own friction tell you when to learn the next thing."

### Open Q&A + discussion [10 min]

- Structured prompt: "What's one task in your actual work where you think these techniques might help — or where you're not sure they would?"
- This grounds the Q&A in real use cases rather than hypotheticals.

## Timing summary

| Block | Duration | Cumulative |
|-------|----------|------------|
| Opening | 10 min | 10 min |
| Block 1: Better results right now | 30 min | 40 min |
| Q&A break | 5 min | 45 min |
| Block 2: Working with real documents | 25 min | 70 min |
| Block 3: Staying in control | 25 min | 95 min |
| Q&A break | 5 min | 100 min |
| Block 4: Putting it together | 10 min | 110 min |
| Open Q&A + discussion | 10 min | 120 min |

**Buffer:** 10 minutes of slack is distributed across blocks. If a live demo sparks good questions, let it run; trim the next transition. If the room is quiet, use the time for a second activity.

## Live demo considerations

- **Have a backup.** Live demos with AI can go sideways. Pre-record a screencast of each demo as a fallback. If the live version works, great — it's more engaging. If it doesn't, you still have the point to make, and the failure itself is a teaching moment ("this is why we build in review checkpoints").
- **Use realistic content.** Don't demo with "write me a poem about dogs." Use the kind of documents the audience actually works with — memos, briefs, reports, comms plans, emails. Ideally, tailor examples to the specific audience if you know who's attending.
- **Keep the Claude window visible.** The audience should see exactly what you type and what comes back. No magic behind the curtain.

## Materials to provide

- **The guide itself.** Share a link or PDF of the full guide as a takeaway. The presentation is the "try it live" experience; the guide is the reference they come back to.
- **A one-page cheat sheet:** The context/task/format structure, the "tell me your plan first" checkpoint, one reusable checklist template. Something people can pin up or keep on their desk.
- **Example prompts from the session.** Share the actual prompts used in live demos so people can try them on their own.

## Open questions

- **How interactive should it be?** One hands-on activity is planned (Block 1). Could add another in Block 2 or 3, but that eats into content time. Depends on room setup — do attendees have laptops? Reliable wifi?
- **Should there be a follow-up session?** A second workshop focused on tool-assisted workflows (VS Code + Claude Code) would let us go deeper on version control and multi-file projects without rushing the fundamentals in this session.
- **Audience-specific examples?** If we know who's attending (e.g., a comms team, a policy shop, a marketing department), tailoring the demo content to their actual document types would significantly increase impact. Worth asking the organiser.
- **Pair or solo activities?** For the hands-on portions, pairing people up can reduce the intimidation factor and spark conversation. Solo is faster. Room dynamics matter.

## Themes to thread throughout

- **You're in charge.** The AI is a tool, not a colleague. You set the direction, you check the work, you decide what ships.
- **Friction is your signal.** If something feels harder than it should, that's when to learn the next technique — not before.
- **Small changes, big differences.** The gap between a vague prompt and a structured one is five seconds of thought. The gap in output quality is enormous.
- **It's okay to stop.** Not every technique is for everyone. The best workflow is the simplest one that works for your actual job.
