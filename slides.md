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
transition: fade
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
This session is about the long prompt you keep pasting into new chats.
I'll show how I turn that kind of prompt into a skill the agent loads on its own.
-->

---

# The Long Prompt

<p class="desc">I used to paste a prompt like this into almost every new chat.</p>

<div class="wall">
You are a senior writer. Write in my voice. My voice is short and direct. Use short lines. Do not use em dashes. Do not use hashtags. Do not use words like unlock or game-changer. Use "I" and "you". Keep paragraphs short. Each paragraph has one job. Start every bullet with a capital letter. Never use label: value bullets. Do not invent facts. Do not invent my experience. If I give you a draft, keep my claim and my order. Make the smallest change. If it's a reply, keep it short. If it's a post, 100 to 250 words. Put references at the end, only one link. Mix Indonesian and English naturally. Keep tech terms in English. Do not add jokes I did not write. Check the length before you answer. Check if it still sounds like me. Oh and also, remember last time I said no colon setups. And... wait, did I already say no em dashes? You are a senior writer. Write in my voice. My voice is short and direct. Use short lines. Do not use em dashes. Do not use hashtags. Do not use words like unlock or game-changer. Use "I" and "you". Keep paragraphs short. Each paragraph has one job. Start every bullet with a capital letter...
</div>

<!--
This is close to the writing prompt I used before.
I pasted it at the start of every new chat.
Every time I found a missing rule, the prompt got longer.
Some of you probably keep a prompt like this in your notes.
-->

---

# About Me

<p class="desc">I use AI agents every day, at work and on side projects.</p>

<div style="margin-top:1.2rem">

- Senior Software Engineer at PT Sukanda Djaya (Diamond Cold Storage)
- I build AI tools for my own work and for teams
- I've mentored engineers in more than 100 one-on-one sessions
- You can find me on X as <span class="accent"><b>@naufaldi</b></span>

</div>

<!--
I'm a senior software engineer at Sukanda Djaya.
I build AI tools for my daily work and for teams.
I've also mentored engineers in more than a hundred 1 on 1 sessions.
Everything in this talk comes from my own setup.
-->

---

# The Problem

<p class="desc">A long prompt still works, but it gets worse over time and the change is hard to notice.</p>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.2rem;margin-top:.6rem">
<div class="card cold"><h3>Copy-paste drift</h3><p style="font-size:1.02rem">The same prompt ends up in several notes, and each copy is a bit different.</p></div>
<div class="card cold"><h3>Forgotten rules</h3><p style="font-size:1.02rem">In a hurry, I skip part of the prompt and the output changes.</p></div>
<div class="card cold"><h3>Inconsistent output</h3><p style="font-size:1.02rem">The same task gives a different result in each chat.</p></div>
<div class="card cold"><h3>Hard to share</h3><p style="font-size:1.02rem">The prompt sits in my notes app, so my team can't use it.</p></div>
</div>

<!--
The prompt still works, but it slowly gets worse.
I had several copies in different notes, and I wasn't sure which one was the latest.
When I was in a hurry, I skipped part of it and the output changed.
And my team couldn't use it, because it only lived in my notes.
-->

---

# Why Skills

<p class="desc">Every new chat starts without my rules, so I have to remember them myself.</p>

<div style="margin-top:1rem">

- The agent doesn't keep the rules from yesterday's chat
- Fixing one rule means editing every copy of the prompt
- I needed one file the agent can find and read on its own

</div>

<!--
The agent doesn't carry my rules from one chat to the next.
So I was the one remembering everything.
Fixing one rule meant editing every copy of the prompt.
I wanted one file that the agent finds and reads by itself.
A skill gives you that file.
-->

---

# What Is a Skill

<p class="desc">A skill is a markdown file with a name, a short description and the steps to follow.</p>

<div class="flow">
  <div class="node">SKILL.md</div><div class="arrow">=</div>
  <div class="node hot">Name</div><div class="arrow">+</div>
  <div class="node hot">Description</div><div class="arrow">+</div>
  <div class="node">Steps & rules</div><div class="arrow">+</div>
  <div class="node">References</div>
</div>

<div style="margin-top:1.4rem">

- I write it once and keep it in a skills folder
- The agent reads only the name and description at the start
- It opens the full file when my request matches the description
- Cursor, Claude Code and Codex all support skills

</div>

<!--
A skill is a markdown file, usually called SKILL.md.
It has a name, a description of when to use it, and the steps.
At the start, the agent only reads the name and description.
It opens the full file when my request matches.
-->

---

# Anatomy of SKILL&#46;md

<p class="desc">This is a trimmed version of the writing skill I use every day.</p>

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

- <span class="tag">name</span> the ID the agent sees
- <span class="tag">description</span> tells the agent when to load it
- <span class="tag">body</span> holds the rules and steps
- <span class="tag">references</span> are extra files for specific steps

</div>
</div>

<!--
This is trimmed from the writing skill I use every day.
The top part is the frontmatter, with the name and the description.
The description matters most, and I'll come back to it.
Below that are the rules.
The last part points to a reference file that the agent opens only before drafting.
-->

---

# Prompt vs Skill

<p class="desc">Here's how the two compare in my daily work.</p>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.6rem;margin-top:.6rem">
<div class="card cold quiet">
<h3>Long prompt</h3>

- I paste it into every chat
- It lives in my notes app
- Each copy is slightly different
- It takes context space on every task
- Only I know it exists

</div>
<div class="card hot">
<h3 class="accent">Skill</h3>

- I write it once in a file
- It lives in my ai-config repo
- There's one version that I update
- The agent loads it when the task matches
- Other people can read and reuse it

</div>
</div>

<!--
On the left is how I worked with long prompts.
On the right is how it works with skills.
The biggest change for me is that there's one version.
I fix a rule once, and every new chat gets the fix.
-->

---

# From Prompt to Skill

<p class="desc">These are the steps I follow to turn a prompt into a skill.</p>

<ol style="font-size:1.2rem;margin-top:.4rem">
<li v-click><b>Find a prompt you keep pasting.</b> <span class="muted">An instruction you pasted three times is a good candidate.</span></li>
<li v-click><b>Copy the rules that stay the same.</b> <span class="muted">Leave out details that only apply to one task.</span></li>
<li v-click><b>Write the description.</b> <span class="muted">It tells the agent when to load the skill and when to skip it.</span></li>
<li v-click><b>Add one example of good output.</b> <span class="muted">Long material, like a voice profile, goes in a reference file.</span></li>
<li v-click><b>Update the skill after a bad output.</b> <span class="muted">I add the missing rule to the file, so the next chat has it.</span></li>
</ol>

<!--
First, find a prompt you keep pasting.
An instruction you pasted three times is a good candidate.
Second, copy only the rules that stay the same every time.
Third, write the description, which tells the agent when to load it.
Fourth, add one example of good output, and move long material into reference files.
Fifth, update the skill every time the output is wrong.
Most of my improvements came from this last step.
-->

---

# Let the AI Write It

<p class="desc">I don't write skills by hand. I ask the agent to draft SKILL.md and then I review it.</p>

<div style="display:grid;grid-template-columns:1.25fr 1fr;gap:1.6rem;margin-top:.2rem;align-items:start">

```text
Turn this prompt into a skill.
Write SKILL.md with a name and a description
that says when to use it and when to skip it.
Keep the main file short. Move long examples
and writing samples into references/.

My prompt: <paste>
A good output: <paste>
A bad output and what is wrong with it: <paste>
```

<div>

<v-clicks>

- Give the agent your long prompt
- Add one good output and one bad output
- Ask for SKILL.md with a description and references
- Read the draft and correct what's wrong

</v-clicks>

</div>
</div>

<!--
I don't write my skills by hand.
I give the agent my long prompt, a good output and a bad output.
Then I ask it to turn them into a SKILL.md with a description and reference files.
After that I read the draft and fix what's wrong.
The agent also updates the skill later, when I tell it what went wrong.
-->
---

# The Description

<p class="desc">The agent decides to load a skill based on the description alone.</p>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.4rem;margin-top:.6rem">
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

<p style="margin-top:1.2rem">Write which requests the skill handles and which ones it should skip.</p>

<!--
The agent doesn't read the whole skill before choosing it.
It reads the description.
"Helps with writing" is too vague, so the agent loads it for the wrong tasks or never loads it.
The clear version names the requests it handles and the case it should skip.
-->

---

# Keep It Small

<p class="desc">Each skill does one job, and long material goes into reference files.</p>

<div style="display:grid;grid-template-columns:1fr 1.1fr;gap:2rem;margin-top:.6rem;align-items:center">
<div>

- One job per skill
- The main SKILL.md stays short
- Long material goes into the references folder
- Each reference file is read at a specific step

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

<p class="muted" style="margin-top:1rem">This pattern is called progressive disclosure.</p>

<!--
I keep each skill to one job.
The main file stays short, and the long material goes into references.
In this folder, each reference file has a specific step where it gets read.
The agent uses less context on things it doesn't need yet.
-->

---

# My Writing Skill

<p class="desc">My long "write like me" prompt is now a skill with a voice profile in a reference file.</p>

<div class="flow" style="margin-top:.6rem">
  <div class="node">"Write like me"<br/><span style="font-weight:400;font-size:.85rem">long prompt in every chat</span></div>
  <div class="arrow">→</div>
  <div class="node hot">SKILL.md<br/><span style="font-weight:400;font-size:.85rem">rules, length table, final checklist</span></div>
  <div class="arrow">→</div>
  <div class="node">references/<br/><span style="font-weight:400;font-size:.85rem">voice profile from my own writing</span></div>
</div>

<div style="margin-top:1.2rem">

- The voice profile comes from my X posts, blog articles, LinkedIn and email
- The main rule is that I write and AI helps me write
- The skill can't invent my experience or my opinion
- Before answering, it checks whether I'd still feel I wrote the text

</div>

<!--
This is my writing skill.
The long "write like me" prompt became a SKILL.md with a reference file.
The voice profile comes from my own X posts, blog, LinkedIn and email.
The main rule is that I write and AI helps me write.
Before it answers, it checks whether I would still feel that I wrote it.
-->

---

# Inside the Writing Skill

<p class="desc">The folder has one main file and three reference files, each with its own job.</p>

<div style="display:grid;grid-template-columns:1.25fr 1fr;gap:1.6rem;margin-top:.4rem;align-items:start">

```text
naufaldi-writing-voice/
├── SKILL.md              rules, length table, final check
└── references/
    ├── voice-corpus.md       voice profile and real excerpts
    ├── craft-influences.md   writing techniques to study
    └── eval-fixtures.md      test cases for the skill
```

<div>

- The agent loads SKILL.md for any writing request
- It reads the voice profile before drafting a post, reply, article or email
- It opens craft-influences.md only for essays and longer explanations
- eval-fixtures.md is used when testing or revising the skill

</div>
</div>

<p class="muted" style="margin-top:1rem">The main SKILL.md decides which reference file to read at each step.</p>

<!--
This is the real folder of my writing skill.
SKILL.md has the rules, the length table and a final checklist.
voice-corpus.md has my voice profile and real excerpts of my writing.
craft-influences.md is only for essays and longer explanations.
eval-fixtures.md has test cases I use when I change the skill.
The agent doesn't read all of them every time.
SKILL.md tells it which file to open at which step.
-->
---

# The Voice Corpus

<p class="desc">The corpus has a voice profile and real excerpts of my writing, grouped by format.</p>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.6rem;margin-top:.4rem;align-items:start">
<div>

- Built from 248 of my own X posts
- Plus 16 blog articles from naufaldi.com
- Plus LinkedIn posts, my Google Drive docs and sent email
- Each excerpt is labeled raw or assisted, and raw wins when they disagree

</div>
<div class="card hot">
<h3 class="accent">A real excerpt</h3>
<p style="font-size:1.25rem;font-weight:600">"Cursor Pro at $20/month is still underrated."</p>
<p class="muted" style="font-size:.9rem">My X post, 21 Jun 2026, kept in voice-corpus.md</p>
<p style="font-size:.95rem;margin-top:.6rem">The agent copies the rhythm from these excerpts. It never borrows the claims, facts or opinions.</p>
</div>
</div>

<!--
This is what the voice corpus looks like.
The profile is built from 248 of my X posts, 16 blog articles, LinkedIn, my docs and sent email.
Each excerpt has a label, raw when I typed it myself, assisted when an agent helped.
When they disagree, the skill trusts the raw ones.
The agent uses these lines to match my rhythm.
It's not allowed to reuse my claims or opinions in a new draft.
-->
---

# My Motion Skills

<p class="desc">I use two skills for motion videos, one for the rules and one for the production process.</p>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.4rem;margin-top:.6rem">
<div class="card cold">
<h3>motion-rules</h3>
<p style="font-size:1rem">My rule set for code-rendered motion videos. The agent reads it before planning, building or reviewing a video.</p>
<p style="font-size:.95rem" class="muted">"Start every video from scratch; never patch an old version."</p>
</div>
<div class="card hot">
<h3 class="accent">motion-engineering-studio</h3>
<p style="font-size:1rem">The process around each video, from the brief and style guide to preflight checks, the contact sheet and the review.</p>
<p style="font-size:.95rem;font-family:'JetBrains Mono',monospace">PROMPT → CLIP (avoid)<br/>BRIEF → SYSTEM → FILM → REVIEW → BETTER SYSTEM</p>
</div>
</div>

<!--
For motion videos I use two skills.
motion-rules is my rule set for code-rendered videos.
One rule is to start every video from scratch and never patch an old version.
motion-engineering-studio covers the process around the video.
It goes from the brief, to the system, to the film, to a review that improves the system.
-->

---

# Faldi Mode

<p class="desc">This is the skill I start with for features, fixes and refactors.</p>

<div style="display:grid;grid-template-columns:1.1fr 1fr;gap:1.6rem;margin-top:.4rem;align-items:start">
<div>

- I call it with `$faldi-mode`
- It sizes the change as S, M or L first
- Then it loads only the skill that step needs
- It routes to my other skills, like faldi-verify and faldi-recall

</div>

| Level | Plan | Verify |
|---|---|---|
| **S** | No plan, one line | Affected tests |
| **M** | Short plan | faldi-verify |
| **L** | Full plan | faldi-verify + separate verifier |

</div>

<p style="margin-top:1rem">My favorite rule is <span class="hl">evidence before claims</span>. The agent can't say a check passed without seeing it run.</p>

<!--
Faldi mode is the skill I start with for engineering tasks.
It sizes the change first, as small, medium or large.
A small change gets no plan, only the affected tests.
A large change gets a full plan and a separate verifier.
My favorite rule is evidence before claims.
The agent can't say a check passed unless it saw the check run.
-->

---

# Inside Faldi Mode

<p class="desc">SKILL.md works as a small router, and the details live in six reference files.</p>

<div style="display:grid;grid-template-columns:1.3fr 1fr;gap:1.4rem;margin-top:.2rem;align-items:start">

```text
faldi-mode/
├── SKILL.md              size, route, shared rules
├── agents/openai.yaml    display name, default prompt
└── references/
    ├── autonomy.md       decide, proceed, record
    ├── delivery.md       commit, push, PR, deploy
    ├── engineering.md    plan, build, debug, review
    ├── hosts.md          commands for each host
    ├── review-policy.md  when to run code review
    └── runtime.md        workspaces, delegated work
```

<div>

- The agent reads delivery.md before any commit, push, PR, merge or deploy
- autonomy.md covers how to decide without waiting for me
- hosts.md maps the same rules to Cursor, Codex, Claude Code and others

<p class="muted" style="font-size:.9rem">The first line of delivery.md says it was "Moved from the old faldi-mode/SKILL.md so the router stays small."</p>
</div>
</div>

<!--
This is the real faldi-mode folder from my ai-config repo.
SKILL.md only sizes the task and routes.
The details moved into six reference files.
delivery.md is read before any commit, push or deploy.
autonomy.md says how to decide without waiting for me.
hosts.md maps the same rules to each tool, like Cursor or Codex.
I moved these out of the main file so it stays small.
-->
---

# How Faldi Mode Routes

<p class="desc">Faldi mode loads another skill or reference only when the current step needs it.</p>

| Situation | Load |
|---|---|
| Context or earlier decisions missing | `faldi-recall` |
| Plan for M or L | `plan-quality-gate` |
| Any proof, screenshots, ready-to-deliver decision | `faldi-verify` |
| Commit, push, PR, merge, deploy | `delivery.md` and `runtime.md` |
| Unsettled choice or a step that may need asking | `autonomy.md` |

<div style="margin-top:1rem">

- faldi-verify proves a change works and owns the screenshot gate
- faldi-recall rebuilds context when I resume a task

</div>

<!--
This table is trimmed from the faldi-mode SKILL.md.
Each row is a situation and the skill or file it loads.
When context is missing, it loads faldi-recall.
When it needs proof or screenshots, it loads faldi-verify.
Before a commit or deploy, it reads delivery.md.
So each task only loads what it needs.
-->
---

# My ai-config Repo

<p class="desc">I keep my skills and agent configs in one private repo called ai-config.</p>

<div style="display:grid;grid-template-columns:1fr 1.1fr;gap:2rem;margin-top:.4rem;align-items:center">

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

- Each skill has its own folder, `skills/<name>/SKILL.md`
- There are config snapshots for each agent tool I use
- The copies on my PC and MacBook come from this repo

</div>
</div>

<!--
All of these skills live in one repo called ai-config.
Each skill has its own folder with a SKILL.md.
Next to it are config snapshots for Claude, Codex, Cursor, Gemini and OpenCode.
The copies on my PC and MacBook come from this repo, so I fix a skill in one place.
-->

---

# Common Mistakes

<p class="desc">These are the problems I run into most when writing skills.</p>

<div style="display:grid;grid-template-columns:1fr 1fr;gap:1.2rem;margin-top:.6rem">
<div class="card cold"><h3>Too broad</h3><p style="font-size:1.02rem">One skill that covers many tasks is hard for the agent to follow.</p></div>
<div class="card cold"><h3>Vague description</h3><p style="font-size:1.02rem">The agent loads the skill for the wrong task, or never loads it.</p></div>
<div class="card cold"><h3>No examples</h3><p style="font-size:1.02rem">Rules alone leave room to guess. One good output example helps a lot.</p></div>
<div class="card cold"><h3>Never updated</h3><p style="font-size:1.02rem">The skill stays wrong when you don't add the rule that was missing.</p></div>
</div>

<!--
These are the problems I see most.
A skill that covers too many tasks is hard for the agent to follow.
A vague description makes it load at the wrong time, or not at all.
Rules without an example still leave room to guess.
And a skill you never update keeps making the same mistake.
-->

---

# Your Homework

<p class="desc">Pick one prompt you pasted this week and ask your agent to turn it into a skill.</p>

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

## Rules
- ...

## Example of good output
...
```

<div>

- Paste the prompt, a good output and a bad output into the agent
- Ask it to draft a SKILL.md like this one
- Check the description first, because it decides when the skill loads
- Use it for a week and ask the agent to update it after each bad output

</div>
</div>

<!--
For homework, pick one prompt you pasted more than once this week.
Give it to your agent with one good output and one bad output.
Ask it to draft a SKILL.md like this template.
Check the description first, because it decides when the skill loads.
Use it for a week, and ask the agent to update it every time the output is wrong.
-->
---

# Takeaways

<p class="desc">Three things I hope you take from this session.</p>

<ol style="font-size:1.55rem;font-weight:600;line-height:1.45;margin-top:1rem">
<li v-click>Ask your agent to turn the prompt you keep pasting into a skill.</li>
<li v-click>Write a clear description, because the agent uses it to pick the skill.</li>
<li v-click>Update the skill every time the output is wrong.</li>
</ol>

<!--
Three things to take home.
Ask your agent to turn the prompt you keep pasting into a skill.
Write a clear description, because the agent uses it to pick the skill.
Update the skill every time the output is wrong.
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
That's all from me, thank you.
I'm happy to take questions now.
You can also reach me on X at @naufaldi.
-->
