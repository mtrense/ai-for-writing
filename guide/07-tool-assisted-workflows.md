# Tool-assisted workflows

Everything in this guide so far has worked inside a chat window. You type a message, attach a file, read the response, and steer from there. That works — and for many tasks, it's all you need.

But if you've been working through the earlier chapters, you may have started to feel the edges. Maybe you wanted to revise a document but couldn't easily see exactly what the AI changed. Maybe you wished you could give the AI a whole folder of files as context instead of attaching them one by one. Maybe you tried the manual versioning from Chapter 5 and thought, "there has to be a better way to do this."

There is. This chapter introduces it — and it's the one place in this guide where we ask you to try a new application.

---

## Why a new tool (and why this one)

The chat interface is like working at a counter: you hand things over, you get things back, and everything happens through that single exchange window. It's simple, it's immediate, and it works for a lot of tasks.

But some work doesn't fit neatly through a counter window:

- **Multi-file projects.** A brief, a draft, a style guide, and a set of examples — all related, all needed as context. In chat, you're re-attaching files every conversation and hoping the AI keeps track.
- **Seeing what changed.** When the AI revises your document, chat shows you the whole new version. You're left comparing the old and new side by side yourself, hoping you catch every difference.
- **Reusable workflows.** The checklists from Chapter 6 work great — but you're pasting them into every new conversation. There's no way to say "always use these criteria."
- **Real version control.** Chapter 5 showed you manual snapshots. They work, but they're fragile and tedious for anything beyond a few files.

VS Code with the Claude Code extension solves these problems. It gives you a visual workspace where your files, your AI assistant, and your version history all live in one place.

### What VS Code actually is

VS Code is an application made by Microsoft. Engineers use it to write code, but that's not all it does — it's a general-purpose workspace for working with text files. Think of it as a very capable text editor with a built-in file browser, a way to compare document versions, and the ability to add extensions that give it new abilities.

It has a familiar interface: a sidebar with your files on the left, documents open in the main area, and panels you can show or hide. If you've used any modern application with a sidebar and tabs, you'll recognise the layout.

### What Claude Code adds

Claude Code is an extension you install inside VS Code. Once installed, it adds a panel where you can talk to Claude — similar to the chat interface you already know. The difference is that Claude can now see all the files in your project folder, make changes directly to your documents, and show you exactly what it changed before you accept anything.

You don't type code. You don't use a terminal. You talk to Claude in the same plain language you've been using throughout this guide. The tool around it is just more capable.

### An honest word about the learning curve

This is more setup than anything else in this guide. You'll need to download and install an application, add an extension, and learn a new interface. Budget an hour or two for the initial setup and orientation — possibly less if the downloads go quickly, possibly more if you like to explore.

The interface will feel unfamiliar at first. That's normal. Give yourself permission to be slow with it. By the end of this chapter, you'll know whether the investment is worth it for your work — and if it isn't, everything from Chapters 1–6 still works exactly as before.

---

## Setting up from zero

This section walks through every step. If any of this is already familiar, skip ahead.

### Step 1: Install VS Code

1. Go to [code.visualstudio.com](https://code.visualstudio.com)
2. Download the version for your computer (Mac, Windows, or Linux — the site should detect this automatically)
3. Install it like any other application — open the downloaded file and follow the prompts
4. Open VS Code. You'll see a welcome screen. You can close it.

That's it. VS Code is free and doesn't require an account.

### Step 1b (Windows only): Install Git for Windows

Claude Code on Windows needs a small piece of software called Git to run properly. If you're on a Mac, skip this step — macOS includes what's needed.

1. Go to [git-scm.com/downloads/win](https://git-scm.com/downloads/win)
2. Download the installer and run it
3. You can accept all the default settings — just click through the installer
4. Once it's finished, **close and reopen VS Code** so it can find the new software

If you see an error mentioning "git-bash" or "bash.exe" after installing, the installer may have put Git in an unusual location. In that case, you'll need to tell Claude Code where to find it — the error message will include instructions. But for most people, the defaults work fine.

### Step 2: Install the Claude Code extension

1. In VS Code, look for the square icon on the left sidebar — that's the Extensions panel. Click it.
2. In the search box at the top, type **Claude Code**
3. Find the extension by Anthropic and click **Install**
4. Once installed, you'll see a Claude icon appear in your sidebar

You'll need to sign in with your Anthropic account (the same one you use for Claude chat). The extension will walk you through this.

### Step 3: Open a project folder

This is the key mental shift: instead of attaching individual files to a conversation, you open a *folder* — and everything inside it becomes available to Claude.

1. In VS Code, go to **File → Open Folder**
2. Choose a folder on your computer that contains some documents you're working on — or create a new folder and put a few files in it
3. You'll see your files appear in the sidebar on the left

That folder is now your "project." Claude can see every file in it, and any changes you make are saved right there on your computer.

### Finding your way around

You only need to know three areas:

- **The file sidebar** (left side): shows all files in your project folder. Click a file to open it.
- **The editor** (centre): where your documents appear. You can have multiple files open in tabs.
- **The Claude Code panel** (usually right side or bottom): where you talk to Claude. This works like the chat interface you already know — type a message, get a response.

Everything else you can ignore for now.

*(Dated March 2026. VS Code and the Claude Code extension are updated frequently — if these steps don't match exactly, look for the closest equivalent.)*

### Try this now

Open VS Code, install the Claude Code extension, and open a folder that contains at least two or three documents you're working on. Don't do anything with them yet — just get comfortable with the layout. Click a few files in the sidebar to open them. Find the Claude Code panel and send a simple message: "What files are in this project?" Confirm that Claude can see what you see. That's your setup done.

---

## Your first workflow: revising a document

Let's start with something familiar: asking Claude to revise a document. You've done this in chat (Chapter 3). Now you'll see what's different when you do it in VS Code.

### The chat way (what you already know)

1. Open Claude in your browser
2. Attach your document
3. Type: "Revise this to be more concise. Keep the structure but cut the word count by about 30%."
4. Read the response — a complete new version of the document
5. Compare the old and new versions yourself, manually, to see what changed
6. Copy the new version into your working document

### The VS Code way

1. Open your project folder in VS Code (your document is already there in the sidebar)
2. In the Claude Code panel, type: "Revise `my-document.md` to be more concise. Keep the structure but cut the word count by about 30%."
3. Claude proposes changes — and shows you a **diff** right in the Claude Code panel: the removed text and the new text, with every change highlighted
4. You review the changes and click to accept or reject them
5. When you accept, your file is updated in place. No copying, no pasting.

### What just changed

The task was identical. The difference is in the feedback loop:

- **You can see exactly what changed.** Not "here's a new version, compare it yourself" — the tool highlights every addition, deletion, and edit.
- **You stay in control at the change level.** Like that rephrased introduction but don't want the shortened conclusion? Accept one, reject the other — right from the Claude Code panel.
- **Your file updates in place.** No copying between windows. The document in your project folder is the document.

This is the same revision workflow from Chapter 3, but with the friction removed from the review step.

### Try this now

Pick a document in your project folder that could use tightening — something you'd normally paste into a chat window. Ask Claude to revise it (for conciseness, tone, clarity — whatever it actually needs). When the diff view appears, don't accept everything immediately. Read through the highlighted changes. Accept the ones you like, reject one or two that you'd rather keep as-is. Notice how different this feels from reading a complete new version in a chat window and trying to spot the differences yourself.

---

## Working across multiple files

This is where the VS Code approach starts to pull ahead of chat in a way that's hard to replicate.

### The scenario

You're writing a quarterly update email. You have:

- `team-brief.md` — the project brief with goals and metrics
- `draft-update.md` — your working draft
- `style-notes.md` — notes on tone and format from the last time your manager gave feedback

In chat, you'd need to attach all three files and explain the relationship between them. Next conversation, you'd attach them all again.

### In VS Code

All three files are in your project folder. Claude can already see them. You just say:

> Revise `draft-update.md`. Use `team-brief.md` for the factual details and metrics, and follow the tone and formatting guidance in `style-notes.md`.

Claude reads all three files, revises the draft, and shows you the changes. Your brief and style notes stay untouched. The draft gets updated.

Next week, when you need to write another update, those context files are still there. You don't re-attach anything. You open the same folder and start a new conversation.

### Persistent context vs. re-attaching

This is the practical difference between "files in a chat" and "files in a project":

| | Chat | VS Code project |
|---|---|---|
| Adding context files | Attach each time | Already there |
| Number of files | Limited by upload constraints | Entire folder available |
| Updating context | Attach the new version next conversation | Edit the file; it's always current |
| Organisation | You remember what to attach | Folder structure does the work |

For one-off tasks with a single document, the chat approach is perfectly fine. For ongoing work with a stable set of reference files, a project folder saves real time.

### Try this now

If you have a set of related documents — a brief and a draft, a style guide and something that should follow it, notes and a summary — put them in the same project folder. Ask Claude to revise one file using another as a reference: "Revise `draft.md` to follow the tone guidance in `style-notes.md`." Notice that you didn't attach anything. The files were just there.

---

## Version control made real

Chapter 5 introduced the concept of version control — saving snapshots of your work so you can always get back to a known-good state. There, you did it manually: copying files, adding dates to filenames, keeping track yourself.

VS Code has version control built in. It uses the same system (called Git) that software engineers rely on, but you interact with it through buttons and menus, not by typing commands.

### Saving a checkpoint (commit)

After you've made changes you're happy with:

1. Look at the left sidebar for the **Source Control** icon (it looks like a branching line, and it may show a number indicating changed files)
2. Click it. You'll see a list of files that have changed.
3. Type a short description of what you did — for example: "Revised Q1 update to cut length and add metrics"
4. Click the checkmark button (or press Cmd+Enter / Ctrl+Enter)

That's a commit. It's a snapshot of every file in your project at that moment, labelled with your description.

### Going back to a previous checkpoint

Changed your mind? Want to see what the document looked like before your last round of revisions?

You can ask Claude Code directly:

> Show me what `draft-update.md` looked like before my last commit.

Or use VS Code's built-in timeline view — click a file, then look for "Timeline" at the bottom of the sidebar to see every saved version.

### Branching: trying two approaches

This is where version control gets genuinely powerful for writing work.

Say you're not sure whether your quarterly update should lead with accomplishments or challenges. Instead of making a copy of the file:

1. Create a **branch** — think of it as a parallel timeline for your project
2. Try approach A (lead with accomplishments)
3. Save a checkpoint
4. Switch back to where you started
5. Create another branch
6. Try approach B (lead with challenges)
7. Compare the two versions

In VS Code, branching is available through the Source Control panel. You can switch between branches with a click, and each one preserves the state of your entire project — not just one file.

This is the same concept from Chapter 5's "save a version before you experiment" advice, but without the filename gymnastics.

### You don't need to learn Git

The version control features in VS Code work through its visual interface. You don't need to learn Git commands, and you don't need to understand the underlying system. Think of it as a very reliable undo history that works across files and sessions, with labels you write yourself.

If you want to learn more about Git later, you can. But for document work, the VS Code interface is enough.

### Try this now

Make a change to a document in your project — any change. Then open the Source Control panel (the branching-line icon in the sidebar), type a short description like "test commit — trying out version control," and click the checkmark. You've just saved your first checkpoint. Now make another change — something you're not sure about. Save another checkpoint. Then look at the Timeline view at the bottom of the sidebar and click your earlier checkpoint to see the previous version. That's the whole workflow: change, save, go back if you need to.

---

## Building reusable workflows

In Chapter 6, you learned to write criteria the AI can check against — checklists that catch mechanical errors before the output reaches you. The limitation in chat is that those checklists live in your messages. Every new conversation, you paste them in again.

In a VS Code project, you can save them as files — and they become part of your workflow permanently.

### Saving review criteria as a project file

Create a file in your project called `review-checklist.md`:

```markdown
# Review checklist for team communications

- [ ] Under 500 words
- [ ] No jargon — if a team member outside the project would need context, rephrase
- [ ] Specific metrics where possible, not vague claims
- [ ] Action items have owners and dates
- [ ] Tone: direct and warm, not corporate
- [ ] Closes with a clear next step
```

Now, whenever you ask Claude to write or revise a team communication, you can say:

> Revise `draft-update.md` and check the result against the criteria in `review-checklist.md`. Fix any failures before showing me the result.

The checklist is always there, always current. Update it once when your standards change, and every future revision uses the new version.

### Instruction files: teaching Claude your preferences

You can create a special file called `CLAUDE.md` in your project folder. Claude Code reads this file automatically at the start of every conversation. It's a place to put standing instructions — the kind of thing you'd otherwise repeat at the start of every chat.

For example:

```markdown
# Project instructions

## Writing style
- British English spelling
- Oxford comma: yes
- Tone: professional but not stiff
- Default audience: internal team, not external stakeholders

## Review standards
- Always check output against `review-checklist.md` before presenting
- Flag any claims that aren't supported by the source documents
```

With this file in place, Claude starts every conversation already knowing your preferences. You don't re-explain your style, your audience, or your review standards. They're baked into the project.

### Reusable quality gates

Combining these ideas, you can build a lightweight quality process:

1. **Instruction file** sets the defaults (style, audience, tone)
2. **Checklist files** define the criteria for different document types
3. **Source files** provide the facts and context
4. **Your request** says what to write or revise

The AI handles the mechanical quality. You handle the judgement. This is the same division of labour from Chapter 6, but now the setup persists across every session.

### Try this now

Create a file called `review-checklist.md` in your project folder. Write three to five criteria that matter for the kind of documents you produce most often — word count, tone, jargon, completeness, whatever you find yourself checking manually. Then ask Claude to revise a document and check the result against that file. See whether having the checklist as a persistent file changes how you frame your requests — and whether you stop pasting the same instructions into every conversation.

---

## When this is (and isn't) worth the investment

Everything in this chapter requires more setup than anything in Chapters 1–6. Here's an honest assessment of when that setup pays for itself.

### Good fit

- **Multi-file projects.** If you regularly work with several related documents — a brief plus a draft plus reference material — the persistent project folder saves real friction.
- **Recurring document types.** If you write the same kind of document regularly (weekly updates, project briefs, client communications), reusable checklists and instruction files compound over time.
- **Version-sensitive work.** If you need to track what changed, when, and why — especially across multiple files — real version control is vastly more reliable than manual snapshots.
- **Collaborative content.** If multiple people contribute to the same documents, version control keeps everyone's changes tracked and mergeable.

### Not necessary

- **One-off, single-document tasks.** If you're summarising one article or drafting one email, the chat interface is faster and simpler.
- **Work that's already smooth.** If your current chat-based workflow is getting the job done without friction, there's no reason to add complexity.
- **Quick questions and brainstorming.** The chat interface is ideal for freeform thinking. You don't need a project folder to bounce ideas around.

### The honest cost

- **Setup time:** About an hour to install everything and get oriented. Another hour to feel comfortable.
- **Learning curve:** The VS Code interface is unfamiliar at first. You'll feel slow for a few sessions.
- **Overhead:** Keeping files organised in a project folder takes a small amount of discipline. It's less work than managing scattered files on your desktop, but it's different.
- **Not a replacement:** You'll likely still use the chat interface for quick tasks. VS Code is additive — it handles what chat can't, not everything.

---

## Where to go from here

You've now seen the full range of what's in this guide:

1. **Conversational patterns** — getting better results from a chat window
2. **Markdown** — the shared language between you and the AI
3. **File-based workflows** — working with real documents, not just messages
4. **Review checkpoints** — building in human review before the AI goes too far
5. **Version control** — experimenting with confidence
6. **Closed control loops** — having the AI check its own work
7. **Tool-assisted workflows** — a visual workspace that brings it all together

These aren't steps you have to complete in order. They're options. Most people will find their level somewhere in the middle and stay there — using conversational patterns daily, pulling in file-based workflows for bigger projects, maybe adding review checklists for documents that matter.

The best workflow isn't the most advanced one. It's the one you've tested against your actual work and found worth the effort.

Start where you are. Try the next thing when you feel the friction. And trust your own judgement about when a technique is helping and when it's just adding steps.

---

*Last updated: March 2026*
