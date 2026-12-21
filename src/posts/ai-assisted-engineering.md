---
title: "AI-Assisted Engineering: The Agent Writes, I Stay Responsible"
urlSlug: ai-assisted-engineering
date: 2026-03-01
updated: 2026-12-21
docLang: en
image: /assets/images/posts/ai-assisted-engineering.jpg
imageAlt: "Torn brown paper revealing the A and I keys of a laptop keyboard"
description: "Vibe coding is fine for weekend projects. At work I use an AI agent differently: it writes, I decide and review, and it has to prove its claims."
tags:
  - post
  - featured
  - AI
  - Productivity
  - Future
draft: false
---

Andrej Karpathy coined the term "vibe coding" in [a post in February 2025](https://x.com/karpathy/status/1886192184808149383): you "fully give in to the vibes" and "forget that the code even exists". In the same post he called it "not too bad for throwaway weekend projects".

I agree with that last part. For a weekend project it doesn't matter how the code looks. At work it does. I look after WordPress sites and work on Laravel applications, and when something breaks, a client is affected.

I still use an AI coding agent, Claude Code, every day. It writes most of my code and a lot of my text. But I work with it differently.

## Not all AI-assisted code is vibe coding

Simon Willison [draws the line clearly](https://simonwillison.net/2025/Mar/19/vibe-coding/): vibe coding means building software with an LLM "without reviewing the code it writes". His golden rule for production code:

> "I won't commit any code to my repository if I couldn't explain exactly what it does to somebody else."

That is the whole difference for me. The agent writes. I decide what gets built, I review the result, and I stay responsible for it.

Review is not optional. In December 2025, [CodeRabbit compared 470 open-source pull requests](https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report): those written with AI had about 1.7 times as many issues as those written by people alone (10.83 against 6.45 per pull request), with more logic, security and performance problems. CodeRabbit sells AI code review, so it has an interest in that result, and 470 pull requests is a small sample. But it shows why "it runs" is not the same as "it's right".

## My rules for the agent

Claude Code loads [instruction files](https://code.claude.com/docs/en/memory) at the start of every session. I keep my own rules there, one file per rule, imported into every project:

```markdown
# Global rules

@rules/questions-before-changes.md
@rules/minimal-changes.md
@rules/verify-claims.md
@rules/context7-availability.md
@rules/explain-changes.md
```

Most of them exist because the agent got something wrong with me first:

1. **A question is not a go-ahead.** When I ask "why does this happen?" or "can we add X?", the agent explains and proposes. It changes code only after I have chosen.
2. **Change only what was asked.** I once asked it to delete the full stop at the end of a sentence. It deleted the whole sentence. Now it makes exactly the requested change and mentions other ideas in one line.
3. **Verify before you claim.** A fact goes into a commit message, an email or a note only after it has been checked in the real source, and the agent has to say *how* it checked. This rule came from a commit message that said a feature had been broken since a certain date. The database showed it had never worked on the server at all.
4. **Current docs, not memory.** Facts about a library or an API come from current documentation through [Context7](https://context7.com), not from training data. If the docs can't be reached, the agent has to say so instead of quietly guessing.
5. **Explain the change so I learn from it.** Every change ends with an explanation written for a junior or mid-level developer: what changed, why it was done this way, the concept behind it, and how to verify it. I don't only want the result. I want to understand it.

## Repeated work becomes a skill

When I do something more than a few times, it becomes a [skill](https://code.claude.com/docs/en/skills): a written instruction with its own scripts. My WordPress updates work like that, including the [browser check before and after every update](/posts/why-http-200-is-not-enough-after-a-wordpress-update/). The agent follows the same steps every time, and I can read and change every one of them.

The rules improve the same way. Every Friday a reminder asks me to run a review: the agent reads my corrections from the last sessions and suggests changes to the rules and skills, with my own words as evidence. I decide what goes in. Three of the five rules above came out of these reviews.

## What I learned

- **The agent is fast, the responsibility stays with me.** If I can't explain a change, it doesn't go in.
- **Write a correction down once.** A correction in the chat is gone in the next session. A rule is loaded every time.
- **Ask for evidence, not confidence.** "Checked" means nothing until it says how.
- **A question and an instruction are different things.** Keeping them apart saves me from changes I never asked for.
- **Use the agent to learn, not only to ship.** The explanations after each change have taught me more than the code alone.

Vibe coding still has its place: a prototype, a script I throw away tomorrow. For anything a client depends on, I want to be able to explain every line.
