theme: Libre, 5
autoscale: true
build-lists: true
slidenumbers: true
footer: AI for the Rest of Us — Session 1

### AI for the Rest of Us
# A practical workshop for writers, communicators, and strategists

^
Welcome everyone. This session is about getting better, more reliable results from AI tools — without learning to code, without becoming a prompt engineer, and without changing the tools you already use for your actual work.

---

## Two conversations about the same task

^
Let me show you two ways of asking the AI the exact same thing. Watch what happens.

---

[.column]

### The vague version

> Write me an email about the project delay.

*Generic. Apologetic tone you didn't want. Missing key details. You'll rewrite most of it.*

[.column]

### The clear version

> Write a short email to a long-standing client letting them know their website redesign will be delivered two weeks late. The delay is because their team took three weeks to send us the brand assets we needed. Tone: professional but not apologetic — this wasn't our fault, but don't be confrontational. Under 150 words.

*Specific. Right tone. Usable on first draft.*

^
Same task. Same AI. The only difference is how you asked. That gap — between vague and specific — is what this session is about. And it takes about thirty seconds of thought to close.

---

# What this session is
# (and isn't)

^
Let's set expectations.

---

## This is a skill-building session

- You'll leave with **three or four techniques** you can try this week
- We're using Claude for examples, but the ideas work broadly
- This is not a product demo
- Not a theory lecture
- Not about replacing your judgement — it's about saving your time on the mechanical parts

^
I want to be clear: this is practical. If you don't leave with something you can use on Tuesday, I haven't done my job.

---

## Quick calibration

- How many of you use AI at work?
- Daily?
- Are you mostly satisfied with the results?

^
Show of hands. This helps me calibrate how much to explain vs. how much to demonstrate. No wrong answers — most people fall somewhere between "I've tried it a few times" and "I use it every day but it's hit or miss."

---

## Three things you'll take away

1. How to ask clearly (and why it matters more than which tool you use)
2. How to work with real documents, not just chat
3. How to stay in control when the AI wants to do too much

---

# Block 1
# Getting Better Results
# Right Now

^
This is where 80% of the value lives for most people. If you only remember one part of this session, make it this one.

---

## Before you type anything: Spend thirty seconds on three questions

1. **What do you want?** Not "help with an email" — a draft reply to a client who's unhappy about a delayed project
2. **Who is it for?** The tone and detail level change depending on the audience
3. **What does "good enough" look like?** A rough starting point? A near-final draft? Bullet points?

^
You don't need to write all of this out formally. Just having it in your head changes what you type. That's the key insight — clarity of thought before clarity of prompt.

---

## Not all context helps equally

- **Relevant context** answers questions the AI would need to ask — audience, goal, constraints
- **Irrelevant context** is background that doesn't change what the AI should produce
- Quick test: *"Would the output change if the AI didn't know this?"*

^
When in doubt, include it — a little extra context is better than a critical gap. But don't bury the details that matter under details that don't.

---

## Give the AI a role

> You're a communications advisor who specialises in internal change communications. I need help drafting a message to staff about our office relocation.

vs.

> Help me write something about our office move.

^
The role doesn't have to be elaborate. "You're a senior editor" or "You're a policy analyst" is enough. It sets the frame for the kind of thinking you want back — the vocabulary, the level of detail, the assumptions about what matters.

---

## The one framework worth memorising

# Context / Task / Format

^
If there's one structural pattern to remember from this session, this is it. Three sections, clearly separated.

---

[.column]

### Without structure

> I need you to take these meeting notes and turn them into an email summary for people who weren't at the meeting. It should be concise, focus on decisions and action items, the tone should be neutral and professional, and please include who's responsible for each action item and the deadline.

[.column]

### With structure

**Task:** Turn the meeting notes below into an email summary for people who weren't at the meeting.

**Requirements:**
- Focus on decisions and action items
- Include who's responsible and the deadline
- Aim for half the length of the original

**Tone:** Neutral and professional. Internal record, not a persuasive piece.

^
Same information. But now each instruction has a clear label, and the requirements are a scannable list. The AI is less likely to miss a requirement, and you can more easily check the output against your list.

---

## Iterate — but don't just try again

The first response is rarely the final one — that's normal, not a failure.

The real skill isn't writing the perfect first request.
It's knowing how to steer from "close" to "right."

- **"Try again"** without saying what to change → same thing, slightly different words
- **"Make it better"** → better *how*? The AI will guess, and probably guess wrong
- **Name what's working, then say what isn't** → the AI keeps the good parts and fixes the rest

^
Here's the counterintuitive thing: conversations with an AI get *worse* with more turns, not better. Every message adds context — including your confused directions, vague requests, and the AI's wrong guesses. More turns can mean more drift. So when something's off, don't just say "try again." Figure out *where it went wrong* and fix that.

---

## Diagnose before you respond or iterate

When the output misses the mark, the problem is usually in one of three places:

1. **It misunderstood your intent** — "I said 'summary' but I meant talking points, not a written paragraph"
2. **Direction right, execution off** — "The content is right but the tone is too formal"
3. **Your request was missing something** — "I forgot to mention the audience has no technical background"

^
The key insight: don't just tell the AI what you don't like. Figure out *why* it went wrong and fix the root cause. If you asked for "a summary" and got the wrong format, saying "try again" won't help — you need to say "I need bullet points I can speak to, not a written paragraph."

---

## Good follow-ups vs. bad ones

| Instead of this | Try this |
|---|---|
| "Make it better" | "The structure is good but the tone is too formal. Rewrite it like you're explaining to a colleague." |
| "Try again" | "The second and third paragraphs are exactly right. Rewrite the opening to match their tone." |
| "That's not what I wanted" | "This is good, but I forgot to mention: the audience has no technical background." |
| Same prompt, louder | Different words, with a concrete example of what you're looking for |

^
Name what's working so the AI keeps it. Explain *why* something isn't working so it can fix the root cause. If you're past five rounds and still not happy, stop — either your brief is unclear or the conversation has accumulated too much confusion. Start fresh with a cleaner request.

---

## Quick markdown interlude

You've probably noticed AI responses have these characters in them:

| What you see | What it means |
|---|---|
| `# Heading` | A heading (bigger = fewer `#`) |
| `**bold**` | Bold text |
| `*italic*` | Italic text |
| `- item` | A bullet point |
| `> text` | A quote or callout |

^
That's it. That's the five things you need to recognise. Markdown isn't a programming language — it's just a way of adding structure to plain text using characters you already have on your keyboard.

---

## Why this matters for your requests

When you add headings and lists to your instructions, two things happen:

1. **You** think more clearly — the structure forces you to organise your thoughts
2. **The AI** parses your request more accurately — it's less likely to miss a requirement buried in a paragraph

> Think of it like a wireframe for a website.
> Nobody ships the wireframe. But it's a fast, clear way to work out what goes where.

^
You don't need to become a markdown expert. Just use headings and bullet points in your requests. That alone puts you ahead of most people.

---

## Try it yourself

**The task:** Ask Claude to summarise a topic you know well.

1. First: ask as a bare, one-line request
2. Then: ask again using Context / Task / Format

Compare the two results. What changed?

^
Give people 5-7 minutes. If they're on phones, that's fine — Claude's mobile app works for this. Walk the room. The comparison is the learning moment — they'll feel the difference, not just hear about it.

---

# Questions so far?

^
Take 5 minutes here. Catch questions while Block 1 is fresh. Common questions: "Does the AI remember my preferences?" "How long can a conversation be?" "Does this work with [other AI tool]?"

---

# Block 2
# Working with
# Real Documents

^
This is the first big level-up moment. Everything so far has been about typing in a chat window. Now we're going to work with actual files.

---

## The shift

Chat is ephemeral. Your real work lives in files.

The moment you start giving AI your **actual documents** — not descriptions of them, not pasted excerpts, but the real thing — everything changes.

^
Three things change: you start with real material instead of summarising it, the results are more usable because the AI has full context, and your work persists — you can save it, share it, revise it.

---

## What Claude actually sees

When you attach a Word doc, PDF, or text file:

- It reads the **text content**, not the formatting
- Headers, bold, and lists come through — colours, fonts, and layout don't
- This is fine for most tasks — you're asking it to work with your *ideas*, not your *design*

^
Set expectations here so people aren't surprised when the formatting doesn't carry over. The text is what matters for revision, summarisation, and analysis tasks.

---

## Don't just say "make it better"

[.column]

### Too vague

> Here's my blog post. Can you make it better?

*What does "better" mean? Shorter? Funnier? More authoritative? The AI will guess — and guess wrong.*

[.column]

### Clear and actionable

> **What this is:** A draft blog post about our new flexible working policy. For the intranet — readers are employees across all departments.
>
> **What I need:**
> - Cut the length by a third
> - Make the opening more conversational
> - Keep all policy details in the "What's changing" section
>
> **Constraints:**
> - Don't change the section headings — those are approved
> - Tone: professional but warm. Not jokey.

^
Same pattern as before — context, task, constraints. But now you're handing it a real document alongside the instructions. The specificity of your request is what determines the quality of the output.

---

## Live demo: revise against a brief

*Attaching a draft memo and a style guide, then asking for targeted revision.*

^
Walk through this live. Attach two files — a draft document and a brief or style guide. Ask Claude to revise the draft to match the brief. Show the audience exactly what you type and what comes back. Key point: the AI can hold both documents in mind simultaneously.

---

## Live demo: compare two versions

*Attaching two drafts of the same document. Asking Claude to identify what changed and whether the changes improved clarity.*

^
This is a "wow" moment for editors. Attach version 1 and version 2 of a document. Ask: "What changed between these two versions? For each change, assess whether it improved clarity, and flag any changes that may have introduced problems." Walk through the output.

---

## Projects: persistent context

If you use the same background docs repeatedly — style guides, brand guidelines, project briefs — **Projects** save you from re-attaching every time.

| Use case | Best approach |
|---|---|
| One-off task with a document | Attach the file to a conversation |
| Recurring work with the same references | Create a Project |
| Ongoing editing over several sessions | Create a Project |
| Quick question about a file | Attach to a conversation |

^
Quick mention — don't go deep on Projects setup here. Just plant the idea that this exists so they know to look for it. The guide covers it in detail.

---

> The moment you start working with real documents, you stop describing your work to the AI and start collaborating on it.

^
Transition moment. Pause here. "So now you're getting better results, and you're working with real documents. But here's the risk: the AI is very willing to do a lot of work very fast. And if it heads in the wrong direction, you've got a lot of output to untangle."

---

# Block 3
# Staying in Control

^
This is the most important mindset shift. The biggest risk isn't bad output — it's too much output in the wrong direction.

---

# [fit] "Tell me your plan first."

The single most valuable sentence in AI work.

^
If people remember one thing from this block, it should be this sentence. It works for any task longer than a paragraph.

---

## Without a checkpoint

> I've attached our annual report draft. Rewrite it for a non-technical audience.

**What happens:** The AI rewrites the entire document. Changes the structure. Drops tables. Makes vague generalisations. Now you have to compare both versions line by line.

^
This is the scenario most people have experienced — you ask for something, get back a wall of text, and spend more time evaluating the output than it would have taken to do the work yourself.

---

## With a checkpoint

> I've attached our annual report draft. I'd like to rewrite it for a non-technical audience.
>
> Before you make any changes, read the document and tell me:
> - What sections do you see, and what's the current structure?
> - What specific changes would you make for a non-technical audience?
> - Is there anything you'd recommend cutting or reorganising, and why?
>
> **Don't write the revision yet — just the plan.**

**What happens:** You get a plan you can redirect in two minutes instead of a draft you have to untangle for twenty.

^
The revision takes the same amount of time either way. But because you spent thirty seconds reviewing a plan, the output is dramatically closer to what you need. Live demo this if possible — the audience should see the plan come back and feel how much easier it is to redirect at this stage.

---

## Staging big tasks

Break the work into steps you can review:

1. **Outline first** — wrong structure breaks everything after it
2. **First section before the rest** — sets tone, style, detail level
3. **Facts before narrative** — verify claims before building arguments on them

^
Real example: "Give me a bullet-point outline for the comms plan. Don't write the full plan yet." Review. "Add internal comms after stakeholder analysis. Now write the first two sections." Review. "Add the regulatory team to stakeholders. Now write the rest." Each checkpoint costs thirty seconds. Each one that catches a problem saves you from reading a finished document full of that problem.

---

## Redirecting without starting over

When the AI gets it partially right:

1. **Name what's working** — "The structure and examples are good"
2. **Be specific about what's not** — "The tone is too academic for this audience"
3. **Use exception language** — "Keep everything except the introduction"

> The AI remembers the conversation.
> You don't have to re-explain from scratch.

^
This connects back to the iteration technique from Block 1, but now you're applying it to larger documents. The key insight: you're steering, not starting over.

---

## Have the AI check its own work

> Write a summary of this report for our newsletter. Under 200 words, engaging for a general audience.
>
> After you write it, review against these criteria:
> - Is it under 200 words?
> - No jargon or unexplained acronyms?
> - Does the opening give the reader a reason to keep reading?
> - Could someone who hasn't read the report understand this?
>
> **If anything fails, fix it before showing me.**

^
This is what we call a "closed control loop." Instead of you catching every mechanical problem, the AI catches them first. Your review can then focus on the things that actually require your judgement — emphasis, framing, political sensitivity.

---

## What the AI can check vs. what you should

[.column]

### Let the AI check

- Word count and format
- Jargon and unexplained acronyms
- Completeness against your brief
- Internal consistency
- Spelling and grammar

[.column]

### Check it yourself

- Whether the argument is convincing
- Whether the emphasis is right
- Political and organisational sensitivity
- Factual claims about your business
- Whether it sounds like you

^
Rule of thumb: if you could explain to a new colleague how to check for something — "count the words," "look for acronyms" — the AI can probably check for it too. If you'd have to say "use your judgement" or "you'll know it when you see it," keep that check for yourself.

---

## The practical split

> Let the AI catch the things you'd be embarrassed to miss.
> Save your attention for the things that require your judgement.

^
This is the core principle. You're not automating quality — you're automating the mechanical parts of quality so you can focus on the parts that actually need a human.

---

# [fit] Questions?

^
Take 5 minutes. Common questions here: "Can I save these checklists?" (Yes — in a Project or just a text file you paste in.) "What if the AI says it passed but it didn't?" (It happens. Spot-check. But it catches most mechanical issues reliably.)

---

# Block 4
# Putting It Together

---

## The workflow progression

1. **Ask clearly** — Context / Task / Format
2. **Work with real documents** — attach, don't describe
3. **Check before accepting** — plan first, then stage, then self-review

^
These three habits stack. Each one builds on the previous one. You don't need all three for every task — a quick question doesn't need a checkpoint. But for anything that matters, this progression gives you dramatically better results with less wasted effort.

---

## One more idea: save what works

Before asking for a big revision, **save a copy of the version that works.**

- In Claude: copy the good version into your own document before asking for changes
- In your files: "Save As" with a clear name before the next round of edits
- The guide covers this in depth — for now, just build the habit

^
This is the version control concept, kept light. The key message: AI makes it easy to experiment, but experiments can overwrite good work. A simple habit — save before you revise — gives you a safety net.

---

## What's next (if you want it)

For people who work with **lots of documents** or want **real version control**, there's a tool-based workflow:

- **VS Code** — a free text editor with a visual interface
- **Claude Code** — an extension that brings AI into the editor
- The guide has a full walkthrough, starting from zero

That's a bigger investment — maybe a future workshop.

^
Don't oversell this. The point is: it exists, the guide covers it, and it's there when the simpler workflow isn't enough anymore. Most people in the room won't need it. The ones who do will know, because they'll hit friction that today's techniques can't solve.

---

# [fit] The most important takeaway

---

> The best workflow is the simplest one that actually solves your problem.
> If better prompting is enough, stop there.
> Let your own friction tell you when to learn the next thing.

^
This is the message I want people to leave with. Not "you should do all of this" but "try the simplest thing, and only add complexity when your actual work tells you it's needed."

---

## Your cheat sheet

| Technique | When to use it |
|---|---|
| Context / Task / Format | Every request longer than one sentence |
| Give it a role | When you need a specific perspective or expertise |
| "Tell me your plan first" | Any task longer than a paragraph |
| Stage the work | Documents, reports, anything multi-section |
| Self-review criteria | When the output goes to other people |
| Save before revising | Before any big AI-driven revision |

^
This maps to the one-page handout. These six techniques cover the vast majority of what non-technical professionals need. Everything else is refinement.

---

# [fit] Open Q&A

## What's one task in your actual work where you think these techniques might help — or where you're not sure they would?

^
Ground the Q&A in real use cases. "What's one task in your actual work..." gets much better questions than "any questions?" If the room is quiet, have a few prepared examples: "Anyone here write reports? Board papers? Client emails? Internal comms? Let's talk about how this applies."

---

# [fit] Thank you

The full guide: **AI for the Rest of Us**

*All the techniques from today, plus version control, closed control loops in depth, and tool-assisted workflows — at your own pace.*

^
Share the link or handout here. Remind people: the guide is the reference they come back to. The session was the "try it live" experience.
