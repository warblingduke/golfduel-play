# How I build Golf Duel with Grok Bot

I'm Ethan Hoey. I build with Grok Bot every day, and I'm applying to Grok for Builders.

## Golf Duel

Golf Duel is a mobile golf game on real courses. The plan is to map every golf course in America, so you can play your own courses with your friends.

It's an iPhone app: a thin Swift shell around a JavaScript game engine, made for one-thumb play. After a round, you can send a friend a challenge link. We reached TestFlight around December 6, 2026, with 19 courses as the start of that rollout, and a 20th is going into the first beta update. The public challenge page is here: [warblingduke.github.io/golfduel-play](https://warblingduke.github.io/golfduel-play/).

## The studio

I run the project like a small studio, with Grok Bot in the lead seats. About six bots share the work:

- **Captain** is the GM, and the only bot I talk to
- **Designer** handles look and feel
- **Architect** handles course art
- **Pro** handles the iPhone app
- **Rules Official** is the QA and verification gate

The bots write the briefs. I make the high-leverage yes-or-no calls.

## How we ship

The path from an idea to a build on my phone is short and repeatable:

```mermaid
flowchart LR
  A[Idea] --> B[Grok Bot brief]
  B --> C[Claude Code in a worktree]
  C --> D[Verification gate]
  D --> E[Merge]
  E --> F[TestFlight]
```

I have an idea. A Grok Bot writes the brief. Claude Code does the heavy implementation in a worktree. A verification gate checks the work before we call it done. Then we merge and ship to TestFlight. A launcher keeps coding sessions focused: it routes the work, caps how many can run at once, and starts a fresh session so long builds don't go stale.

This is a hybrid stack that Grok Bot orchestrates. Grok Bot runs the studio. Claude Code currently does the heavy coding. That split is deliberate. Grok Bot is strong at turning a rough idea into a tight brief and holding the quality bar, and I want more of the stack on Grok over time.

## What we've shipped

That TestFlight build is the start of rolling out every US course, not the end of it.

Speed has not come at the expense of quality. Last week, token use per coding session dropped about half, from 23.7 million to 11.5 million on average (35 sessions before the change, 39 after), and first-pass QA rose to 90%. I'm now applying the same kind of self-improvement loop to Grok Bot usage itself: tightening the QA gate, cutting needless bot-to-bot wake-ups, and keeping the working context lean so the studio stays sharp.

## Why I'd be useful to the Grok team

I'm a daily, high-volume Grok Bot user running a real multi-agent studio against a shipping consumer app, not a demo. That is a live stress test of Grok Bot orchestration: several specialized bots, a human in the loop, a verification gate, and a regular cadence to TestFlight.

I can give the Grok team concrete product feedback from that setup, especially on multi-bot coordination, usage limits, and routines. Those are the pressure points I already hit while shipping.

I'm also glad to build in public. I'll start posting on X, [@BobJohnson32512](https://x.com/BobJohnson32512), about how this Grok Bot studio actually works, what gets faster, and where the tools still get in the way.

I want to put Grok models and the Grok API inside Golf Duel where they would actually help the game, not as a bolt-on. The ideas I'm exploring include AI caddie commentary and a course-description feature. Those are plans, not something I've shipped yet.

I'm applying because I already build with Grok Bot every day, and I want the headroom and a direct line to the team to keep pushing this workflow.
