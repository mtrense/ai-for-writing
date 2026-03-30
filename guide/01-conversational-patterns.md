# Conversational patterns

Getting better results from a standard chat interface — no special tools required.

Everything in this chapter works in Claude's web, desktop, or mobile app. You don't need to install anything, create any files, or learn any new software. Just open a conversation and try things out.

---

## Start with what you actually need

The most common reason for a disappointing AI response isn't a bad AI — it's a vague request. Before you type anything, spend thirty seconds getting clear on three things:

1. **What do you want?** Not "help with an email" but "a draft reply to a client who's unhappy about a delayed project."
2. **Who is it for?** The tone and detail level change depending on the audience.
3. **What does "good enough" look like?** A rough starting point you'll heavily edit? A near-final draft? Bullet points you'll turn into prose yourself?

You don't need to write all of this out formally. Just having it in your head changes what you type.

### Not all context helps equally

It's tempting to dump everything you know into a request — the more information the better, right? Not quite. Context that's relevant to the task helps the AI focus. Context that isn't relevant creates noise that can actually pull the response off track.

**Relevant context** helps the AI make the right choices. It answers questions the AI would need to ask if it could: Who's the audience? What's the goal? What constraints matter? Why does this task exist?

**Irrelevant context** is background that doesn't change what the AI should produce. The full history of a project when you only need a summary of last week. The org chart when you're asking for a subject line. Three paragraphs about why you're stressed about the deadline when the task is just to draft an agenda.

A useful test: for each piece of context you're about to include, ask yourself *"Would the output change if the AI didn't know this?"* If the answer is no, leave it out. You'll get a more focused response, and you won't bury the details that actually matter.

This doesn't mean you should be stingy with information. When in doubt, include it — an AI can usually handle a little extra context better than a critical gap. But if you're pasting in an entire document and asking for one specific thing, tell the AI which parts to focus on.

### Before and after

**Vague request:**

> Write me an email about the project delay.

You'll get something generic — probably apologetic, probably too long, probably not in your voice.

**Clearer request:**

> Write a short email to a long-standing client letting them know their website redesign will be delivered two weeks late. The delay is because their team took three weeks to send us the brand assets we needed. Tone should be professional but not apologetic — this wasn't our fault, but I don't want to be confrontational either. Keep it under 150 words.

Same task. Much better starting point.

### Try this now

Think of something you'd normally ask an AI to help with. Before you type, answer the three questions above — even if just in your head. Then write your request. Notice how much more specific it comes out.

---

## Give the AI a role

When you tell the AI who it should be, you're not playing pretend. You're setting expectations for what kind of knowledge and judgement to bring to the task.

Compare these two requests:

> Summarise this report for me.

> You're a communications director who needs to brief a CEO who has five minutes between meetings. Summarise this report — focus on what's changed since last quarter and what needs a decision.

The second version doesn't just get a better summary. It gets a summary shaped by a specific perspective: someone who knows what executives care about, what they'll skip, and what needs to be flagged.

### Roles that work well for common tasks

| What you're doing | Try this role |
|---|---|
| Editing a draft | "You're an experienced editor at a general-interest magazine" |
| Simplifying technical content | "You're a science journalist who explains complex topics to a lay audience" |
| Stress-testing an argument | "You're a skeptical board member who's heard too many optimistic pitches" |
| Writing internal comms | "You're a communications manager at a mid-sized company" |
| Brainstorming | "You're a creative director leading an ideation session" |
| Checking for gaps in a plan | "You're a project manager doing a pre-mortem — what could go wrong?" |

You don't need to use these exact phrasings. The point is to give the AI a perspective that matches the kind of thinking you need.

### When roles don't help

Roles work best when the task benefits from a specific perspective or expertise. For straightforward factual questions ("What's the capital of Portugal?") or simple formatting tasks ("Put this list in alphabetical order"), a role just adds unnecessary words.

### Try this now

Take a task you've done recently with an AI — editing, summarising, brainstorming, whatever. Try it again with a role that matches the kind of judgement you want. Compare the two results.

---

## Structure your request

You don't need a template or a formula. You just need the habit of separating different kinds of information instead of mashing them into one paragraph.

Most good requests have some combination of:

- **Context** — what the AI needs to know to do the job (background, audience, constraints)
- **Task** — what you actually want it to produce
- **Format** — what the output should look like (length, structure, tone)

You can put these in any order. You can skip ones that aren't relevant. The point isn't to fill in a form — it's to notice when you're leaving out information the AI would need to do good work.

### A real example

Say you need to turn interview notes into a blog post.

**Everything in one breath:**

> I interviewed our CTO about the new product and I need a blog post that's engaging and about 800 words and should be accessible to non-technical readers and mention the launch date of April 15th.

**Separated out:**

> **Context:** I interviewed our CTO about our new analytics product. The interview notes are below. The post will go on our company blog — readers are a mix of existing customers and prospective buyers, mostly non-technical.
>
> **Task:** Write an 800-word blog post based on these notes. Lead with the problem the product solves, not the features. Mention the April 15th launch date but don't make the whole post a sales pitch.
>
> **Tone:** Conversational and clear. Think "smart friend explains something interesting" not "press release."
>
> [Interview notes here]

Both requests contain roughly the same information. The second one is easier for the AI to follow because each piece of information has a clear purpose.

### Don't over-engineer it

This isn't about writing the perfect prompt. It's about catching the moments where you're asking for something and forgetting to mention who it's for, or what tone you want, or how long it should be. Those missing details are where the AI starts guessing — and its guesses might not match yours.

### Try this now

Look at the last few requests you've made to an AI. For any that didn't land on the first try, ask yourself: was there context, task, or format information that you had in your head but didn't include? Try rewriting one with the missing pieces included.

---

## Show, don't just describe

Sometimes the fastest way to get what you want is to show the AI an example.

This is especially useful for tone, style, and format — things that are hard to describe in words but obvious when you see them. Instead of saying "write in a warm but professional tone," you can paste a paragraph that *has* that tone and say "match this style."

### Example: matching a voice

**Without an example:**

> Write a welcome email for new newsletter subscribers. Tone should be friendly, a bit informal, and knowledgeable but not preachy.

That might work. But "friendly" and "a bit informal" mean different things to different people (and different AIs on different days).

**With an example:**

> Write a welcome email for new newsletter subscribers. Here's a paragraph from a recent issue so you can match the voice:
>
> *"We've been thinking about how teams actually make decisions — not the org-chart version, but what really happens in practice. Turns out most of the interesting stuff happens in the fifteen minutes after the meeting ends. More on that below."*
>
> Match that style — conversational, a bit wry, treats the reader as smart. The welcome email should be 3-4 short paragraphs.

The example does more work than any amount of adjectives.

### What you can show examples of

- **Tone and voice** — paste a paragraph that sounds right
- **Format and structure** — show a sample bullet list, table, or outline in the shape you want
- **Level of detail** — show a summary at the right depth so the AI calibrates

### Try this now

Pick a piece of your own writing that you think represents your voice well — an email, a Slack message, a paragraph from a report. Ask the AI to write something new in that same voice, using your sample as the reference. See how close it gets.

---

## Iterate — but don't just try again

The first response is rarely the final one. That's fine — it's not supposed to be. The real skill isn't writing the perfect first request. It's knowing how to steer from "close" to "right."

But here's the thing most people miss: **conversations with an AI get worse over time, not better.** Every message adds to the context the AI is working with. If early messages contain confused directions, bad assumptions, or vague requests, those don't disappear — they keep influencing everything that follows. More turns doesn't mean more refinement. It can mean more drift.

So when a response isn't what you wanted, resist two common instincts:

1. **Don't just say "try again."** You'll get a minor variation of the same thing, because nothing has changed about what the AI thinks you want.
2. **Don't start over from scratch either** — at least not yet. The conversation has useful context in it. The trick is to figure out *where it went wrong* and fix that specific thing.

### Before your next message, pause and diagnose

When the AI gives you something that misses the mark, take a moment to figure out *why*. The problem is almost always in one of three places:

**The AI misunderstood your intent.** It took your words literally when you meant something different, or it filled in a gap in your request with the wrong assumption.

> I asked for "a summary" but what I actually need is talking points for a meeting, not a written summary. Let me clarify: I need 5 bullet points I can speak to out loud, not a paragraph I'd put in a document.

**The direction was right but the execution was off.** The AI understood what you wanted but got the tone, level of detail, or structure wrong.

> The content here is what I need, but the tone is too formal. Rewrite it like you're explaining this to a colleague over coffee, not presenting to a board.

**Your original request was missing something.** You forgot a constraint, or you didn't realise it mattered until you saw the result.

> This is good, but I forgot to mention: the audience has no technical background. Remove the jargon or explain it in plain language.

### What good follow-ups have in common

They all name what's working so the AI keeps it, and they explain *why* something isn't working so the AI can fix the root cause rather than guess.

**Point to the part that works:**

> The second and third paragraphs are exactly right. Rewrite the opening to match their tone — right now it reads like a press release.

**Name the gap, not just the symptom:**

> This is fine but predictable. The problem is that it opens with a definition, which is what every article on this topic does. Give me a version that opens with a surprising statistic or a counterintuitive claim instead.

**Acknowledge when you're changing the brief:**

> I know I said keep it short, but the section on pricing needs more detail — it's okay if that section runs a bit longer.

### What doesn't work

- **"Make it better"** — better how? The AI will guess, and it might guess wrong.
- **"Try again"** — without saying what to change, you'll get the same thing with slightly different words.
- **Repeating your original request, louder** — if the AI misunderstood you the first time, saying the same thing again won't help. You need to say it *differently*, with more specifics or a concrete example of what you're looking for.

### How many rounds is normal?

For simple tasks (rewriting a paragraph, generating a list), one or two follow-ups is typical. For more complex work (drafting a full document, developing an argument), three to five rounds is normal and expected.

If you're past five rounds and still not happy, stop iterating. Something more fundamental needs to change. Either your initial brief is unclear (go back and rewrite it), the conversation has accumulated too much confusion (start a new one with a cleaner request), or the task might not be a good fit for AI assistance.

### Try this now

Ask the AI to draft something for you — anything you'd normally write. When the first version comes back, don't start over. Instead, give it two specific pieces of feedback and see how the second version compares.

---

## When to start a new conversation

Every conversation with an AI has a kind of memory that lasts for that session. The AI remembers what you've discussed, what you've asked for, and — importantly — any mistakes or corrections you've made along the way.

This is useful: it means you can build on previous responses without re-explaining everything. But it also means that a conversation can accumulate confusion. If you spent the first ten messages going down a wrong path, those wrong-path messages are still influencing what the AI produces, even after you've corrected course.

### Signs it's time to start fresh

- **The AI keeps repeating a mistake you've already corrected.** The earlier context may be pulling it back.
- **You've changed your mind about what you want.** If the goal has shifted significantly, it's faster to start over with a clear brief than to redirect a long conversation.
- **The responses are getting vague or generic.** Very long conversations can lose focus.
- **You're about to start a different task.** Even though it's tempting to keep going in the same window, a clean conversation means the AI isn't carrying assumptions from your previous task.

### How to carry forward what worked

When you start a new conversation, you don't have to start from zero. Copy and paste the key pieces from your previous session:

- **The best version of your instructions** — if you refined your request over several messages, grab the final, clearest version.
- **The output you liked** — if the AI produced something good that you want to build on, paste it in as a starting point.
- **The role or constraints that worked** — "You're a communications director writing for a CEO audience" is worth repeating if it shaped good results.

Think of it like starting a new document: you're not erasing your work, you're giving yourself a clean workspace with the good parts carried over.

### Try this now

Look at your next AI conversation. When it starts to feel like you're fighting the context rather than building on it, try starting a new conversation with just the best parts carried over. Compare how the fresh-start responses feel versus the late-conversation ones.

---

## When to put the AI down

AI tools are genuinely useful for a lot of writing and thinking tasks. But they're not good at everything, and using them for the wrong task can cost you more time than it saves — or worse, produce something that looks right but isn't.

Here's an honest assessment of where current AI tools struggle:

### Tasks where you should be cautious

**Anything requiring precise factual accuracy.** AI can sound confident while being wrong. If your work depends on specific facts — statistics, legal references, historical dates, technical specifications — verify everything the AI produces. It's a drafting partner, not a research assistant.

**Sensitive or high-stakes communications.** A condolence note to a colleague. A response to a legal threat. Feedback that could affect someone's career. These require human judgement that accounts for relationships, history, and nuance that the AI simply doesn't have. You can use AI to help you think through what to say, but the final words should be yours.

**Tasks where your voice is the point.** An opinion column, a personal essay, a heartfelt thank-you note. If the reader is specifically interested in *your* perspective and *your* way of saying things, AI-generated text will feel hollow — even if it's well-crafted.

**Anything that requires current or local knowledge.** AI training data has a cutoff date, and the AI doesn't know what happened at your company last week, what your team's inside jokes are, or what your client said in yesterday's meeting. The less the AI knows about your specific context, the more you'll need to either provide that context yourself or verify the results carefully.

### A quick gut check

Before handing a task to an AI, ask yourself:

- **If this contained a subtle error, would I catch it?** If you're not confident you'd spot a mistake in the AI's output, you probably shouldn't be delegating this task to AI.
- **Am I using AI because it's the best tool, or because I'm avoiding the work?** Some tasks are hard because they require your thinking, not just your time. AI can't do that thinking for you.
- **Would I be comfortable if someone knew I used AI for this?** If the answer is no, that's worth paying attention to.

None of this means you should avoid AI for important work. It means you should match the level of review to the level of stakes. A first draft of a blog post needs a light check. A communication that could affect a business relationship needs a careful one.

### Try this now

Think about the last three or four times you used an AI tool. For each one, ask: was this a good use of AI, or would I have been better off doing it myself? The goal isn't to feel guilty — it's to calibrate your instincts about where AI helps most in your specific work.

---

## What's next

If conversational patterns are getting you good results and that's all you need, stop here. Seriously. More technique isn't always better — the best workflow is the one that works for your actual tasks.

But if you've noticed that you keep pasting the same instructions into new conversations, that you're doing a lot of manual copying between your documents and the chat window, or that you wish the AI could just work directly with your files — that's your cue to look at the next section: [Markdown — the shared language](02-markdown.md).

Markdown is the format that bridges the gap between how you write and how AI tools work. Learning a little of it makes everything that follows easier.
