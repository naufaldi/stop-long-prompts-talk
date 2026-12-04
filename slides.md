---
theme: default
title: "Stop Writing Long Prompts: Build Skills You Can Reuse"
info: |
  Communi-con Tech Talk by Naufaldi Rafif Satriya (Aldi). 4 Dec 2026.
author: Naufaldi Rafif Satriya
colorSchema: light
aspectRatio: 16/9
canvasWidth: 980
highlighter: shiki
lineNumbers: false
mdc: true
transition: slide-left
fonts:
  sans: Inter
  mono: JetBrains Mono
  weights: '400,500,600,700,800'
  provider: google
drawings:
  persist: false
layout: default
---

<div class="title-wrap">
  <span class="eyebrow">Communi-con Tech Talk</span>
  <p class="t">Stop Writing Long Prompts.<br/><span class="accent">Build Skills You Can Reuse.</span></p>
  <p class="sub">Berhenti Nulis Prompt Panjang: Bikin Skill yang Bisa Dipakai Ulang</p>
  <div class="bar" style="margin:1.4rem auto 0"></div>
  <p class="who"><b>Naufaldi Rafif Satriya</b> (Aldi)<br/><span class="muted" style="font-size:1rem">Senior Software Engineer, PT Sukanda Djaya (Diamond Cold Storage)</span></p>
</div>

<div class="title-foot"><span>Knowledge Talk & Communi-con · Danantara Indonesia · PLN Icon Plus</span><span>Fri, 4 Dec 2026 · 15:00 WIB · Online</span></div>

<!--
Hi everyone, thanks for joining.
I'm Aldi.
This session is short and practical.
We'll talk about the long prompt you keep pasting.
And how to turn it into a skill your AI agent can load by itself.
-->

---

<span class="eyebrow">Be honest</span>

# You've pasted this prompt before.<br/><span class="accent">Probably more than once today.</span>

<div class="wall">
You are a senior writer. Write in my voice. My voice is short and direct. Use short lines. Do not use em dashes. Do not use hashtags. Do not use words like unlock or game-changer. Use "I" and "you". Keep paragraphs short. Each paragraph has one job. Start every bullet with a capital letter. Never use label: value bullets. Do not invent facts. Do not invent my experience. If I give you a draft, keep my claim and my order. Make the smallest change. If it's a reply, keep it short. If it's a post, 100 to 250 words. Put references at the end, only one link. Mix Indonesian and English naturally. Keep tech terms in English. Do not add jokes I did not write. Check the length before you answer. Check if it still sounds like me. Oh and also, remember last time I said no colon setups. And... wait, did I already say no em dashes? You are a senior writer. Write in my voice. My voice is short and direct. Use short lines. Do not use em dashes. Do not use hashtags. Do not use words like unlock or game-changer. Use "I" and "you". Keep paragraphs short. Each paragraph has one job. Start every bullet with a capital letter...
</div>

<!--
Raise your hand if this looks familiar.
New chat, paste the same wall of rules.
Then you remember one more rule.
Then another one.
I did this a lot, especially for writing.
So today I want to show what I do now.
-->

---

<span class="eyebrow">Quick intro</span>

# Hi, I'm Aldi

<div style="margin-top:1.2rem">

- Senior Software Engineer at PT Sukanda Djaya (Diamond Cold Storage)
- I build AI tools for my own work and for teams
- I've done 100+ 1:1 mentoring sessions with engineers
- On X I'm <span class="accent"><b>@naufaldi</b></span>

</div>

<!--
Quick intro.
I'm a senior software engineer at Sukanda Djaya.
I build AI tools, for my daily work and for teams.
I also mentor engineers, more than a hundred 1 on 1 sessions so far.
Everything in this talk comes from my own setup.
-->

---

<span class="eyebrow">The pain</span>

# Long prompts break quietly

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.2rem;margin-top:1.4rem">
<div class="card cold"><h3>Copy-paste drift</h3><p style="font-size:1.05rem">Every copy is a bit different. Which one is the real one?</p></div>
<div class="card cold"><h3>Forgotten rules</h3><p style="font-size:1.05rem">You skip one line in a hurry. The output changes.</p></div>
<div class="card cold"><h3>Inconsistent output</h3><p style="font-size:1.05rem">Same task, different result in every chat.</p></div>
<div class="card cold"><h3>Hard to share</h3><p style="font-size:1.05rem">It lives in your notes app. Your team can't use it.</p></div>
</div>

<!--
Long prompts don't fail loudly.
They drift.
You edit one copy and forget the other.
You skip a rule because you're in a hurry.
The output changes and you don't know why.
And your teammate can't use it, because it lives in your notes.
-->

---

<span class="eyebrow">Why we need something better</span>

# The rules live in your head.<br/><span class="accent">The agent forgets them every chat.</span>

<div style="margin-top:1.4rem">

- Every new chat starts from zero
- You become the one who remembers all the rules
- Fixing a rule means fixing every copy you have
- What we need is one file the agent can find and load by itself

</div>

<!--
So the real problem is where the rules live.
Right now they live in my head and in my notes.
Every new chat starts from zero.
I have to remember everything, every time.
What I want is one file.
The agent finds it and loads it when the task fits.
That file is a skill.
-->

---

<span class="eyebrow">Meet skills</span>

# A skill is a named instruction file

<div class="flow">
  <div class="node">SKILL.md</div><div class="arrow">=</div>
  <div class="node hot">Name</div><div class="arrow">+</div>
  <div class="node hot">When to use</div><div class="arrow">+</div>
  <div class="node">Steps & rules</div><div class="arrow">+</div>
  <div class="node">References</div>
</div>

<div style="margin-top:1.8rem">

- You write it once, in a file
- The agent reads the short description first
- It loads the full file only when the task fits
- Works in agent tools that support skills, like Cursor, Claude Code and Codex

</div>

<!--
So what is a skill?
It's a markdown file, usually called SKILL.md.
It has a name.
A description that says when to use it.
Then the steps and the rules.
The agent reads the description first.
Only when the task fits, it opens the whole file.
-->

---

<span class="eyebrow">Anatomy</span>

# What's inside a SKILL.md

<div style="display:grid;grid-template-columns:1.5fr 1fr;gap:1.4rem;align-items:start">

```markdown
---
name: naufaldi-writing-voice
description: >-
  Use for any writing-related request that creates,
  rewrites, enhances, corrects, or responds to text
  in Naufaldi's voice. Do not use it to invent his
  opinion, personal experience, or factual certainty.
---
# Naufaldi Writing Voice

## Authorship Contract
- Make the smallest change that solves the request.
- Do not invent experience, evidence, or a new thesis.

## Reference Routing
- Read references/voice-corpus.md before drafting
  any social post, reply, article or email.
```

<div>

- <span class="tag">name</span> what it's called
- <span class="tag">description</span> when the agent should load it
- <span class="tag">body</span> the rules and steps
- <span class="tag">references</span> extra files, opened only when needed

<p class="muted" style="font-size:.9rem">Trimmed from my real skill.</p>
</div>
</div>

<!--
This one is trimmed from a skill I use every day.
On top, the frontmatter, name and description.
The description is the most important part. I'll come back to it.
Below that, the rules.
At the end it points to a reference file.
The agent only opens that file when it needs it.
-->

---

<span class="eyebrow">Side by side</span>

# Prompt vs skill

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.6rem;margin-top:1.2rem">
<div class="card cold quiet">
<h3>Long prompt</h3>

- Pasted in every chat
- Lives in your notes
- Changes with every copy
- Always eats context
- Only you know it exists

</div>
<div class="card hot">
<h3 class="accent">Skill</h3>

- Written once, in a file
- Lives with your project or tools
- One version you keep updating
- Loaded only when the task fits
- Your team can use it too

</div>
</div>

<!--
Here's the difference.
A prompt is something you carry around.
A skill is something you keep in one place.
One version.
You fix it once and every chat gets the fix.
-->

---

<span class="eyebrow">How to</span>

# Turn a prompt into a skill

<ol style="font-size:1.25rem;margin-top:1rem">
<li v-click><b>Notice the repeat.</b> <span class="muted">Pasted it a few times? That's your candidate.</span></li>
<li v-click><b>Pull out the stable rules.</b> <span class="muted">Keep what never changes. Drop the one-off parts.</span></li>
<li v-click><b>Write the description.</b> <span class="muted">When should the agent load this, and when shouldn't it?</span></li>
<li v-click><b>Add examples and references.</b> <span class="muted">Show good output. Move long material to separate files.</span></li>
<li v-click><b>Fix it after every miss.</b> <span class="muted">Each bad output becomes a new rule in the file.</span></li>
</ol>

<!--
This is how I do it.
First, notice the repeat. If you paste it a few times, that's the signal.
Second, pull out the rules that never change.
Third, write the description. When to use it, and when not to.
Fourth, add examples. Long stuff goes into reference files.
Fifth is the real work.
Every time the output is wrong, I fix the skill file itself.
-->

---

<span class="eyebrow">The trigger</span>

# Good description = good trigger

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.4rem;margin-top:1rem">
<div>
<p class="muted" style="font-weight:700">✗ Vague</p>

```yaml
name: writing
description: Helps with writing.
```

</div>
<div>
<p class="accent" style="font-weight:700">✓ Clear</p>

```yaml
name: naufaldi-writing-voice
description: Use for any writing request that
  creates, rewrites, or corrects text in
  Naufaldi's voice. Do not use it to invent
  his opinion or experience.
```

</div>
</div>

<p style="margin-top:1.2rem">The agent picks a skill from the description alone.<br/>Say <b>when</b> to use it. Say <b>when not</b> to.</p>

<!--
The agent picks a skill by reading the description.
It doesn't read the whole file first.
So "helps with writing" is useless.
It fires on everything, or on nothing.
Say when to use it.
And say when not to.
-->

---

<span class="eyebrow">Keep it small</span>

# One skill, one job

<div style="display:grid;grid-template-columns:1fr 1.1fr;gap:2rem;margin-top:1rem;align-items:center">
<div>

- One clear job per skill
- Keep the main file short
- Long material goes in reference files
- The agent opens a reference only when a step needs it

</div>

```text
naufaldi-writing-voice/
├── SKILL.md            ← always read first
└── references/
    ├── voice-corpus.md       ← before drafting
    ├── craft-influences.md   ← longer essays only
    └── eval-fixtures.md      ← when testing
```

</div>

<p class="muted" style="margin-top:1rem">This is called progressive disclosure. Load more only when you need more.</p>

<!--
Keep each skill small.
One job.
The main file stays short, the heavy stuff goes into references.
Look at this folder.
Each reference has a clear moment when it gets read.
Less wasted context, better focus.
-->

---

<span class="eyebrow">My experience · 1 of 3</span>

# My writing skill

<div class="flow" style="margin-top:1rem">
  <div class="node">"Write like me"<br/><span style="font-weight:400;font-size:.85rem">long prompt, pasted every time</span></div>
  <div class="arrow">→</div>
  <div class="node hot">SKILL.md<br/><span style="font-weight:400;font-size:.85rem">rules, length table, final checklist</span></div>
  <div class="arrow">→</div>
  <div class="node">references/<br/><span style="font-weight:400;font-size:.85rem">voice profile from my own writing</span></div>
</div>

<div style="margin-top:1.4rem">

- The voice profile is built from my X posts, blog articles, LinkedIn and email
- The contract is simple. <span class="hl">Naufaldi writes, AI helps him write</span>
- It never invents my experience or my opinion
- It runs a checklist before answering, like "would Naufaldi still feel that he wrote it?"

</div>

<!--
First example, my writing skill.
I used to paste a long "write like me" prompt.
Now it's a skill.
The voice profile comes from my own X posts, blog, LinkedIn and email.
The contract is simple. I write, AI helps me write.
And before it answers, it checks one question.
Would I still feel that I wrote it?
-->

---

<span class="eyebrow">My experience · 2 of 3</span>

# My motion skills

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.4rem;margin-top:1rem">
<div class="card cold">
<h3>motion-rules</h3>
<p style="font-size:1rem">My full rule set for code-rendered motion videos. Loaded before planning, building or reviewing any video.</p>
<p style="font-size:.95rem" class="muted">"Start every video from scratch; never patch an old version."</p>
</div>
<div class="card hot">
<h3 class="accent">motion-engineering-studio</h3>
<p style="font-size:1rem">The pipeline around the video. Brief, style guide, preflight checks, contact sheet and review.</p>
<p style="font-size:.95rem;font-family:'JetBrains Mono',monospace">PROMPT → CLIP (avoid)<br/>BRIEF → SYSTEM → FILM → REVIEW → BETTER SYSTEM</p>
</div>
</div>

<p style="margin-top:1.2rem">One skill holds the rules. One holds the process.</p>

<!--
Second example, motion videos.
I split it into two skills.
motion-rules is my rule set for code-rendered videos.
Things like, start every video from scratch, never patch an old version.
motion-engineering-studio is the process around it.
Brief, style guide, checks, review.
Its idea is simple.
Avoid prompt to clip.
Build a system, make the film, review it, improve the system.
-->

---

<span class="eyebrow">My experience · 3 of 3</span>

# Faldi mode, my engineering entry point

<div style="display:grid;grid-template-columns:1.1fr 1fr;gap:1.6rem;margin-top:.8rem;align-items:start">
<div>

- One skill I call with `$faldi-mode`
- It sizes the change first, S, M or L
- Then it loads only the skill that step needs
- It routes to my other faldi skills, like faldi-verify and faldi-recall

</div>

| Level | Plan | Verify |
|---|---|---|
| **S** | No plan, one line | Affected tests |
| **M** | Short plan | faldi-verify |
| **L** | Full plan | faldi-verify + separate verifier |

</div>

<p style="margin-top:1.2rem">One rule I like the most. <span class="hl">Evidence before claims.</span> No "done" for a check it didn't see run.</p>

<!--
Third example, I call it faldi mode.
It's my entry point for engineering tasks.
First it sizes the change. Small, medium or large.
Small, no plan, just run the tests.
Large, full plan and a separate verifier.
Then it loads only the skill that step needs.
And my favorite rule.
Evidence before claims.
It can't say done for a check it didn't see run.
-->

---

<span class="eyebrow">Where they live</span>

# All my skills sit in one repo

<div style="display:grid;grid-template-columns:1fr 1.1fr;gap:2rem;margin-top:1rem;align-items:center">

```text
ai-config/
├── AGENTS.md
├── skills/
│   ├── faldi-mode/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── motion-rules/
│   ├── naufaldi-writing-voice/
│   └── ... 
├── claude/   codex/   cursor/
├── gemini/   opencode/
└── manifests/
```

<div>

- One folder per skill, `skills/<name>/SKILL.md`
- Config snapshots for each agent tool I use
- This repo is the source of truth for my PC and MacBook copies
- My own backup repo, <b>naufaldi/ai-config</b>

</div>
</div>

<!--
Where do all these live?
One repo, I call it ai-config.
Every skill gets its own folder with a SKILL.md.
Next to it, config snapshots for each tool I use.
Claude, Codex, Cursor, Gemini, OpenCode.
This repo is the source of truth for my laptop copies.
So when I fix a skill, I fix it once.
-->

---

<span class="eyebrow">Watch out</span>

# Mistakes I made

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.2rem;margin-top:1.4rem">
<div class="card cold"><h3>Too broad</h3><p style="font-size:1.05rem">One skill for everything I do. Split it.</p></div>
<div class="card cold"><h3>Vague trigger</h3><p style="font-size:1.05rem">The agent never loads it, or loads it everywhere.</p></div>
<div class="card cold"><h3>No examples</h3><p style="font-size:1.05rem">Rules alone leave room for guessing. Show one good output.</p></div>
<div class="card cold"><h3>Never updated</h3><p style="font-size:1.05rem">A skill is a living file. Fix it after every miss.</p></div>
</div>

<!--
These are mistakes I made myself.
Too broad, one giant skill that tries to do everything.
Vague trigger, so it never loads.
No examples, so the agent guesses.
And the big one.
Writing it once and never touching it again.
-->

---

<span class="eyebrow">Your homework</span>

# Pick one prompt you repeat this week

<div style="display:grid;grid-template-columns:1.3fr 1fr;gap:1.6rem;align-items:start">

```markdown
---
name: my-first-skill
description: Use when <the task>. Do not use
  when <the case it shouldn't cover>.
---
# My First Skill

## Steps
1. ...
2. ...

## Rules
- ...

## Example of good output
...
```

<div>

- Copy your longest repeated prompt
- Keep only the rules that never change
- Write the description first
- Use it for a week and fix it every time it misses

</div>
</div>

<!--
Here's your homework.
Pick one prompt you pasted more than once this week.
Use this template.
Write the description first, it's the hardest part.
Then use it for a week.
Fix it every time it misses.
-->

---

<span class="eyebrow">If you remember three things</span>

<div style="margin-top:2rem">
<p class="big" style="font-size:2.6rem !important">Pasted it twice? <span class="accent">Make it a skill.</span></p>
<p class="big" style="font-size:2.6rem !important;margin-top:1rem">The description is <span class="accent">the trigger.</span></p>
<p class="big" style="font-size:2.6rem !important;margin-top:1rem">Every miss is <span class="accent">a new rule.</span></p>
</div>

<!--
Three things to remember.
If you pasted it twice, make it a skill.
The description decides when it loads.
And every miss becomes a new rule in the file.
-->

---

<div class="title-wrap">
  <span class="eyebrow">Thank you</span>
  <p class="t" style="font-size:5rem">Q&A</p>
  <div class="bar" style="margin:1.2rem auto"></div>
  <p style="font-size:1.4rem">Find me on X <span class="accent"><b>@naufaldi</b></span></p>
  <p class="muted">Naufaldi Rafif Satriya · Senior Software Engineer, PT Sukanda Djaya</p>
</div>

<!--
That's it from me.
Thank you.
Happy to take questions.
And feel free to find me on X, @naufaldi.
-->
