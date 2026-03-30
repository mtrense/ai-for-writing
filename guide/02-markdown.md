# Markdown — the shared language

Markdown is the format that sits between how you write and how AI tools work. Learning a little of it gives you more control over what you get back.

Everything in this chapter works in Claude's web, desktop, or mobile app. You won't need to install anything. By the end, you'll be able to read any markdown the AI throws at you, write enough to make your requests clearer, and move work back and forth between markdown and the tools you already use.

---

## Why markdown matters for AI work

When you type a message to Claude, you're writing in plain text. When Claude responds, it's writing in plain text too — but with a few extra marks sprinkled in. A `**` here to make something bold, a `#` there to create a heading, a `-` to start a bullet point.

That's markdown. It's not a programming language. It's just a way of adding structure to plain text using characters you already have on your keyboard.

Here's why it matters for working with AI:

**It's what the AI thinks in.** Claude's responses are written in markdown before they're rendered into the nicely formatted text you see on screen. When you understand the underlying format, you can be more precise about what you ask for and better judge what you get back.

**It's the bridge between chat and documents.** Right now, you're probably copying text between a chat window and your word processor. Markdown is the common ground that makes that handoff smoother. It carries structure — headings, lists, emphasis — in a way that plain text doesn't.

**It makes your requests clearer.** When you add a little markdown to your own messages — even just headings and bullet points — the AI consistently produces better-organised responses. It's not magic; you're giving it a structured input, so it mirrors that structure back.

You don't need to become fluent in markdown. You just need to recognise it when you see it and use a handful of elements when they're helpful. That's what this chapter covers.

---

## Reading markdown you didn't write

When Claude responds, the app renders markdown into formatted text — bold becomes **bold**, headings become large text, and so on. But sometimes you'll see the raw markdown: when you copy a response into a plain text editor, when you're working with files, or when formatting looks off and you want to understand why.

Here are the elements you'll run into most often. The left column shows what you'd see in raw markdown; the right column shows what it looks like when rendered.

### The essentials

| What you see | What it means | Rendered as |
|---|---|---|
| `# Heading` | Top-level heading | **Large bold text** |
| `## Heading` | Second-level heading | **Slightly smaller bold text** |
| `### Heading` | Third-level heading | **Smaller bold text** |
| `**bold text**` | Bold / strong emphasis | **bold text** |
| `*italic text*` | Italic / light emphasis | *italic text* |
| `- item` | Bullet point | A bulleted list item |
| `1. item` | Numbered list item | A numbered list item |
| `> quoted text` | Blockquote | Indented, often with a vertical bar |
| `[link text](URL)` | A hyperlink | Clickable link text |
| `---` | Horizontal rule | A dividing line |

### A few more you'll encounter

**Tables** look like grids made of pipes and dashes:

```
| Name    | Role          |
|---------|---------------|
| Sarah   | Editor        |
| James   | Project lead  |
```

They're fiddly to write by hand, but easy to read once you know the pattern — and you can always ask Claude to create them for you.

**Code formatting** uses backticks. A word wrapped in single backticks (`` `like this` ``) appears in a monospace font, usually for technical terms. A block wrapped in triple backticks creates a code block:

````
```
This is a code block.
Everything inside keeps its formatting exactly as written.
```
````

You probably won't write code blocks yourself, but Claude uses them in responses, and it helps to know they're just a formatting container — not something you need to understand as code.

### Try this now

Ask Claude to explain something to you — any topic you're curious about. When you get the response, try copying it into a plain text editor (Notepad, TextEdit, or whatever you have). You'll see the raw markdown behind the formatted text. Look for headings, bold text, and lists. See if you can match each markdown mark to the formatting you saw in the chat window.

---

## Writing markdown yourself

You already know most of this. If you've ever typed a dash followed by a space to start a list item, you've written markdown. The full language has dozens of features, but for working with AI, you need about six:

### What you'll actually use

**Headings** — start a line with `#` signs. One `#` for a main heading, two `##` for a subheading, three `###` for a sub-subheading. Always put a space after the `#`.

```
# Main heading
## Subheading
### Smaller subheading
```

**Bold** — wrap a word or phrase in double asterisks: `**important point**` becomes **important point**.

**Italic** — wrap in single asterisks: `*emphasis*` becomes *emphasis*.

**Bullet lists** — start each line with a dash and a space:

```
- First point
- Second point
- Third point
```

**Numbered lists** — start each line with a number, a period, and a space:

```
1. First step
2. Second step
3. Third step
```

**Blockquotes** — start a line with `>` and a space. Useful for including a passage you want the AI to reference:

```
> This is a quote from the original document that I want you to work with.
```

That's it. Those six elements cover the vast majority of what you'll need.

### Don't worry about getting it perfect

Markdown is forgiving. If you forget the space after a `#`, most tools will still figure it out. If you use `*` instead of `-` for bullet points, it works the same way. The AI will understand your intent even if your formatting isn't textbook-correct.

The point isn't to write pristine markdown. It's to add just enough structure that the AI can see how your information is organised.

### Try this now

In your next conversation with Claude, try using a heading and a few bullet points in your request. Something like:

```
## Context
- I'm writing a quarterly update for my team
- Audience is 30 people across three departments
- They already know about the product launch but not the results

## Task
Write a 300-word update that leads with the key metric (42% adoption in the
first month) and ends with next steps.
```

Compare the response to what you'd get from the same request written as a single paragraph. The difference is often noticeable.

---

## Why your instructions work better in markdown

In the previous chapter, we talked about structuring your requests — separating context, task, and format instead of mashing them into one paragraph. Markdown gives you a natural way to do that.

When you add headings and lists to your instructions, two things happen. First, *you* think more clearly about what you're asking, because the structure forces you to organise your thoughts. Second, the AI parses your request more accurately, because each piece of information is visually separated and labelled.

### The difference in practice

**Without markdown:**

> I need you to take these meeting notes and turn them into an email summary for people who weren't at the meeting. It should be concise, focus on decisions and action items, the tone should be neutral and professional, and please include who's responsible for each action item and the deadline.

That's a reasonable request. But the AI has to untangle several different instructions from a single stream.

**With light markdown:**

> ## Task
> Turn the meeting notes below into an email summary for people who weren't at the meeting.
>
> ## Requirements
> - Focus on decisions made and action items
> - Include who's responsible for each action item and the deadline
> - Keep it concise — aim for half the length of the original notes
>
> ## Tone
> Neutral and professional. This is an internal record, not a persuasive piece.
>
> ## Meeting notes
> [paste notes here]

Same information. But now each instruction has a clear label, and the requirements are a scannable list rather than a run-on sentence. The AI is less likely to miss a requirement, and you can more easily check the output against your list.

### You don't always need this

For short, simple requests, markdown is overkill. "Rewrite this paragraph to be more concise" doesn't need headings and bullet points. But as your requests get longer or more detailed — especially when you start working with documents in later chapters — the structure pays for itself.

### Try this now

Take a longer request you've made to Claude in the past. Rewrite it using headings for the major sections and bullet points for lists of requirements. Send both versions (the original and the markdown version) in separate conversations and compare the results.

---

## Getting your existing work into markdown

So markdown is useful for AI work. But your writing doesn't live in markdown — it lives in Word documents, Google Docs, emails, and PDFs. How do you get it into a form that works well with Claude?

The good news: you don't always need to. For many tasks, copying and pasting the text from your document straight into the chat window works fine. Claude is good at understanding pasted text even without formatting marks. But when you want to preserve structure — headings, lists, tables, emphasis — a little more care helps.

### Option 1: Copy and paste (often good enough)

For most text, selecting it in your document and pasting it into a Claude conversation preserves enough meaning to work with. Claude will generally recognise paragraph breaks and make sense of the structure even without explicit markdown formatting.

**When this works well:** prose-heavy documents, emails, notes, and anything where the structure is mostly paragraphs with the occasional list.

**When it falls short:** documents with important tables, multi-level headings that convey hierarchy, or formatting that carries meaning (like tracked changes or coloured highlights).

### Option 2: Attach the file directly

Claude's web and desktop apps let you attach files to a conversation. You can upload Word documents (.docx), PDFs, and plain text files. Claude reads the content and can work with it directly.

This is often the easiest path when you have a finished document and want Claude to edit, summarise, or analyse it. You don't need to convert anything — just attach and ask.

**A note on what comes through:** Claude reads the text content of attachments well, including headings, lists, and tables. It won't see images embedded in the document unless they're described in the text. Complex formatting like columns, text boxes, or track changes may not come through as you'd expect. When in doubt, ask Claude to summarise what it sees in the attached file — that tells you exactly what it's working with.

### Option 3: Ask Claude to convert it for you

If you've pasted text and want a clean markdown version, just ask:

> Here's a section from a Word document I'm working on. Convert it to clean markdown, keeping the heading structure and any lists. Don't change the wording.

Claude is surprisingly good at this. It will recognise heading levels, turn formatted lists into markdown lists, and preserve emphasis. You can then use this markdown version as the basis for further work in the same conversation.

### Option 4: Export from your tool

If you find yourself regularly bringing the same kind of document into Claude, it may be worth knowing your tool's export options:

- **Google Docs:** File > Download > Plain Text (.txt) gives you an unformatted version. File > Download > Web Page (.html) preserves more structure, and Claude reads HTML well.
- **Word:** File > Save As > Plain Text (.txt) works the same way. You can also save as .html for more structure.
- **Notion, Dropbox Paper, and similar tools:** Many modern writing tools have a "Download as Markdown" option. If yours does, use it — it's the cleanest path.

For most people, options 1 and 2 (paste or attach) will cover nearly everything. The other options are there when you need them.

### Try this now

Take a document you've worked on recently — an email draft, a report, a set of meeting notes. Try attaching it to a Claude conversation and asking Claude to summarise what it received. Check whether the key structure (headings, lists, any tables) came through. If something was lost, try pasting the text directly instead and compare.

---

## Getting markdown out to formats people expect

Claude's output is markdown. Your colleagues expect Word documents, Google Docs, or PDFs. This section is about that last step: turning what Claude produces into something you can share without anyone needing to know about markdown.

### The simple path: copy and paste into your editor

For most tasks, this is all you need:

1. Copy Claude's response from the chat window. The app copies the *rendered* text (with formatting), not the raw markdown.
2. Paste it into Google Docs, Word, or your email client.
3. Clean up as needed — adjust fonts, fix spacing, add your organisation's styles.

Bold and italic text, headings, and bullet lists generally survive the paste intact. Tables are hit or miss: they paste well into Google Docs, less reliably into email clients.

### When copy-paste isn't enough

Sometimes you need a cleaner conversion — for a longer document, a report with tables, or something that needs to look polished rather than "good enough."

**Google Docs:** Paste usually works well. If it doesn't, try pasting into a fresh document rather than into the middle of an existing one. Google Docs handles markdown-sourced formatting best when it doesn't have to merge it with existing styles.

**Microsoft Word:** Paste works for basic formatting. For longer documents, you might want to ask Claude to produce the output in a specific structure: "Use Heading 1 for section titles and Heading 2 for subsections." Then when you paste into Word, you can quickly apply Word's built-in heading styles and the document will be properly structured for tables of contents and navigation.

**PDF:** The easiest path is to paste into Google Docs or Word first, polish the formatting there, then export to PDF. There's no good reason to go straight from markdown to PDF for most non-technical workflows.

**Email:** Paste Claude's rendered output directly into your email compose window. Most email clients (Gmail, Outlook) will preserve bold, italic, and lists. If formatting looks wrong, try pasting into a Google Doc first, then copying from there into your email — the intermediate step often cleans things up.

### A tip for longer documents

If you're producing something substantial — a report, a proposal, a multi-page document — consider asking Claude to produce it in sections rather than all at once. This gives you natural points to review and redirect, and it's easier to paste section by section into a formatted document than to wrestle with one enormous block of text.

### Try this now

Ask Claude to produce a short structured document — a project brief, a summary, or a set of recommendations with headings and bullet points. Copy the response and paste it into whatever tool you normally use for final documents (Google Docs, Word, email). Notice what formatting survives and what you need to touch up. That tells you what you can rely on and where you'll need to adjust.

---

## What markdown can't do (and when that's fine)

Markdown is good at structure: headings, lists, tables, emphasis. It's not a layout tool, and it doesn't pretend to be. Here's what it won't do for you:

**Precise page layout.** Columns, text wrapping around images, specific margins and spacing — that's the domain of Word, Google Docs, InDesign, or whatever you use for final production. Markdown doesn't have opinions about where things go on a page.

**Embedded images.** You can reference images in markdown, but in the context of AI chat, there's no way for Claude to include images in its text output. If your document needs visuals, you'll add them in your final tool after the text is done.

**Branded styling.** Fonts, colours, your organisation's header — markdown carries none of this. It carries *structure*, which you then dress up with styling in your final tool.

**Complex tables.** Markdown tables work for simple grids: a few columns, short cell content, no merged cells. For anything more complex, you're better off having Claude describe the data and building the table in a spreadsheet or word processor.

### When this doesn't matter

For working with AI, these limitations rarely get in the way. You're using markdown as a *working format* — the space between your initial ideas and the final polished document. It doesn't need to look finished; it needs to carry your content and structure accurately enough to hand off.

Think of it like a wireframe for a website. Nobody ships the wireframe. But it's a fast, clear way to work out what goes where before you invest time in the final design. Markdown plays the same role in your writing workflow: get the content and structure right with the AI, then make it look right in your usual tools.

### The round trip in practice

Here's how the pieces fit together in a typical workflow:

1. **Start with your content** — in whatever format it's in (a document, notes, your head).
2. **Work with the AI in markdown** — paste your text or attach your file, use headings and lists in your requests, iterate on the content and structure.
3. **Move the result to your final tool** — paste into Google Docs or Word, apply styling and branding, add images and layout.
4. **Share in the format your audience expects** — export to PDF, send the Doc, or whatever fits your workflow.

The markdown step doesn't add work. It *replaces* the part where you'd otherwise be manually copying and reformatting between the chat window and your document, with less control over the result.

---

## What's next

If you're comfortable reading and writing a little markdown and you know how to move text back and forth between Claude and your documents, you have everything you need for the next step: working with files.

Up until now, everything has happened inside a chat window — you type, the AI responds, you iterate. That works well for shorter tasks. But once your work involves longer documents, multiple files, or recurring workflows, it helps to move beyond chat and start giving the AI documents to work with directly.

That's what the next section covers: [File-based workflows](03-file-based-workflows.md).
