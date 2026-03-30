# File-based workflows

Moving beyond ephemeral chat messages to working with documents as inputs and outputs.

Everything in this chapter works in Claude's web and desktop apps. (The mobile app can handle simple conversations, but file attachments, projects, and the structured workflows below work much better on a full screen with a keyboard.) You'll use features you may not have tried yet — file attachments and projects — but you won't need to install anything new.

---

## Why files change the game

Up to this point, everything has happened inside a chat window. You type. The AI responds. You copy what you need and paste it somewhere else. It works, but it has a ceiling.

The ceiling shows up when your work involves more than a few paragraphs of input. Maybe you want the AI to revise a ten-page report, or summarise a long brief, or rewrite a document to match a different audience. Typing all of that into a chat message — or even copy-pasting it — gets awkward fast. You lose formatting. You hit length limits. You end up doing a lot of manual shuttling between your documents and the chat window.

File-based workflows fix this by letting you hand the AI your actual documents. Instead of describing what's in a file, you attach the file. Instead of pasting excerpts, you give it the whole thing.

This changes the dynamic in three ways:

**You start with real material.** The AI works on your actual draft, brief, or report — not on a condensed version you typed into a chat box. It sees the full context, including parts you might not have thought to mention.

**Your results are more usable.** When the AI revises a document rather than generating text in a chat bubble, the output is closer to something you can actually use — with the right structure, length, and level of detail.

**Your work persists.** Chat messages disappear when the conversation ends. Documents stick around. When you work with files, you're building on something durable — something you can save, share, revise again later, or hand to a colleague.

If you've been getting good results from conversational patterns alone, you might not need this yet. But if you've noticed yourself spending too much time copying text in and out of chat, or wishing the AI could just read your document — this is the section for you.

---

## Attaching files to a conversation

Claude's web and desktop apps let you attach files directly to a conversation. It's simpler than you might think.

### How to do it

**In the web app (claude.ai):** Click the paperclip icon in the message box, or drag and drop a file from your computer directly into the conversation.

**In the desktop app:** Same thing — paperclip icon or drag and drop.

You can attach a file at the start of a conversation or in the middle of one. Either way, Claude reads the file's content and can work with it from that point forward.

### What you can attach

Claude can read a wide range of file types. The ones you'll use most often:

| File type | What Claude sees |
|---|---|
| Word documents (.docx) | The text content, including headings, lists, and tables |
| PDFs | The text content (for text-based PDFs, not scanned images) |
| Plain text files (.txt) | Everything — what you see is what it gets |
| Markdown files (.md) | Full content with structure preserved |
| Spreadsheets (.csv) | The data in rows and columns |
| Images (.png, .jpg) | Claude can view and describe images, but this chapter focuses on text documents |

### What Claude actually sees

This is worth understanding, because it's where expectations sometimes don't match reality.

When you attach a Word document, Claude gets the text — the words, the headings, the lists, the tables. It does *not* get your fonts, colours, page layout, headers and footers, or embedded images (unless those images contain text it can read separately). Think of it as Claude reading a very clean, stripped-down version of your document. The content and structure come through; the styling doesn't.

For most tasks, this is exactly what you need. You're asking Claude to work with what you've *written*, not how it's *formatted*.

### When attachment works better than pasting

- **Long documents.** Anything over a few pages is easier to attach than to paste.
- **Structured documents.** Tables, multi-level headings, and lists survive attachment better than copy-paste in many cases.
- **Multiple files.** You can attach several files at once, which is hard to replicate by pasting.

### When pasting still makes sense

- **Short excerpts.** If you only need the AI to work with a paragraph or two, pasting is faster.
- **When you want to add context around the text.** Pasting lets you intersperse your instructions with the material: "Here's the paragraph: [text]. Here's what I want changed: [instructions]."

### Try this now

Take a document you're currently working on — a draft, a report, a set of notes. Attach it to a new Claude conversation and ask: "Summarise what you see in this document — headings, structure, and main topics." Check whether Claude's summary matches what you expected. This tells you exactly what came through and what didn't.

---

## Structuring a request around a document

Attaching a file is the easy part. The skill is in telling the AI what to *do* with it. This is where the conversational patterns from Chapter 1 and the markdown habits from Chapter 2 come together.

The most common mistake is attaching a file and writing something like:

> Please review this document.

"Review" can mean a dozen different things. Check for typos? Evaluate the argument? Suggest structural changes? Rewrite the whole thing?

### Separate the material from the task

When you're working with an attached document, your message needs to cover three things:

1. **What the document is** — give the AI enough context to understand what it's reading and why it matters.
2. **What you want done** — the specific task, not a vague verb like "review" or "improve."
3. **What good looks like** — constraints, audience, tone, format, or a quality bar.

### A real example

Say you've attached a draft blog post and you want help tightening it up.

**Too vague:**

> Here's my blog post. Can you make it better?

**Clear and actionable:**

> ## What this is
> A draft blog post about our company's new flexible working policy. It'll go on our intranet — readers are employees across all departments.
>
> ## What I need
> - Cut the length by about a third. It's too long for an intranet post.
> - The opening two paragraphs are too corporate-sounding. Make them more conversational — like a message from a colleague, not a policy announcement.
> - Keep all the specific policy details in the "What's changing" section. Don't cut those.
>
> ## Constraints
> - Don't change the section headings — those have been approved.
> - Keep the tone professional but warm. Not jokey.

The AI now knows what the document is, what to change, what to preserve, and what the output should feel like. It can do useful work on the first try instead of guessing.

### When you're not sure what you need

Sometimes you attach a document and genuinely don't know what to ask for — you just know something isn't working. That's fine. Ask the AI to help you diagnose:

> I've attached a draft of our quarterly update. Something about it isn't landing, but I'm not sure what. Can you read it and tell me:
> - What the main argument seems to be (so I can check if that matches my intent)
> - Where it loses momentum or gets repetitive
> - Which sections feel like they need the most work

This is using the AI as a reading partner, not a rewriting machine. The diagnosis helps you figure out what to ask for next.

### Try this now

Attach a document you've been meaning to revise. Instead of asking for a generic "review," write a request that names the specific thing you want: shorten it, change the tone, check the logic, restructure the argument. Notice how much more useful the response is when the task is specific.

---

## Common document tasks

The techniques so far apply to any kind of document work. This section walks through five tasks that come up constantly for writers, communicators, and strategists. Each one shows how to frame the request so the AI gives you something you can actually use.

### Revise a draft against a brief or style guide

You have a draft. You also have a brief, a style guide, or a set of standards the draft needs to meet. Attach both and ask the AI to close the gap.

> I've attached two files:
> 1. **draft.docx** — a first draft of our annual impact report
> 2. **style-guide.pdf** — our organisational writing guide
>
> Compare the draft against the style guide. Identify anywhere the draft doesn't follow the guide's rules — especially tone, sentence length, and jargon. Then revise the draft to bring it into line. Keep the content and structure; change the style.

The key is attaching the standard alongside the draft. Without it, the AI uses its own judgement about what "good" means. With it, the AI has the same reference point you do.

### Summarise a long document for a specific audience

Summaries are one of the most common AI tasks, but "summarise this" is too vague. Always say who the summary is for and what they need to do with it.

> I've attached the minutes from last week's leadership meeting (12 pages). Write a summary for team leads who weren't at the meeting. They need to know:
> - What was decided (not what was discussed — just the decisions)
> - Action items: who is doing what, by when
> - Anything that affects their team's priorities this quarter
>
> Keep it under one page. Use bullet points. Lead with the most important decisions.

Notice how "summarise this" became a specific brief: audience (team leads), purpose (know what was decided and what to do), format (bullets, one page), and priority order (most important first).

### Extract structure from unstructured text

You have a messy document — meeting notes, brainstorm output, interview transcripts — and you need it turned into something organised.

> I've attached raw notes from three customer interviews. Extract:
> 1. **Pain points** — what problems did customers mention? Group similar complaints.
> 2. **Feature requests** — anything they asked for or wished the product could do.
> 3. **Positive feedback** — what's working well?
>
> Present each category as a list. For each item, include a one-line quote from the interview that illustrates it, with the customer's name.

This works because you've defined the structure you want the information poured into, rather than asking the AI to figure out the "right" structure on its own.

### Compare two versions of a document

You have two drafts and you need to understand what changed, or you want the AI to evaluate which version is stronger.

> I've attached two versions of a project proposal:
> - **v1.docx** — the original draft
> - **v2.docx** — after my colleague's edits
>
> Compare them section by section. For each section, tell me:
> - What changed (additions, deletions, rewordings)
> - Whether the change improved or weakened the section, and why
> - Anything that was lost in v2 that I should consider restoring

### Build a new document from source material

You have inputs — notes, research, a brief — and you need a finished document that synthesises them.

> I've attached three files:
> 1. **research-notes.docx** — background research on the topic
> 2. **brief.pdf** — the communications brief with audience, objectives, and key messages
> 3. **previous-report.docx** — last year's version, for tone and format reference
>
> Write a first draft of this year's report following the brief. Use the research notes for content. Match the tone and structure of last year's report. Flag any places where the research doesn't cover something the brief requires — I'll fill those gaps manually.

The instruction to "flag gaps" is important. It tells the AI to be honest about what it can't do rather than making things up to fill the space.

### Try this now

Pick whichever task above is closest to something on your desk this week. Gather the files, attach them, and use the example request as a starting point — adapting it to your actual work. Pay attention to where the AI nails it and where it drifts. Those are the spots where your request needed more specificity.

---

## Working with multiple files

Once you're comfortable attaching a file to a conversation, the next step is working with several at once. This is where file-based workflows really start to pull ahead of chat-only approaches.

### Multiple attachments in one conversation

You can attach several files to a single message or across several messages in the same conversation. Claude can see all of them and work across them.

This is useful when:

- You're comparing documents (two drafts, a plan and a report, a brief and a deliverable)
- You're synthesising material from multiple sources
- You want the AI to apply a style guide or set of standards to a draft

When you attach multiple files, **name them clearly in your message.** Don't assume the AI knows which file is which:

> I've attached three files:
> 1. **Q1-report.docx** — the draft I need revised
> 2. **brand-voice.pdf** — our tone-of-voice guidelines
> 3. **example-report.docx** — a previous report that nailed the tone I want
>
> Revise the Q1 report using the brand-voice guide as the standard and the example report as a reference for tone.

### Projects: persistent context across conversations

Claude's Projects feature (available in claude.ai) lets you group files into a shared knowledge base that persists across conversations. This is different from attaching files to a single conversation: project files are available every time you start a new conversation within that project.

**When to use a project vs. single-conversation attachments:**

| Use case | Best approach |
|---|---|
| One-off task with a document | Attach the file to a conversation |
| Recurring work with the same reference materials | Create a project and add the reference files |
| Ongoing editing of a document over several sessions | Create a project so you don't re-attach each time |
| Quick question about a file | Attach to a conversation — no need for a project |

### Setting up a project

1. In claude.ai, create a new project and give it a descriptive name (e.g., "Q1 Communications" or "Annual Report 2026").
2. Add your reference files — style guides, briefs, background documents, anything the AI should have access to in every conversation.
3. Start a conversation within the project. The AI can see all the project files without you attaching them again.

You can add and remove files from a project as your work evolves. Think of the project as a persistent desk that stays set up between sessions, rather than a new blank table every time.

### Limits to keep in mind

Claude can work with a substantial amount of text, but it does have a context window — the total amount of information it can hold in mind at once. If your project files plus your conversation get very long, you may notice the AI losing track of details from earlier in the material. The next section covers what to do when this happens.

### Try this now

If you have a set of documents you use together regularly — a style guide and the drafts you apply it to, a brief and the deliverables that come from it — try setting up a project in claude.ai. Add the reference files and start a conversation. Notice how you can refer to "the style guide" or "the brief" without re-attaching them. It's a small convenience that adds up quickly in recurring work.

---

## Managing what comes back

The AI has done its work. Now you need to get the results out of the chat window and into the rest of your workflow.

### Copying and pasting output

For most tasks, you'll copy Claude's response and paste it into your word processor, email client, or wherever the final document lives. As covered in Chapter 2:

- **Formatted text copies well.** Bold, italic, headings, and bullet lists generally survive the paste into Google Docs, Word, and email clients.
- **Tables are less reliable.** They paste reasonably into Google Docs, less cleanly into Word and email. For important tables, consider asking Claude to output them as a simple list and building the table yourself, or paste into a spreadsheet first.

### Downloading longer responses

For longer outputs, copying from the chat window can be awkward — you might accidentally miss a section or grab extra content. If Claude has produced something substantial, you can:

- Select all the text carefully, or ask Claude to reproduce the output in a single clean block.
- If you're working on a document that you'll continue to revise with Claude, keep the conversation open. You don't need to extract the text after every exchange — just at the point where you're ready to move to final formatting.

### The round trip back to finished documents

Here's the full path your work typically follows:

1. **Your document goes in** — attached to a conversation or a project.
2. **The AI works on it** — revising, summarising, restructuring, or creating new content from it.
3. **The output comes back as text** — in the chat window, formatted in markdown.
4. **You move it to your final tool** — paste into Google Docs or Word, apply your organisation's styling, add anything the AI can't provide (images, branded headers, final layout).
5. **You share it** — as a Google Doc, Word file, PDF, or whatever your audience expects.

Steps 4 and 5 are where you add the polish. The AI handles content and structure; you handle presentation and sign-off.

### Keeping track of versions

When you're doing multiple rounds of revision with the AI, it's easy to lose track of which version is which. A few simple habits help:

- **Name your files clearly.** If you're downloading or saving drafts, include a date or version number: `report-v1.docx`, `report-v2-after-tone-edits.docx`.
- **Keep the conversation.** Claude remembers the full conversation, so you can always scroll back to see what changed and why.
- **Save your best instructions.** If you craft a request that gets great results, save it. You'll want to reuse it — and this is a preview of why the later chapter on version control is useful.

### Try this now

Take the output from one of the exercises earlier in this chapter and move it into a final document. Paste it into Google Docs or Word, apply your usual formatting, and see how much cleanup is needed. The answer will tell you how well-tuned your workflow is — and where you might want to adjust your requests to get output that's closer to ready.

---

## When files aren't enough

File-based workflows handle a lot, but they have limits. Knowing where those limits are — and what the symptoms look like — saves you from wasting time on an approach that can't work.

### The context window

Claude can hold a large amount of text in mind at once, but there is a ceiling. Think of it like a desk: you can spread out quite a few documents, but eventually the desk is full and things start falling off the edges.

In practice, this means:

- **Very long documents** (50+ pages of dense text) may not fit entirely in context. The AI might lose track of details from the beginning by the time it reaches the end.
- **Many files at once** can add up. If you've attached a style guide, a brief, two drafts, and a set of reference material, the AI is juggling a lot. Something might get dropped.
- **Long conversations** accumulate context. If you've been going back and forth for twenty messages with attached files, the total context can get large enough that earlier details fade.

### What it looks like when you've hit the limit

- The AI produces a summary that misses key points from early in the document.
- It seems to "forget" an instruction you gave several messages ago.
- Its responses become more generic — less specific to your actual material.
- It contradicts something it said earlier in the conversation.

If you notice these symptoms, you're probably bumping against context limits. It's not a bug — it's the AI doing its best with a full desk.

### What to do about it

**Split long documents.** If you have a 60-page report, work with it in sections rather than all at once. "Read section 3 and revise it against the brief" is more effective than "revise the whole report" when the report is very long.

**Prioritise your files.** Not everything needs to be attached at once. Attach the document you're working on and the most important reference. Add others only when they're needed for a specific question.

**Start fresh for new tasks.** If you've had a long conversation about one document and now want to work on something different, start a new conversation. The accumulated context from the previous task isn't helping and might be hurting.

**Summarise as you go.** For multi-step projects, ask the AI to summarise the key decisions and outputs so far. Then start a new conversation with that summary as context, rather than continuing to build on a very long thread.

### The bridge to what's next

These workarounds are effective, but they're also manual. You're the one deciding when to split a document, when to start a new conversation, when to summarise. That's fine — and for many people, this is a perfectly good place to work from.

But if you find yourself doing this kind of quality management regularly — checking that the AI hasn't drifted, catching errors before they propagate, making sure each step is solid before moving to the next — you're already doing a version of what the next chapter formalises: building in review checkpoints.

That's where we go next: [Review checkpoints](04-review-checkpoints.md).
