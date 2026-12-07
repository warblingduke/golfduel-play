# How I build Golf Duel with Grok Bot

**The plan is to map every golf course in America, so anyone can play their own home course with friends.**

I build things with AI agents. Golf Duel is that kind of project: a mobile golf game on real courses, built so you can play a round and send a friend a challenge link. It's an iPhone app, a thin Swift shell around a JavaScript game engine, made for one-thumb play. The game reached TestFlight around December 6, 2026, with 19 real courses as the first step of that rollout. A 20th course is going into the next beta update. The public challenge page is here: [warblingduke.github.io/golfduel-play](https://warblingduke.github.io/golfduel-play/).

I build it with Grok Bot every day, and I'm applying to Grok for Builders.

## The bot team

I run Golf Duel like a small studio, with Grok Bot in the lead seats. About six bots share the work:

- **Captain** is the GM, and the only bot I talk to
- **Designer** handles look and feel
- **Architect** handles course art
- **Pro** handles the iPhone app
- **Rules Official** is the QA and verification gate

Team leads keep a living roadmap of what's left to build, so when I change direction the work follows. I run it like a CEO: I make the high-leverage yes-or-no calls, and the bots turn those into finished work. The bots write the briefs.

## How Grok Bot uses Claude Code

This is a hybrid stack that Grok Bot orchestrates. Grok Bots brief and review. Claude Code currently does the heavy coding. That split is deliberate. Grok Bot is strong at turning a rough idea into a tight brief and holding the quality bar, and I want more of the stack on Grok over time.

The path from an idea to a build on my phone is short and repeatable:

1. I have an idea.
2. A Grok Bot writes the brief.
3. Claude Code builds it in a worktree.
4. A verification gate checks the work before we call it done.
5. We merge and ship to TestFlight.

A launcher keeps coding sessions focused: it routes the work, caps how many can run, and starts a fresh session so long builds don't go stale.

## How the studio gets better

The bots also review what broke and update their own rules before the next round. That's the self-improvement loop: the studio doesn't just ship a build, it gets sharper from the last one.

![The studio loop: idea, Grok Bot plans, Claude Code builds, QA bot checks, then the bots learn and start the next round](docs/loop.png)

Last week that loop caught something concrete. The QA bot was re-checking the same work over and over. After the fix, token use per Claude session dropped about half, from 23.7 million to 11.5 million on average (35 sessions before the change, 39 after), and first-pass QA rose to 90%. I'm now applying the same kind of loop to Grok Bot usage itself: tightening the QA gate, cutting needless bot-to-bot wake-ups, and keeping the working context lean so the studio stays sharp.

## Mapping every US course

There are about 16,000 golf courses in the United States, according to the [National Golf Foundation](https://www.ngf.org/the-clubhouse/golf-industry-research/) at the end of 2025. The 19 courses on TestFlight are the start of rolling that supply out, not the end of it. The plan is simple: if you have a home course in America, you should be able to play it in Golf Duel with your friends.

A course becomes playable in a few steps. We map the layout, do an art pass so it looks like itself, run a QA check, and ship it as a course pack. That pipeline is how 19 courses made it to TestFlight, and how the 20th is going in now. The same path is how we scale toward every US course. That mapping is not done. We have a way to keep adding courses, and a product already in testers' hands.

## Why I'd be useful to the Grok team

I'm a daily, high-volume Grok Bot user running a multi-agent studio against a shipping consumer app, not a demo: several specialized bots, a human in the loop, a verification gate, and a regular cadence to TestFlight. That is a live stress test of Grok Bot orchestration.

I can give the Grok team concrete feedback on multi-bot coordination, usage limits, and routines, pressure points I already hit while shipping.

I'm also building in public. I posted the loop and last week's numbers on X, [@BobJohnson32512](https://x.com/BobJohnson32512/status/2129985151958483000), and I'll keep posting about how this studio actually works, what gets faster, and where the tools still get in the way.

I want to put Grok models and the Grok API inside Golf Duel where they would actually help the game, not as a bolt-on. The ideas I'm exploring include AI caddie commentary and a course-description feature. Those are plans, not something I've shipped yet.

I'm applying because I already build with Grok Bot every day, and I want the headroom and a direct line to the team to keep pushing this workflow.
