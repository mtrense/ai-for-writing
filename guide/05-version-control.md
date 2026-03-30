# Version control for non-engineers

Experimenting with confidence, knowing you can always get back to a known-good state.

Everything in this chapter works in Claude's web and desktop apps, using the conversational and file-based techniques from the previous chapters. The last section previews what becomes possible with dedicated tools — but you don't need those to get value from the rest.

---

## Why version control matters

You've revised a document three times, and the current version is worse than the one before. You want to go back — but you saved over it, or you can't remember which chat message had the good version, or you closed the conversation yesterday and the context is gone.

This happens constantly in AI-assisted work. The AI is fast, which means you can generate a lot of variations quickly. But speed creates its own problem: **the more versions you produce, the harder it is to keep track of which one was actually good.**

Without a way to mark, save, and return to known-good states, you end up doing one of two things:

1. **Being too cautious.** You avoid asking for big changes because you're afraid of losing what you have. This defeats the purpose of using AI — you're leaving its best capabilities on the table.
2. **Losing good work.** You let the AI run, it overwrites something that was working, and you spend time recreating what you already had.

Version control solves both problems. It gives you the confidence to experiment freely, because you always know you can get back to where you were.

If you've been using the review checkpoints from the previous chapter, you're already mitigating some of this — catching problems before they spread. Version control complements that by giving you a safety net for the problems that slip through.

---

## The concept: snapshots you can return to

If you've ever played a video game with save points, you already understand version control.

Before you enter the boss fight, you save. If you lose, you reload. You don't have to replay the entire game from the beginning — just from the last save point.

Version control for documents works the same way:

1. **You reach a state you're happy with.** Maybe the first draft is solid, or you've just finished a revision that nailed the tone.
2. **You mark that state.** You save it somewhere you can find it again.
3. **You experiment freely.** Try a different structure, a new opening, a completely different angle.
4. **If the experiment works, great.** Keep going from here.
5. **If it doesn't, you go back to the save point.** No damage done. No time wasted trying to reconstruct what you had.

That's the whole idea. The rest of this chapter is about practical ways to create those save points using the tools you already have — and recognising when you need better tools.

The key shift is this: **stop thinking of "save" as one action and start thinking of it as two.** Saving your current work is one thing. Marking a version you might want to return to is another. Most of the pain comes from not distinguishing between the two.

---

## Version control you're already doing

You already have version control instincts. You just might not call them that.

### Save As (the classics)

`report_v1.docx`, `report_v2.docx`, `report_v2_revised.docx`, `report_v2_revised_FINAL.docx`, `report_v2_revised_FINAL_actually_final.docx`.

Everyone has been here. It works — up to a point. You can always go back to an earlier file. The problem is that after a few rounds, you can't remember what changed between versions, you're not sure which "final" is actually final, and your folder is a mess.

**What it does well:** Each version is a complete snapshot. You can always open an old file and see exactly what it looked like.

**Where it breaks down:** No easy way to see what changed between versions. File names don't carry enough information. Gets unwieldy fast.

### Google Docs version history

Google Docs automatically saves every edit and lets you browse back through time. This is genuinely good version control — for one document at a time.

**What it does well:** Automatic. No effort required. You can see exactly what changed and when, and restore any previous state.

**Where it breaks down:** Only works within Google Docs. Doesn't help when you're working across multiple files, or when your "document" is a conversation with an AI that produces output you then paste somewhere else.

### Undo

The most basic version control: Ctrl+Z (or Cmd+Z on Mac). It works within a single editing session, stepping backwards through your changes one at a time.

**What it does well:** Immediate. Requires zero planning.

**Where it breaks down:** Only goes back within the current session. Close the document and your undo history is gone. And it's linear — you can't undo one specific change from ten minutes ago without also undoing everything since.

### What these have in common

All of these approaches work for simple, single-document workflows. They start to fail when:

- You're working across multiple documents that need to stay in sync
- You want to compare two versions side by side and see exactly what changed
- You need to undo a specific change without losing everything that came after it
- You're collaborating with an AI across multiple conversations and the "document" is scattered across chat messages and file attachments

The techniques in the rest of this chapter address these gaps without requiring any new tools.

---

## Versioning in Claude conversations

When you're working with Claude in a chat interface, your version control options are limited — but there are practical habits that make a real difference.

### Keep a "known-good" copy before big revisions

Before you ask Claude to make a major change to a document, save what you have. This is the "save before the boss fight" move.

Practically, this means:

- **Copy the current version into a separate document** — a new file, a note, even a blank email to yourself. Whatever is fast and accessible.
- **Or paste it into the conversation as a reference point.** "Here's the current version I'm happy with. I'm about to ask you to try something different. If it doesn't work, I'll want to come back to this."

This takes ten seconds and can save you real frustration.

### Use artifacts as snapshots

In Claude's web and desktop apps, when Claude generates a substantial piece of text, it often appears as an artifact — a document-like panel alongside the conversation. You can copy artifacts, and earlier ones remain accessible as you scroll up through the conversation.

Use this to your advantage:

- After a revision you like, explicitly acknowledge it: "This version is good. I'm going to try a different approach in the next message." This creates a clear marker in your conversation history.
- If you want to try a variation, say so: "Keep the version you just wrote as our baseline. Now try a version that takes a completely different angle on the opening." You now have two versions in the same conversation, and you can compare them.

### Ask Claude to preserve while experimenting

You can make version control part of your request:

> Here's my current draft [attached]. I want to experiment with restructuring the argument, but I don't want to lose the current version.
>
> First, save the key elements I should preserve no matter what:
> - The main thesis (summarise it in one sentence)
> - The three strongest pieces of evidence
> - The closing call to action
>
> Then try a restructured version. I'll compare it against the original and decide which parts to keep from each.

This approach uses Claude itself as a versioning tool. By having it extract the essential elements first, you create a reference point that makes it easy to evaluate the new version — and easy to reconstruct the old one if needed.

### When a conversation gets long

Long conversations create their own version control problem. You made a good revision in message 5, iterated in messages 6-8, and now in message 15 you realise the version from message 5 was actually better. Scrolling back through a long conversation to find and recover a specific version is painful.

Two habits that help:

1. **Periodically save the "current best" outside the conversation.** Every few rounds, copy the best version into a separate document. If the conversation goes sideways, you have a recent save point that doesn't require archaeological excavation.
2. **Start a new conversation with the good version.** If you've been going back and forth and the context is getting muddled, it's often better to start a fresh conversation with "Here's where I am [attach the current best version]. Here's what I want to do next." This gives Claude a clean context while you keep the old conversation as a reference.

---

## Versioning with files and projects

Once you move from chat-only workflows to working with files — as covered in Chapter 3 — your versioning options improve significantly.

### A simple naming convention that works

The `_v1`, `_v2` approach works if you add one thing: a brief description of what changed.

Instead of:
```
proposal_v1.md
proposal_v2.md
proposal_v3.md
```

Try:
```
proposal_v1_initial-draft.md
proposal_v2_restructured-argument.md
proposal_v3_added-budget-section.md
```

You can now look at your files and immediately know what each version represents, without opening them. When you want to go back, you know which version to grab.

### Using Claude Projects for version management

Claude Projects let you attach files that persist across conversations. You can use this as a lightweight version control system:

1. **Keep your current working version as an attached file.** This is the document Claude sees and works from.
2. **When you reach a good state, save a snapshot.** Download or copy the current version with a descriptive name before making the next round of changes.
3. **Keep a "versions" note in the project.** A simple text file that lists what changed in each version:

```
## Version history

### v3 — tightened argument, added budget section
- Reorganised sections 2-4 based on reviewer feedback
- Added budget estimates to section 5
- Current working version

### v2 — restructured for board audience
- Changed from chronological to priority-based structure
- Cut technical detail in sections 3-4

### v1 — initial draft
- Complete first draft based on project brief
```

This version log takes seconds to maintain and saves real time when you need to understand how you got here or go back to a specific state.

### When to branch a conversation vs. save a file

Sometimes you want to try two different directions without committing to either. You have two options:

**Branch the conversation** — ask Claude to try both approaches in the same conversation:

> Give me two versions of section 3. Version A: keep the current structure but tighten the language. Version B: restructure around the three key findings instead of chronological order. I'll compare them and decide.

This works well for short sections where you want a quick comparison.

**Save and start a new conversation** — save your current version as a file, then start a fresh conversation to try a different approach:

This works better for large documents or fundamentally different approaches, because each conversation has a clean context focused on one direction. You can compare the results afterwards.

### A practical workflow

Here's what this looks like in practice for a multi-session project:

1. Start with your source material attached to a Claude Project.
2. Work through the first draft in a conversation, using review checkpoints from Chapter 4.
3. When the first draft is good, save it as `project_v1_first-draft.md`.
4. Start a new conversation for revisions. Attach the v1 draft and describe what needs to change.
5. When revisions are done, save as `project_v2_revised-after-review.md`.
6. Keep both versions. If a reviewer prefers something from v1, you can find it instantly.

This is manual. It requires discipline. But it works — and it requires no tools beyond what you're already using.

---

## When simple versioning isn't enough

The techniques above handle most single-document, single-author workflows well. But there are situations where they start to strain.

### Signs you've outgrown copy-paste versioning

- **Multiple documents need to change together.** You're revising a report and its executive summary and a slide deck, and they all need to stay consistent. Versioning each one separately means you can't easily go back to a state where all three were in sync.
- **You want to compare across several revisions.** Not just "current vs. previous" but "what exactly changed between v2 and v5?" With named files, this means opening both and reading them side by side. For long documents, this is slow and error-prone.
- **You need to merge work.** You tried two different approaches to section 3 and want to combine the opening from version A with the evidence from version B. Copy-pasting between documents works, but it's fiddly and easy to introduce errors.
- **You're collaborating.** If someone else is also making changes, keeping track of who changed what and when becomes genuinely difficult with files alone.

### What these problems have in common

They all involve the same underlying challenge: you need to track *changes*, not just *states*. Knowing that you have v1, v2, and v3 is useful. Knowing exactly what changed between them — line by line — is much more powerful.

This is what dedicated version control tools are designed to do. And while those tools were built for software engineers, the problems they solve aren't engineering problems. They're document problems. You've been dealing with them in every "track changes" session and every "which version is current?" email thread.

If you recognise yourself in the signs above, the next section is worth reading. If your current approach is working, it's fine to stop here — you can always come back.

---

## A gentle introduction to real version control

This section is a preview, not a tutorial. It's here to show you what becomes possible if you decide the simpler approaches aren't enough — and to take the mystery out of tools you might have heard of but assumed weren't for you.

### What "real" version control looks like

Dedicated version control tools — the kind software engineers use every day — solve the exact problems described in the previous section. They let you:

- **See exactly what changed between any two versions.** Not "open both files and squint" — an actual highlighted view showing every addition, deletion, and modification, line by line.
- **Go back to any previous state with one action.** Not "find the right file and hope it's the one you want" — a guaranteed-accurate snapshot of everything as it was at that moment.
- **Try something experimental without risk.** Create a "branch" — a parallel version of your work where you can try anything, knowing that your main version is untouched. If the experiment works, you merge it in. If not, you delete the branch and nothing happened.
- **Track multiple files as one project.** When you go back to a previous state, *all* the files go back together, not just one.

### Where this connects to Claude Code

Chapter 7 will cover Claude Code as a VS Code extension — a tool that brings these version control capabilities into a visual, approachable environment. VS Code is not a terminal. It's an application with buttons, menus, and a familiar interface. If you can use Google Docs, you can learn to use VS Code.

With Claude Code in VS Code, you can:

- Ask Claude to make changes to your documents and *see exactly what it changed* in a side-by-side view before you accept
- Save checkpoints (called "commits") with descriptions, and return to any of them
- Create branches to try different approaches, then compare them visually
- Work across multiple files in a project while keeping everything in sync

This is the payoff for working with files and markdown, as covered in Chapters 2 and 3. Those skills transfer directly — markdown files are exactly what version control tools work with best.

### Is this for you?

Maybe. Here's an honest assessment:

**Worth considering if:**
- You regularly work on documents across multiple sessions and lose track of versions
- You work with multiple related documents that need to stay in sync
- You want to experiment more freely but feel constrained by the fear of losing good work
- You're curious and willing to spend an hour or two learning a new tool

**Probably not necessary if:**
- Your work is mostly single-document, single-session tasks
- The naming convention and manual snapshot approach from earlier in this chapter is working fine
- You're happy with your current workflow and don't feel the friction described above

There's no pressure. Everything in Chapters 1-6 works without any of this. But if you've been feeling the limitations of manual versioning, know that there are tools that solve those problems cleanly — and Chapter 7 will show you how to get started with them.

---

## The bridge to what's next

Version control gives you the confidence to experiment — knowing you can always get back to where you were. But so far, the quality checks have been manual: you review the output, you decide if it's good, you redirect if it's not.

What if some of those checks could happen automatically? What if you could tell the AI "check your work against these criteria before showing me the result" — and have it catch its own mistakes?

That's the idea behind closed control loops, and it's the next chapter: [Closed control loops](06-closed-control-loops.md).
