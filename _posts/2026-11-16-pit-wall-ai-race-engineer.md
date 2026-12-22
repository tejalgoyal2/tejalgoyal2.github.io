---
title: "I Built an AI Race Engineer So I Could Argue With F1 Pit Calls"
date: 2026-11-16
categories: [project, dev]
---

Every Formula 1 fan is a race strategist for about ninety minutes on a Sunday. You watch a team leave their driver out on tyres that are clearly finished, you say "box him, *box him*" at a screen that cannot hear you, and then you're either a genius or you never mention it again.

I wanted a way to settle it. So I built [Pit Wall](https://pitwall.tgoyal.me), which replays real races lap by lap while an AI engineer makes the call on every lap: box or stay out, and which tyre. Then you take the same car and try to do better.

## Turning a race into something you can replay

The timing data comes from [OpenF1](https://openf1.org), a free and very generous source. It is also messy, the way real data is. Positions and gaps arrive from different places and don't always agree with each other.

The fix was to trust one thing: the moment each car crosses the line. The end of one lap is the start of the next, so positions, gaps and intervals can all be worked out from that and they never contradict each other.

That gave me 88 races, from 2023 up to this year's [US Grand Prix in Austin](https://www.formula1.com/en/racing/2026/united-states), each one small enough to load in your browser almost instantly.

## For a while, my AI was beating the teams by 40 seconds

The first backtest came back and said my strategist was finishing about 40 seconds a race ahead of the real teams. Forty seconds. These are people with more engineers than I have followers.

I would love to tell you I was skeptical right away. I enjoyed it for a bit first.

Then I went looking, and the problem wasn't the model at all. Free tyre changes under a red flag were being counted as normal pit stops, along with a few one-lap glitches in the data. The "real" strategies were being punished for stops that never happened.

Once every stop had to be backed by an actual visit to the pit lane, the 40 seconds shrank to 0.1. Which is exactly what you'd expect from something that learned by watching those teams. If a result makes you feel like a genius, check the spreadsheet.

## How good is it, honestly

The model learned from 2023 to 2025, then got tested on this season, which it had never seen. It catches about three in ten real pit stops within a couple of laps, and about one in three of its "box now" calls lines up with what a team did.

That sounds low until you remember teams pit for damage, traffic, rivals and things said on a radio that no dataset records. It beats a simple "these tyres are old, stop" rule by a wide margin. The [full breakdown](https://pitwall.tgoyal.me/story), including what I got wrong first, is on the site.

I also built a tiny model of my own that answers two questions, box or not and which tyre. It's small enough to run inside your browser, and it matches the tyre the real team chose more often than anything else I tried.

The language model, the part that talks like an engineer, was about as accurate as the specialised models and roughly ten thousand times slower. So it doesn't make every call. It speaks up on the big moments and answers when you ask it why.

## Making it look like it belongs on a pit wall

The first few versions worked and looked like every other dark dashboard with a glow on it. You know the one.

I threw that out and kept pushing until it felt like a broadcast: a timing tower, team radio scrolling past, a big BOX button you can hit with the B key, and start lights before you race. The 3D cars are modelled from code, with a garage where you can spin around every team since 2023.

You can also send friends a room link. Up to eight of you race the same Grand Prix on the same clock, and every bad call is visible to everyone. This is the feature most likely to end friendships.

## Go lose to it

Open [Pit Wall](https://pitwall.tgoyal.me), pick a race you're still annoyed about, and prove your point. You'll be ranked against the AI and against what the real team did.

Same itch as my [portfolio](/posts/2026/10/24/my-portfolio-moves-now/): a page that does something back when you touch it.

---

*Built with free timing data and free-tier everything. Unofficial fan project. Tell me your most painful pit call on [LinkedIn](https://linkedin.com/in/tejalgoyal).*
