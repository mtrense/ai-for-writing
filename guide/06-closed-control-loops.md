# Closed control loops

Techniques where AI output is checked against criteria and revised before you accept it.

Everything in this chapter works in Claude's web and desktop apps, using the conversational and file-based techniques from the previous chapters. No new tools required — just a change in how you structure your requests so the AI does more of the quality-checking work before the result reaches you.

---

## The idea: have the AI check its own work

In the previous chapter on review checkpoints, you learned to pause at key moments and check the AI's work yourself. That keeps you in control — but it also means every quality check depends on you spotting the problem.

What if you could build the check *into the process itself*? Instead of you reviewing every draft for issues, you tell the AI what "good" looks like and ask it to check its own output before presenting the final version.

This technique has a name in engineering: a *closed control loop*. You don't need to remember the term — but the idea is simple, and here's the difference in plain terms:

- **Open loop:** You ask for something. The AI gives you its first attempt. You read it, find problems, send corrections.
- **Checkpoint (Chapter 4):** You ask the AI to show a plan first. You review the plan, approve it, then let it work. You still catch the problems.
- **Closed loop:** You ask for something *and* tell the AI to review its own output against specific criteria before showing you the result. It catches some problems before you ever see them.

You're not replacing your judgement. You're adding a first pass that handles the mechanical stuff — so when the output reaches you, you can focus on the things only a human can evaluate: whether it's strategically right, politically appropriate, or actually what your audience needs.

Think of it like having a colleague who writes a draft and then proofreads it before putting it on your desk. You'll still review it, but you won't be the one catching typos and formatting problems.

---

## The simplest loop: "Now review what you just wrote"

The easiest way to close the loop is to add a review step to the end of your request. You ask the AI to produce something, then immediately ask it to critique its own output against specific criteria and revise.

### Without a review loop

> Write a summary of this report for our newsletter. Keep it under 200 words and make it engaging for a general audience.

Claude writes the summary. It's 240 words, uses two acronyms without explanation, and the opening sentence is generic. You notice these problems, send corrections, wait for the revision.

### With a review loop

> Write a summary of this report for our newsletter. Keep it under 200 words and make it engaging for a general audience.
>
> After you write the summary, review it against these criteria:
> - Is it under 200 words?
> - Does it avoid jargon and unexplained acronyms?
> - Does the opening sentence give the reader a reason to keep reading?
> - Could someone who hasn't read the report understand the summary on its own?
>
> If anything doesn't pass, revise the summary before showing it to me. Show me the final version only.

The same request, plus four lines. But now the AI catches the word count, the acronyms, and the weak opening *before* you see it. Your review can focus on whether the summary actually captures the right message — the kind of judgement call the AI can't make for you.

### When to use this

This works best for tasks with clear, checkable criteria — things like:

- Word or length limits
- Formatting requirements (bullet points, numbered lists, headings)
- Jargon-free language
- Consistency with a style or tone you've described
- Completeness (did the output cover all the points you listed?)

It works less well for subjective qualities. "Is this compelling?" is a hard question for the AI to answer about its own writing. "Does every paragraph start with a different word?" is easy.

### Try this now

Take a request you'd normally send to the AI. Add "After you write this, check it against these criteria:" followed by three specific, checkable requirements. Compare the result to what you'd normally get on a first pass.

---

## Writing criteria the AI can actually check against

The review loop is only as good as the criteria you give it. Vague standards produce vague reviews. Specific, checkable statements produce genuine quality improvement.

### From vague to checkable

Here's how to turn common quality expectations into criteria the AI can actually evaluate:

| What you're thinking | What to write in your criteria |
|---|---|
| "Make it good" | "Every claim is supported by a specific number, date, or example" |
| "Keep it short" | "No section longer than 100 words" |
| "Write clearly" | "No sentence longer than 25 words. No jargon without an immediate explanation" |
| "Match our tone" | "Match the tone of this sample: [paste a paragraph]. Conversational but professional — contractions are fine, slang is not" |
| "Be accurate" | "Every statistic must appear in the attached source document. Flag any claims you're not confident about" |
| "Make it complete" | "The output must address each of these points: [your list]. Check each one off" |

### A template for writing criteria

When you're not sure what criteria to use, start with these categories and fill in what matters for your specific task:

> After you write this, review it against these criteria:
>
> **Content:** [Does it cover everything I asked for? Is anything missing or added without being requested?]
>
> **Accuracy:** [Are facts, names, and numbers correct? Does anything need to be verified?]
>
> **Length:** [Is it within the word/page count? Is any section disproportionately long or short?]
>
> **Language:** [Is the vocabulary right for the audience? Any jargon, acronyms, or overly complex sentences?]
>
> **Format:** [Does it match the requested structure — headings, bullets, numbered lists?]
>
> If anything fails, fix it before showing me the result.

You don't need all five categories every time. Pick the ones that matter for the task. Two or three well-chosen criteria are better than a long checklist the AI races through.

### The rule of thumb

If you could explain to a new colleague how to check for something — "count the words," "look for acronyms," "make sure every section has a heading" — the AI can probably check for it too. If you'd have to say "use your judgement" or "you'll know it when you see it," keep that check for yourself.

---

## Multi-pass refinement: layering different checks

Sometimes one review pass isn't enough. Different kinds of quality need different kinds of attention, and asking the AI to check for everything at once can mean it doesn't do any of it well.

The solution: run the output through several review passes in sequence, each focused on one thing.

### How it works

Instead of one big list of criteria, you ask the AI to check for one quality at a time, revise, then check for the next.

> I've attached our Q3 results summary. Rewrite it as a press release for trade media.
>
> After you write it, run through these review passes in order:
>
> 1. **Accuracy pass:** Check every number, date, and proper name against the attached summary. If anything doesn't match, correct it.
> 2. **Tone pass:** Read the revised text and check that the tone is professional but not stiff — suitable for a trade publication, not an internal memo. Revise any sections that read too formally or too casually.
> 3. **Brevity pass:** Check that the total length is under 400 words. If it's over, cut the least essential detail from each paragraph rather than removing whole paragraphs.
>
> Show me the final version after all three passes.

Each pass has a clear focus. The accuracy check happens first because there's no point polishing the tone of a sentence that contains the wrong number. The brevity check happens last because earlier passes might add or change text.

### When to layer passes

Multi-pass refinement is worth the extra effort when:

- **The output combines facts and prose.** Check the facts first, then refine the writing.
- **You need both conciseness and completeness.** Check completeness first (did it cover everything?), then trim.
- **The task involves translation between registers.** Technical content rewritten for a general audience needs an accuracy pass (did we lose meaning when simplifying?) and a clarity pass (is the simplified version actually clear?).

For short, single-purpose tasks — "write a subject line," "fix this paragraph" — one review pass is enough. Reserve multi-pass for work that's important enough to justify the extra attention.

### A practical example: newsletter article from meeting notes

**Your request:**

> I've attached notes from our product team meeting. Write a 300-word article for the company newsletter summarising the key updates.
>
> After you write it, run these passes:
>
> 1. **Completeness:** The article must cover the three product launches discussed in the notes. Check that all three are mentioned.
> 2. **Confidentiality:** Remove any revenue figures, customer names, or internal project codenames. These are internal notes being turned into a public-facing piece.
> 3. **Readability:** Every sentence should be understandable by someone outside the product team. Replace technical terms with plain language.
>
> Show me the result after all three passes.

Notice the order: completeness first (make sure nothing is missing), then confidentiality (remove what shouldn't be there), then readability (polish what remains). Each pass builds on the last.

---

## Checklists as control loops

A checklist is the most structured form of a closed loop. You give the AI a list of items, ask it to evaluate its own output against each one, report what passes and what doesn't, and fix what failed.

### How to use a checklist

> Write an executive summary of the attached report. Then evaluate your summary against this checklist:
>
> - [ ] Under 250 words
> - [ ] Opens with the single most important finding
> - [ ] Mentions all three recommendations from the report
> - [ ] No acronyms without expansion on first use
> - [ ] Ends with a clear next step or call to action
> - [ ] Could be understood by someone who hasn't read the full report
>
> For each item, tell me whether it passes or fails. Fix any failures, then show me the revised summary with the completed checklist.

The AI comes back with something like:

> - [x] Under 250 words — 218 words
> - [x] Opens with the single most important finding — leads with the market share data
> - [ ] Mentions all three recommendations — only covered two; adding the third
> - [x] No acronyms without expansion — all expanded
> - [ ] Ends with a clear next step — ended with a summary; revising to include the proposed timeline
> - [x] Could be understood without the full report — no dependencies on report sections
>
> *Revised to address the two failures. Here's the updated summary:*

Now you have a summary that's already been through one round of quality control, *and* you can see exactly what was caught and fixed. Your review is faster because you know where to focus.

### Reusable checklists for common tasks

If you find yourself doing the same kinds of work regularly, build a checklist once and reuse it. Here are starting points for common document types:

**For emails to external stakeholders:**

- [ ] States the purpose in the first sentence
- [ ] Includes a specific ask or next step
- [ ] Under [your word limit] words
- [ ] Professional but not stiff — reads like a person, not a template
- [ ] No internal jargon or project codenames
- [ ] All names and titles are correct

**For reports and briefs:**

- [ ] Executive summary can stand alone
- [ ] Every claim is supported by data or a cited source
- [ ] Sections follow the requested structure
- [ ] Consistent level of detail throughout — no section is dramatically longer or shorter without reason
- [ ] Ends with clear recommendations or next steps

**For public-facing content:**

- [ ] Accessible to the target audience — no unexplained technical terms
- [ ] Key message appears in the first paragraph
- [ ] Under the specified length
- [ ] No confidential information (internal figures, project names, client names)
- [ ] Tone matches the publication or channel

Adapt these to your own work. A checklist that reflects your actual quality standards is far more useful than a generic one.

### Try this now

Take a piece of writing you recently asked the AI to produce. Write a five-item checklist of what "good" looks like for that kind of document. Now re-run the request with the checklist included. Compare the two outputs. The checklist version won't be perfect, but it should be noticeably closer to what you need on the first pass.

---

## When to close the loop yourself

Self-review catches real problems. But it doesn't catch everything, and knowing which checks to automate and which to keep manual is an important part of using this technique well.

### What the AI can reliably check

The AI is good at mechanical, rule-based checks — the kind of thing where "correct" has a clear definition:

- **Word and length limits.** It can count.
- **Format compliance.** Did it use the heading structure you asked for? Are the bullets parallel?
- **Jargon detection.** It can spot technical terms and either flag or replace them.
- **Completeness against a list.** If you said "cover these five topics," it can check whether it did.
- **Internal consistency.** It can notice when it refers to something as "Q3" in one place and "the third quarter" in another.
- **Acronym expansion.** It can check whether every acronym is explained on first use.

### What you still need to check yourself

The AI is not good at judging things that require knowledge it doesn't have or judgement it can't reliably make:

- **Factual accuracy about your organisation.** The AI doesn't know whether Sarah is the VP of Marketing or the VP of Communications. It doesn't know that last year's revenue figure was restated. It will check against documents you provide, but it can't verify against reality.
- **Political sensitivity.** It doesn't know that mentioning the Dublin office is fraught right now, or that the CEO hates the word "synergy." Organisational context is yours alone.
- **Strategic framing.** Whether the emphasis is right, whether the key message will land with this particular audience, whether this is the right time to lead with a risk rather than an opportunity — these are human calls.
- **Whether it actually sounds like you.** The AI can match a tone sample, but only you know whether the result sounds like something you'd put your name on.

### The practical split

A good rule of thumb: **let the AI catch the things you'd be embarrassed to miss, and save your attention for the things that require your judgement.**

| Let the AI check | Check it yourself |
|---|---|
| Spelling and grammar | Whether the argument is convincing |
| Word count and format | Whether the emphasis is right |
| Jargon and acronyms | Political and organisational sensitivity |
| Completeness against your brief | Factual claims about your business |
| Internal consistency | Whether it sounds like you |

This split means the output that reaches you has already cleared a basic quality bar. Your review time goes toward the high-value stuff — the judgement calls that only you can make.

---

## Putting it together: a complete controlled workflow

Here's how the techniques from this chapter combine with what you've learned in earlier chapters. The example: writing a quarterly update email to your team based on a set of raw notes.

### Step 1: Set up the task with a planning checkpoint (Chapter 4)

> I've attached my rough notes from this quarter. I need a 400-word email to my team summarising the key updates: what we accomplished, what's in progress, and what's coming next quarter.
>
> Before you write the email, read my notes and tell me:
> - What would you include in each section (accomplished, in progress, next quarter)?
> - Is there anything in the notes you'd leave out, and why?
> - What tone would you aim for?
>
> Don't write the email yet.

**You review the plan.** Claude's plan looks right, but it missed the new hire starting in April, and you want the tone slightly more energetic than what it described.

> Good plan. Two adjustments:
> - Add the new hire (Jamie, starting April 7) to the "coming next quarter" section.
> - Tone should be upbeat but grounded — celebrating wins without overselling. Think "team standup" not "press release."
>
> Now write the email.

### Step 2: Apply a self-review loop (this chapter)

You could have just said "now write the email." But since this goes to your whole team, you add criteria:

> Now write the email. After you write it, review it against these criteria:
>
> - [ ] Under 400 words
> - [ ] Covers all three sections: accomplished, in progress, next quarter
> - [ ] Mentions Jamie starting April 7
> - [ ] No project codenames — use plain descriptions instead
> - [ ] Tone is upbeat but grounded — not corporate, not gushing
> - [ ] Ends with something forward-looking, not a summary of what was already said
>
> Fix any failures before showing me the result. Show the completed checklist alongside the email.

### Step 3: Your review (the human close)

The AI sends you a 380-word email with a completed checklist — all items passing. Now you read it, but you're not checking for word count or codenames. You're checking:

- Does this *feel* right? Would your team read this and think it sounds like you?
- Is the emphasis right? Did it lead with the thing that actually mattered most this quarter?
- Is there anything politically sensitive — a project you shouldn't celebrate yet, a timeline you shouldn't commit to?

You catch one thing: it led with the product launch, but the bigger story for your team was the process improvement that reduced their weekly reporting burden. You redirect:

> Almost there. Swap the order — lead with the reporting process improvement (that's what the team will care about most), then the product launch. Keep everything else as-is.

### What just happened

You used a planning checkpoint to align on direction (Chapter 4). You used a self-review loop to handle mechanical quality (this chapter). And you used your own review for the judgement calls only you can make.

The total extra effort: one planning message, six lines of criteria. The result: an email that was close to right on the first real draft, with your time spent on emphasis and framing rather than catching formatting problems and missing details.

This is what it looks like when the techniques layer: each one handles a different kind of quality, and you stay focused on the part that actually needs you.

---

## The bridge to what's next

At this point, you have a solid toolkit for working with AI in your everyday workflow. You can write better requests (Chapter 1), communicate in the format the AI understands best (Chapter 2), work with real documents (Chapter 3), build in review steps (Chapter 4), track your versions (Chapter 5), and have the AI check its own work before it reaches you (this chapter).

Everything so far has worked within a chat interface — typing messages, attaching files, reading responses.

The next chapter introduces a different kind of tool: Claude Code as a VS Code extension. This is the one place in the guide where we ask you to step outside your comfort zone and try a new application. It's not a terminal or a coding environment in the way engineers use it — it's a visual workspace where you can work with files, folders, and AI assistance together in one place. It's not for everyone, and it's not required. But if you've been feeling the edges of what's possible in a chat window — wishing you could work with more files, automate repetitive checks, or build reusable workflows — it opens up a new level of capability.

That's the next chapter: [Tool-assisted workflows](07-tool-assisted-workflows.md).
