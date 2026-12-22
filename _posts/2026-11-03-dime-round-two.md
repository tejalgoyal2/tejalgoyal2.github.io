---
title: "I Redesigned Dime Because It Looked Like a Server Log"
date: 2026-11-03
categories: [dev, vibe-coding, project]
---

Leclerc finished second in [Austin](https://www.formula1.com/en/latest/article/antonelli-surges-to-dominant-victory-in-united-states-grand-prix-ahead-of-leclerc-and-verstappen.6kmBQv9FNTW7LzkDj8S34j), which for a Ferrari fan is basically a parade. Riding that high, I'd like to talk about money.

Back in May I [introduced Dime](/posts/2026/05/17/dime/), my expense tracker that roasts you in Hinglish. It worked. It also looked like a developer tool at 2am, which I described as a feature at the time.

*It was not a feature.*

Nobody wants to feel like they're reading server logs about their coffee habit.

## I had a feeling, not a design

I didn't have a reference. No screenshot, no "make it like this app". What I had was a feeling: you open Dime and it's like a friend who's been waiting to hear what you bought, and who will absolutely judge you for it. Then a dashboard where someone clearly thought about every swipe.

That turned out to be the most useful thing I said all week.

It says nothing about colours.

## The designs I threw out

The first redesign I threw out as AI slop. Then came a comic-panel version (too gimmicky, this is not a toy), a loud yellow one, a blue one, and a mascot. The mascot did not survive contact with me.

At some point I realised I wasn't going to describe the right design up front. I was going to *find* it by rejecting the wrong ones, and each "no" crossed something off for good.

This is the same disease that made me [break my own resume system](/posts/2026/04/11/optimizing-ai-resume-system/) after it already worked. I have not sought treatment.

> Taste is mostly a list of things you won't accept. Write the list down, or the same ideas come crawling back.

The turning point was a font. Once [Chillax](https://www.fontshare.com/fonts/chillax) went in, the app stopped looking like every other AI-made website and the rest started falling into place.

## What Dime does now

You type `coffee 7` and **Tom the lizard** answers with one line, usually unkind. You can flip his roast into English or Chinese, and the letters morph on the way there.

Everything you log is sorted into **Life** or **Lego**. Life is what you need. Lego is what you wanted. You can overrule it, and you will, at 11pm, about takeout.

Behind the chat there's a dashboard of cards you can rearrange: a receipt, a seesaw, trends, a streak punch card, a view of your year. Each has a little `(i)` explaining what you're looking at, because I don't get to assume that everyone enjoys reading charts.

In May I complained that Dime had no way to edit an entry and no budget. You can now tap a price to fix it, and your budget follows you between devices. Character development.

You can also snap a photo of a receipt, or have your phone log bank texts by itself. And yes, there's a [6 7](https://en.wikipedia.org/wiki/Doot_Doot_(6_7)) easter egg. I'm not proud. I'm not removing it either.

## The bug where 2% milk cost $2

My favourite bug of the whole week.

I typed `6 milk 2%`. Simple. A child could read it. Dime logged milk for **$2** and then complained that I'd given it two numbers.

Technically true. Completely useless. *Thank you so much.*

A person reads that instantly: the milk is 2%, the price is 6. So the job was to work out which number is the price and which is part of the name, and `6 for milk 2` now means six dollars of 2% milk. Tiny fix from the outside. It's also the difference between an app that understands you and a form wearing a chat bubble.

## What Dime knows about you

Dime is invite-only, asks for no email or phone number, and if you delete your account, your data goes with it.

I also took my own name off the main chat. A roast signed by me felt like I was personally reading your expenses. I'm not. Tom is judging you, and Tom is a lizard.

## Fixing the small glitches

A lot of the last stretch was me sending screenshots with arrows. A bubble that jumped. A dot that got clipped. A word that flashed for one frame and resized its box.

None of them break anything. But each one tells the person using it that nobody was looking, so they all had to go.

**Live at [dime.tgoyal.me](https://dime.tgoyal.me)**, still invite-only. Still going to tell you that the fourth coffee was a choice.

---

*Built with Claude over about eight days, most of them spent being difficult. Code on [GitHub](https://github.com/tejalgoyal2/Dime). Find me on [LinkedIn](https://linkedin.com/in/tejalgoyal).*
