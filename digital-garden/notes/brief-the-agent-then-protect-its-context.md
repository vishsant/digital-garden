---
title: "Brief the Agent, Then Protect Its Context"
date: 2026-12-30
lastmod: 2026-12-30
draft: false
tags: ["ai-agents", "claude-code", "skills", "productivity"]
summary: "Worked examples from a 15-tip Claude video, reduced to two habits: specify the whole job up front, and keep the context window clean while it runs."
status: "growing"
type: "note"
source: "https://www.youtube.com/watch?v=Q0ArTNWXeAU"
---

Source: [The Only Video You'll Need to Master Claude for 2027](https://www.youtube.com/watch?v=Q0ArTNWXeAU), Ben AI, November 2026. The examples are the video's own. Product claims were checked against the official docs on 2026-12-30.

Most of the 15 tips serve one of two habits:

> Specify the whole job before it starts. Keep the context clean while it runs.

## Specify the job

### Write a brief, not a prompt

"Research competitor prices" leaves every decision to the agent. The video's brief has four parts ([2:25](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=145s)):

```text
THE JOB
Research what competing AI agencies charge for custom AI agent
builds, so we can price our new agent offer.

THE WHY
We're setting the price at our board meeting next week. We need what
buyers actually pay, not list prices, so the board can pick a price
we can defend.

THE RULES
- Only use sources from the last 6 months, because prices dropped
  when model costs fell this spring.
- Prefer real deal prices (case studies, reviews, public proposals)
  over website prices, because most agencies discount.
- Leave out freelancers, because our buyers don't compare us to them.

DONE MEANS
- A one-page report: 8 to 10 competitors in one 3-column comparison
  (agency, what's included, real price).
- Every price links to its source; mark anything you couldn't verify.
- Plain, direct tone for the board.
- Stop when you have 8 verified competitors.
```

- **The why settles decisions the brief never mentions.** Faced with a list price and a paid price, the agent knows which one matters.
- **Each rule carries its reason**, so it can be applied to cases it doesn't name. To find the rules, ask how a well-meaning person could misread the request.
- **"Done" includes a stopping condition.** Without one, a capable agent tends to do too much.

This extends the task, context, constraints and output pattern in [[AI Capabilities and Limitations]] with a reason for each rule and a point to stop.

### When the brief isn't clear yet, get interviewed

Dump the rough idea, then add one line ([4:46](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=286s)):

```text
ok so we're launching the new Claude workshop on Nov 20 for
Accelerator members, 2 hours live. I want an email to announce it,
maybe two versions, members vs the waitlist? not sure on the price
yet, and it should feel personal, not salesy.
Interview me one question at a time about anything ambiguous.
```

This is a light version of [[Grill Me]].

### Choose instead of correcting

Preferences are easier to recognise than to describe, so ask for options at each step. For a newsletter ([7:38](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=458s)):

```text
10 angles  → "Number 4. Now give me 5 outlines."
5 outlines → "Outline 2. Give me 10 hooks."
10 hooks   → "Hook 7. Now write 3 drafts."
```

Each choice is a cheap, early [[Feedback Loops|feedback loop]], made before a full draft exists.

### Match effort to the task

Stop at the first yes ([10:12](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=612s)):

| Question | Effort | Example |
|---|---|---|
| Simple, or do I want to go back and forth? | Low | Preparing a video together |
| Would a hidden mistake be costly? | High | Reviewing a contract |
| Long, hard, critical, and I'm walking away? | Extra high or max | A long unattended job |
| Anything else | Medium | The default on Opus 5.5 |

## Protect the context

### Rewind instead of correcting

The request was "Pull last quarter's canceled customers from Stripe and draft a win-back email for each" ([8:31](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=511s)). Correcting it in place went like this:

| Message | Customers found |
|---|---|
| Original prompt | 214 |
| "Some are still paying" | 153 |
| "Emails name the wrong plan" | 167 |
| "They canceled two years ago" | 38 |
| "Still wrong, check again" | 52 |

Every wrong answer stays in the context. The alternative is `/rewind` (or Esc twice), returning to the first prompt and adding the missing rule:

```text
Pull last quarter's canceled customers from Stripe and draft a
win-back email for each.
Only count canceled subscriptions.
```

A repeated correction usually means the original prompt lacked a rule. Put the rule there. Rewinding may not undo everything: files changed by shell commands or subagents are not always restored.

### Compact with instructions

Say what must survive the summary ([15:42](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=942s)):

```text
/compact Keep the pricing decisions and the open questions on content
```

`/autocompact 300000` sets the automatic threshold in tokens.

### Send bulk reading to subagents

State how many, how much each one reads, and which model ([17:25](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=1045s)):

```text
Analyze these 500 sales proposals and find the most common
objections. Use 100 subagents, each analyzing 5 proposals.
Run the subagents on Sonnet.
```

Two subagents would read 250 proposals each and fill their own context windows. Subagents use the main conversation's model unless told otherwise.

### Ask side questions on the side

"What are you working on right now, and how long will it take?" doesn't belong in the main thread. Use a side chat in the desktop app, or `/btw` in the terminal ([22:13](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=1333s)).

### Hand off before the cache goes cold

On Opus 5.5, a cached read costs $0.20 per million tokens and a one-hour cache write costs $8. That is the video's "40 times more expensive" for returning to a long chat after the cache expires ([20:22](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=1222s)). Before a long break, write a short handoff and start fresh:

```text
Done: Q4 numbers, the three wins, a warmer tone.
Next: add the Q1 targets, draft the client email.
```

[[Ralph Loops]] apply the same idea on every iteration: progress lives in files, not in the conversation.

## Build skills from finished work

A skill written from a description misses steps. In the video's example, "make a skill that preps my YouTube videos" produced 3 steps, while the real process had 11. Start from evidence instead ([11:43](https://www.youtube.com/watch?v=Q0ArTNWXeAU&t=703s)):

| Starting point | Method |
|---|---|
| Outputs you already like | "Here are 15 of my best newsletters. Work out how I write them and build me a newsletter skill that gets to outputs like these by itself." |
| A task just completed with Claude | "Turn the process we just did into a skill." |
| A manual task in another app | Record the screen while explaining each action aloud |

Then feed mistakes back: "That draft used too many bullet points. Update the skill so it doesn't."

Whether the skill deserves to stay is a separate question, covered in [[Evaluating Skills for Coding Agents]]. Pruning is part of the work: the author's own cleanup removed 47 unused skills and, with other fixes, cut about 15,000 tokens from every chat. It is [[Software Gardening]] applied to the agent's setup.

## Where the video needs correcting

- **Auto-compact.** The video says it waits until close to 1 million tokens. The docs give a 400K default window on current 1M-context models, compacting at about 367K. Setting 300K is a small adjustment, not a rescue.
- **Number of subagents.** The video says Anthropic found that models start too few. The passage on screen describes scaling rules that prevent *overinvestment* in simple queries. Setting a number is still useful, but that passage doesn't support the claim.
- **Cache lifetime.** One hour applies to the main conversation on a subscription, within the plan's included usage. Subagents, API keys and usage beyond the plan default to five minutes.
- **Unverified numbers.** I did not trace the "one minute on low, 28 minutes on max" redesign or the "200 to 400K dumb zone" to a primary source.

The video also promotes the author's course, templates and app. The prompts above work without them.
