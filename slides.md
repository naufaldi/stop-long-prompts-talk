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

<div class="cover-band"></div>

<span class="eyebrow">Communi-con Tech Talk · 4 Dec 2026 · 15:00 WIB · Online</span>

<p class="big" style="max-width:44rem;margin-top:.4rem">Stop Writing Long Prompts.<br/><span class="accent">Build Skills You Can Reuse.</span></p>

<p class="muted" style="font-size:1.15rem;margin-top:.6rem"><i>Berhenti Nulis Prompt Panjang: Bikin Skill yang Bisa Dipakai Ulang</i></p>

<div class="bar"></div>

<p style="font-size:1.1rem;margin:0"><b>Naufaldi Rafif Satriya</b> (Aldi)</p>
<p class="muted" style="font-size:1rem;margin:0">Senior Software Engineer, PT Sukanda Djaya (Diamond Cold Storage)</p>
<p class="muted" style="font-size:.9rem;margin-top:.8rem">Knowledge Talk & Communi-con · Danantara Indonesia · PLN Icon Plus</p>

<!--
Hi everyone, thanks for staying.
I'm Aldi.
Today is short and practical.
How to stop typing the same long prompt again and again.
And turn it into a skill your AI agent can reuse.
-->

---

<span class="eyebrow">Be honest</span>

# You've typed this prompt before.<br/><span class="accent">Probably 20 times.</span>

<div class="wall">
You are a senior writer. Write in my voice. My voice is short and direct. Use short lines. Do not use em dashes. Do not use hashtags. Do not use words like unlock or game-changer. Use "I" and "you". Keep paragraphs short. Each paragraph has one job. Start every bullet with a capital letter. Never use label: value bullets. Do not invent facts. Do not invent my experience. If I give you a draft, keep my claim and my order. Make the smallest change. If it's a reply, keep it short. If it's a post, 100 to 250 words. Put references at the end, only one link. Mix Indonesian and English naturally. Keep tech terms in English. Do not add jokes I did not write. Check the length before you answer. Check if it still sounds like me. Oh and also, remember last time I said no colon setups. And no "not X but Y" lines. And... wait, did I already say no em dashes? You are a senior writer. Write in my voice. My voice is short and direct. Use short lines. Do not use em dashes. Do not use hashtags. Do not use words like unlock or game-changer. Use "I" and "you". Keep paragraphs short. Each paragraph has one job. Start every bullet with a capital letter...
</div>

<!--
Raise your hand if this looks familiar.
You open a new chat.
You paste the same wall of rules.
Then you remember one more rule. And another.
I did this a lot.
Today I want to show what I do now instead.
-->

---

<span class="eyebrow">Who's talking</span>

# Hi, I'm Aldi

<div style="display:grid;grid-template-columns:1.2fr 1fr;gap:2rem;margin-top:1.2rem">
<div>

- Senior Software Engineer at PT Sukanda Djaya (Diamond Cold Storage)
- I build AI tools for my own work and for teams
- 100+ 1:1 mentoring sessions with engineers
- Find me on X as <span class="accent"><b>@naufaldi</b></span>

</div>
<div class="card hot">
<h3 class="accent">Why this talk</h3>
<p style="font-size:1.05rem">I got tired of re-explaining the same rules to AI every day.</p>
<p style="font-size:1.05rem">Skills fixed most of that for me.</p>
</div>
</div>

<!--
Quick intro.
I'm a senior software engineer at Sukanda Djaya.
I build AI tools, for my daily work and for teams.
I also mentor engineers, more than a hundred 1 on 1 sessions so far.
This talk comes from my own daily workflow.
-->

---

<span class="eyebrow">The problem</span>

# Long prompts break in quiet ways

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.2rem;margin-top:1.4rem">
<div class="card cold"><h3>Copy-paste drift</h3><p style="font-size:1.05rem">Every copy is a little different. Which one is the real one?</p></div>
<div class="card cold"><h3>Forgotten rules</h3><p style="font-size:1.05rem">You skip one line in a hurry. The output changes.</p></div>
<div class="card cold"><h3>Inconsistent output</h3><p style="font-size:1.05rem">Same task, different result every chat.</p></div>
<div class="card cold"><h3>Hard to share</h3><p style="font-size:1.05rem">It lives in your notes app. Your team can't use it.</p></div>
</div>

<!--
Long prompts don't fail loudly.
They drift.
You edit one copy, forget another.
You skip a rule when you're in a hurry.
The output changes and you don't know why.
And your teammate can't use it, because it lives in your notes.
-->

---

<span class="eyebrow">The idea</span>

# A skill is a reusable, named instruction file

<div class="flow">
  <div class="node">SKILL.md</div><div class="arrow">=</div>
  <div class="node hot">Name</div><div class="arrow">+</div>
  <div class="node hot">When to use</div><div class="arrow">+</div>
  <div class="node">Steps & rules</div><div class="arrow">+</div>
  <div class="node">References</div>
</div>

<div style="margin-top:1.8rem">

- You write it once, in a file
- The agent reads the description and loads it only when the task fits
- Works with agent tools that support skills, like Cursor, Claude Code and Codex-style agents

</div>

<!--
So what is a skill?
It's just a markdown file. Usually called SKILL.md.
It has a name.
A description that says when to use it.
Then the steps and rules.
The agent only reads the full file when the task matches.
So you stop pasting. The agent pulls it in by itself.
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
- <span class="tag">references</span> extra files, read only when needed

<p class="muted" style="font-size:.9rem">Trimmed from my real skill.</p>
</div>
</div>

<!--
This is trimmed from a real skill I use every day.
On top, the frontmatter. Name and description.
The description is the most important part. I'll come back to it.
Below that, the rules.
And at the end, it points to a reference file.
The agent only opens that file when it needs it.
-->

---

<span class="eyebrow">Side by side</span>

# Prompt vs skill

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.6rem;margin-top:1.2rem">
<div class="card cold">
<h3>Long prompt</h3>

- Pasted every chat
- Lives in your notes
- Changes every copy
- Always takes context space
- Only you know it exists

</div>
<div class="card hot">
<h3 class="accent">Skill</h3>

- Written once, in a file
- Lives with your project or tools
- One version you update
- Loaded only when the task fits
- Your team can use it too

</div>
</div>

<!--
Here's the difference side by side.
A prompt is something you carry around.
A skill is something you keep in one place.
One version. You fix it once, everyone gets the fix.
-->

---

<span class="eyebrow">How to</span>

# Turn a prompt into a skill in 5 steps

<ol style="font-size:1.3rem;margin-top:1rem">
<li v-click><b>Notice the repeat.</b> <span class="muted">Pasted it 3 times? It's a candidate.</span></li>
<li v-click><b>Extract the stable rules.</b> <span class="muted">Keep what never changes. Drop the one-off parts.</span></li>
<li v-click><b>Write the trigger description.</b> <span class="muted">When should the agent load this?</span></li>
<li v-click><b>Add examples and references.</b> <span class="muted">Show good output. Move long material to separate files.</span></li>
<li v-click><b>Test and refine after each failure.</b> <span class="muted">Every bad output becomes a new rule.</span></li>
</ol>

<!--
This is the process I follow.
First, notice the repeat. If you paste it a few times, that's the signal.
Second, pull out the rules that never change.
Third, write a description that tells the agent when to use it.
Fourth, add examples. Long stuff goes into reference files.
Fifth, and this is the real work. Every time the output is wrong, fix the skill file itself.
-->

---

<span class="eyebrow">Real example</span>

# My writing voice: from prompt to skill

<div class="flow" style="margin-top:1.4rem">
  <div class="node">"Write like me"<br/><span style="font-weight:400;font-size:.85rem">long prompt, pasted every time</span></div>
  <div class="arrow">→</div>
  <div class="node hot">SKILL.md<br/><span style="font-weight:400;font-size:.85rem">rules, length table, calibration check</span></div>
  <div class="arrow">→</div>
  <div class="node">references/<br/><span style="font-weight:400;font-size:.85rem">voice-corpus.md · craft-influences.md · eval-fixtures.md</span></div>
</div>

<div style="margin-top:1.6rem">

- The voice profile is built from my own X posts, articles, LinkedIn and email
- The contract is simple. I write, AI helps me write
- It ends with a checklist the agent runs before answering

</div>

<!--
Here's my own example.
I used to paste a long "write like me" prompt.
Now it's a skill.
The main file has the rules, a length table and a final checklist.
The voice profile sits in a reference file, built from my own posts, articles, LinkedIn and email.
The contract is simple. I write. AI helps me write.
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

<p style="margin-top:1.2rem">The agent decides from the description alone.<br/>Say <b>when</b> to use it. Say <b>when not</b> to.</p>

<!--
The agent picks a skill by reading the description.
That's it. It doesn't read the whole file first.
So "helps with writing" is useless. It fires on everything, or nothing.
Say when to use it. And say when not to.
-->

---

<span class="eyebrow">Keep it small</span>

# One skill, one job

<div style="display:grid;grid-template-columns:1fr 1.1fr;gap:2rem;margin-top:1rem;align-items:center">
<div>

- One clear job per skill
- Main file stays short
- Long material goes in reference files
- The agent opens a reference only when the step needs it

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
The main file stays short. The heavy stuff goes into references.
Look at the folder. Each reference has a clear moment when it gets read.
Less context wasted. Better focus.
-->

---

<span class="eyebrow">Watch out</span>

# Common mistakes

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.2rem;margin-top:1.4rem">
<div class="card cold"><h3>Too broad</h3><p style="font-size:1.05rem">One skill for "everything I do". Split it.</p></div>
<div class="card cold"><h3>Vague trigger</h3><p style="font-size:1.05rem">The agent never loads it, or loads it everywhere.</p></div>
<div class="card cold"><h3>No examples</h3><p style="font-size:1.05rem">Rules alone leave room for guessing. Show one good output.</p></div>
<div class="card cold"><h3>Never updated</h3><p style="font-size:1.05rem">A skill is a living file. Fix it after every miss.</p></div>
</div>

<!--
These are the mistakes I made myself.
Too broad. One giant skill that tries to do everything.
Vague trigger. So it never loads.
No examples. The agent guesses.
And the big one. Writing it once and never touching it again.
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
- Use it for a week, fix it every time it misses

</div>
</div>

<!--
Here's your homework.
Pick one prompt you pasted more than once this week.
Use this template.
Write the description first. It's the hardest part.
Then use it for a week and fix it every time it fails.
-->

---

<span class="eyebrow">Takeaways</span>

<div style="margin-top:2rem">
<p class="big" style="font-size:2.6rem !important">If you paste it twice, <span class="accent">make it a skill.</span></p>
<p class="big" style="font-size:2.6rem !important;margin-top:1rem">The description is <span class="accent">the trigger.</span></p>
<p class="big" style="font-size:2.6rem !important;margin-top:1rem">Every failure is <span class="accent">a new rule.</span></p>
</div>

<!--
Three things to remember.
If you paste it twice, make it a skill.
The description decides when it loads.
And every failure is a chance to add a rule.
-->

---

<div class="cover-band"></div>

<span class="eyebrow">Thank you</span>

<p class="big" style="font-size:4.5rem !important;margin-top:1rem">Q&A</p>

<div class="bar"></div>

<p style="font-size:1.4rem">Find me on X <span class="accent"><b>@naufaldi</b></span></p>
<p class="muted">Naufaldi Rafif Satriya · Senior Software Engineer, PT Sukanda Djaya</p>

<!--
That's it from me.
Thank you.
Happy to take questions.
And feel free to find me on X, @naufaldi.
-->
