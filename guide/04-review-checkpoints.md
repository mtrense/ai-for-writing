# Review checkpoints

Building in human review steps so the AI doesn't run away with bad assumptions.

Everything in this chapter works in Claude's web and desktop apps, using the conversational and file-based techniques from the previous chapters. No new tools required — just a change in how you structure your requests.

---

## Why review checkpoints matter

Here's a scenario that will feel familiar if you've been working with AI for a while.

You attach a ten-page report and ask Claude to "revise this for a general audience." A minute later, you get the result back. The tone is different — good. But the AI also reorganised your sections, cut two paragraphs you needed, added a summary you didn't ask for, and softened your conclusions to the point where they don't say anything.

None of these changes are *wrong*, exactly. They're reasonable interpretations of "revise for a general audience." But they're not what you wanted, and now you've got a ten-page document full of changes you need to unpick, comparing it against your original to figure out what was kept, what was changed, and what was lost.

This is the core problem review checkpoints solve: **the AI is willing to do a lot of work in one go, and when it goes in the wrong direction, undoing that work takes longer than doing it right would have.**

The fix is simple in principle. Instead of handing the AI a big job and hoping for the best, you break the work into stages and check in at each one. You trade a small amount of extra back-and-forth for a large reduction in wasted effort.

If you've been iterating on responses using the techniques from Chapter 1, you're already doing something like this. Review checkpoints just make it deliberate — you decide in advance where to pause and what to check, rather than reacting after the damage is done.

---

## The simplest checkpoint: "Tell me your plan first"

The single most effective checkpoint is asking the AI to describe what it's going to do before it does it. One sentence in your request can prevent most wasted effort.

### Without a planning checkpoint

> I've attached our annual report draft. Rewrite it for a non-technical audience.

Claude rewrites the entire document. You read it and discover it changed the structure, dropped your data tables, and converted your precise findings into vague generalisations. You now have to compare both versions side by side and figure out what to keep from each.

### With a planning checkpoint

> I've attached our annual report draft. I'd like to rewrite it for a non-technical audience.
>
> Before you make any changes, read the document and tell me:
> - What sections do you see, and what's the current structure?
> - What specific changes would you make for a non-technical audience?
> - Is there anything you'd recommend cutting or reorganising, and why?
>
> Don't write the revision yet — just the plan.

Claude comes back with a list: "I'd simplify the terminology in sections 2 and 4, replace the data tables with narrative summaries, keep the executive summary as-is since it's already accessible, and I'd suggest moving the methodology to an appendix."

Now you can say: "Good, but keep the data tables — just add plain-English explanations above each one. And don't touch the methodology section; leave it where it is." *Then* you let it write.

The revision takes the same amount of time. But because you spent thirty seconds reviewing a plan, the output is dramatically closer to what you need.

### When to use this

Use a planning checkpoint whenever the task involves:

- Rewriting or substantially editing a document
- Producing something longer than a page
- Working with material where some parts should change and others shouldn't
- Any task where you've been surprised by the result before

For short tasks — "fix the grammar in this paragraph," "suggest a subject line for this email" — a planning step adds friction without much benefit. Trust your judgement on where the line is.

### Try this now

Take a task you'd normally give the AI in one shot. Add "Before you start, tell me your plan — don't make any changes yet" to the end of your request. Compare the plan to what you would have expected. If there's a gap, that's exactly the kind of drift that would have shown up in the final output.

---

## Staging: breaking big tasks into reviewable steps

A planning checkpoint catches drift before work begins. Staging catches it *during* the work, by splitting a large task into phases with a review point between each one.

### The idea

Instead of:

> Write a communications plan based on this brief.

You go step by step:

> **Step 1:** Read the brief I've attached and give me a bullet-point outline for the comms plan. Include the sections you'd cover and a one-sentence summary of each. Don't write the full plan yet.

You review the outline. Looks good, except you want to add a section on internal communications that wasn't in the brief.

> **Step 2:** Good outline. Add a section on internal comms after the stakeholder analysis — we need to cover how we'll brief our own teams before the public announcement. Now write the first two sections in full.

You review those sections. The tone is right but the stakeholder list is missing a key group.

> **Step 3:** Add the regulatory affairs team to the stakeholder list — they need to review messaging before anything goes external. Now write the remaining sections.

Each step produces a manageable amount of output. You catch issues early — before they ripple through the whole document.

### How to decide where to stage

Think about the points in the task where a wrong assumption would cause the most rework:

- **Outline before draft.** If the structure is wrong, every section built on it will be wrong too. Always review structure first.
- **First section before the rest.** The first section sets the tone, level of detail, and style. If those are off, you want to know before the AI writes nine more sections the same way.
- **Facts before narrative.** If the task involves research or data, have the AI show you what facts it's working from before it builds an argument on top of them. This is especially important because AI tools can present incorrect information confidently.

### A staged walkthrough: revising a long report

Here's how staging works in practice for a task many readers face — revising a long document.

**Message 1:**

> I've attached a 15-page quarterly report. I need to revise it for our board audience — they want high-level insights, not operational detail.
>
> First, read the document and give me:
> - A list of the current sections
> - Which sections are already at the right level for a board audience
> - Which sections need the most work, and what kind of changes you'd make
>
> Don't revise anything yet.

**Review:** Claude identifies that sections 1, 2, and 5 are fine, section 3 is too detailed, and section 4 mixes strategic and operational content. You agree but add that section 5 actually needs a sharper opening paragraph.

**Message 2:**

> Agreed on sections 3 and 4. For section 5, the opening paragraph needs to be sharper — lead with the key number, not the context.
>
> Go ahead and revise section 3 first. Keep the key findings but cut the process detail. Aim for half the current length.

**Review:** Section 3 looks good. You approve it and move on.

**Message 3:**

> Section 3 is good. Now revise section 4 — split it into "Strategic priorities" and "Operational highlights" so the board can focus on what matters to them. Keep both parts but separate them clearly.

And so on. Each message is short. Each review is manageable. The final document comes together piece by piece, with your judgement applied at every stage.

### Try this now

Take a task that would normally be a single big request. Break it into at least three stages: plan, first piece, remaining pieces. Send each stage as a separate message and review before moving on. Notice how much more control you have over the result — and whether the extra back-and-forth is worth it for the quality you get.

---

## Checkpoints for different kinds of work

Different tasks have different failure modes, so the right checkpoint looks different depending on what you're doing. Here are patterns for the kinds of work this guide's audience does most often.

### Editing and revision

**The risk:** The AI changes things you wanted kept, or interprets "improve" more broadly than you intended.

**The checkpoint:** Ask the AI to list its proposed changes before making them.

> Read this draft and tell me what changes you'd make. Categorise them:
> - **Must fix** — errors, unclear passages, structural problems
> - **Suggested improvements** — things that could be better but aren't broken
> - **Style choices** — places where you'd change the voice or tone
>
> Don't make any changes yet. I'll tell you which categories to go ahead with.

This lets you approve "must fix" and "suggested improvements" while keeping "style choices" for your own judgement — or vice versa, depending on the task.

### Research synthesis

**The risk:** The AI presents incorrect information confidently, or draws conclusions that don't follow from the sources.

**The checkpoint:** Ask the AI to show its source summary before writing conclusions.

> I've attached five research articles. Before you write the synthesis:
> - List the key finding from each article in one sentence
> - Note where the articles agree and where they contradict each other
> - Flag anything that seems ambiguous or that you're uncertain about
>
> I'll review this before you write the full synthesis.

If the key findings don't match your reading of the articles, you've caught the problem before it gets baked into a polished summary that sounds authoritative but isn't accurate.

### Multi-section documents

**The risk:** Drift. The AI starts strong but the tone, detail level, or approach shifts as it works through later sections.

**The checkpoint:** Review section by section, not all at once.

> Write section 1 first. I'll review it before you continue to section 2.

This is simple and it works. When you approve section 1, you're also establishing the standard for the rest. You can say "match this" for subsequent sections.

### Tone and audience shifts

**The risk:** The AI's idea of "more conversational" or "more formal" doesn't match yours.

**The checkpoint:** Ask for a sample before the full rewrite.

> I need to rewrite this report for a general audience. Before you do the full document, rewrite just the first two paragraphs so I can check the tone. I'll give you feedback before you continue.

Two paragraphs are enough to calibrate. Once you've agreed on the tone, the AI can apply it consistently through the rest.

---

## What to check at each checkpoint

Knowing *when* to pause is half the skill. Knowing *what to look for* is the other half.

When the AI comes back with a plan, a draft section, or a set of proposed changes, run through these questions:

### Did it understand the goal?

Read the AI's plan or output and ask yourself: does this reflect what I actually want, or what I *literally said*? Sometimes the gap between those is where problems start. If the AI understood your words but not your intent, clarify before moving on.

### Did it keep what you wanted kept?

This is the most common checkpoint failure. You said "revise" and the AI interpreted that as permission to change everything. Check that the parts you wanted preserved — specific sections, data, conclusions, phrasing — are still intact.

### Did it make assumptions you didn't authorise?

The AI will fill gaps in your instructions with its own judgement. Sometimes that's fine. Sometimes it's not. Look for places where the AI made a choice you didn't explicitly ask for — adding a section, changing the order, interpreting ambiguous data, choosing a tone. Decide whether those choices work for you or need to be overridden.

### Is the scope right?

Did the AI do more than you asked? Less? "Revise section 3" should not produce changes in sections 2 and 4. "Write an outline" should not produce a full draft. Scope creep in AI output is common and worth watching for.

### Does the quality bar match your standards?

This is the subjective one, and it's yours to judge. Is the writing at the level you need? Is it too formal, too casual, too generic? Would you be comfortable putting your name on this? If not, identify specifically what needs to change — that's your feedback for the next message.

### A quick-reference checklist

When you're reviewing a checkpoint, scan for:

- [ ] Goal understood correctly
- [ ] Preserved content still intact
- [ ] No unauthorised assumptions
- [ ] Scope matches what was requested
- [ ] Quality meets your standards

You don't need to run through this formally every time. But for important work, it takes thirty seconds and catches the problems that cost thirty minutes to fix later.

---

## Redirecting without starting over

The checkpoint revealed a problem. Now what?

The temptation is to scrap everything and rephrase your original request. Sometimes that's the right call — but usually, you can redirect from where you are. This is faster, and it preserves the parts of the AI's work that were good.

### Be specific about what's wrong

The AI can't fix a problem it doesn't understand. Vague corrections lead to vague changes.

**Too vague:**

> That's not quite right. Can you try again?

The AI doesn't know what "not quite right" means. It'll make changes, but they might not be the ones you need.

**Specific and actionable:**

> The structure is good, but two things need to change:
> 1. Section 2 is too detailed for this audience — cut the methodology paragraph and keep just the findings.
> 2. The tone in section 4 shifted to something more academic than the rest. Match the conversational tone from sections 1-3.
>
> Keep everything else as-is.

The AI now knows exactly what to change and what to leave alone.

### Name what's working

When you tell the AI what's good, it knows what to protect. "The tone in sections 1-3 is exactly right" is just as useful as "the tone in section 4 is wrong." It reduces the chance that fixing one problem introduces another.

### Use the language of exceptions, not rewrites

Instead of:

> Rewrite this section.

Try:

> This section is mostly right. Change the opening sentence to lead with the conclusion, and cut the last paragraph — it repeats what's already in section 2. Keep everything else.

The more precisely you describe the edit, the less the AI changes — and the less you need to re-review.

### Redirect, don't restart

Here's the key insight: **every checkpoint that catches a problem is a checkpoint that saved you from reading a finished document full of that problem.** The correction takes one message. The alternative — letting the AI finish and then manually fixing the output — takes much longer.

This connects back to the iterative approach from Chapter 1. The difference is that with checkpoints, you're iterating *before* the AI has done the full work, not after. You're steering as it goes, not course-correcting at the end.

---

## When checkpoints aren't worth it

Not everything needs a process. Checkpoints add a small amount of friction — an extra message or two, a few minutes of review — and that friction should earn its keep.

### Skip checkpoints when:

- **The task is short.** "Suggest a subject line for this email" doesn't need a planning phase.
- **The stakes are low.** If you're brainstorming and nothing is going into a final document, let the AI run freely. You can sift through the output yourself.
- **You're exploring, not producing.** "What are some angles I could take on this topic?" is a creative prompt. Adding checkpoints to brainstorming can kill the energy.
- **You've done this exact task before and it works.** If you have a request that reliably produces good results, don't add checkpoints for the sake of process.

### Use checkpoints when:

- **The output goes to other people.** Anything that leaves your desk deserves a review step.
- **The document is long or complex.** More content means more places for drift.
- **The task involves facts or data.** AI tools can state incorrect information with confidence. Fact-heavy work needs verification checkpoints.
- **You've been burned before.** If a particular kind of task keeps producing output that needs heavy revision, that's your signal to add a checkpoint.

### The goal is calibration, not rigidity

Over time, you'll develop a sense for which tasks need checkpoints and which don't. That sense comes from experience — from noticing when the AI drifts and when it nails the task. The point isn't to apply a formal process to everything. It's to know, for your specific work, where the failure modes are and where a thirty-second pause saves real time.

---

## The bridge to what's next

Review checkpoints keep you in control of each task. But they work at the level of a single conversation — you're steering one piece of work from start to finish.

What happens between conversations? If you revise a document today and want to continue tomorrow, how do you pick up where you left off? If you try something that doesn't work and want to go back to the version before, how do you do that?

These are questions about *version control* — keeping track of where your work has been so you can move forward with confidence. That's the next chapter: [Version control for non-engineers](05-version-control.md).
