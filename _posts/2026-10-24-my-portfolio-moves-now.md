---
title: "My Portfolio Just Sat There, So I Made It React to You"
date: 2026-10-24
categories: [dev, vibe-coding, project]
---

In June I [wrote up the whole story](/posts/2026/06/08/portfolio-revamp-full-guide/) of building [tgoyal.me](https://tgoyal.me), and signed off with a little list: a better mobile experience, maybe an easter egg or two.

"An easter egg or two."

*There is now a van.*

It started because I kept visiting my own site (normal behaviour, don't look at me) and slowly realised something annoying... it just sat there. A very handsome poster. You scrolled, you read, you left.

*...huh.*

## Why I didn't start over

The tempting move was to burn it down and start again. I have done that before. I once [built an entire design system](/posts/2026/04/29/chibi-design-system/) because I was tired of my apps looking like every other AI project, so clearly I can be talked into anything.

This time the rule was simple: **keep the design, make it notice you**. Same cream paper, same red ink. But every cursor move, click and scroll should get some kind of answer back.

The one thing that never moves is body text while you're reading it. A website that wiggles the paragraph you're halfway through isn't "alive". It's a menace.

So now the cursor is a pen. Click on empty paper and a ripple runs through it. Headlines behave like loose type and lift as you pass over them.

## A Rubik's cube that solves as you scroll

I speedcube, so a Rubik's cube was always going to end up in there. The lazy version is a shiny cube spinning in the corner, which says "I learned a 3D library" and nothing else.

Mine solves itself as you scroll. Scrambled at the top, then the cross, the pairs, the last layer, and it's solved by the time you reach the contact section. Scroll back up and it undoes the moves. It's the [CFOP method](https://jperm.net), for the two of you who asked.

And you're allowed to mess with it. Twist a face and it carries on from your mess, which is more grace than I show anyone who touches my actual cube.

The part I care about: the solve is *real*. A fixed scramble, a proper step-by-step solution, and a script that replays it and checks every stage. If the cube on my site did something a real cube can't, I'd know, and it would bother me forever.

## What I added and then took out

Once things could move, everything wanted to move.

There was a van. There was a boulder that leapt over the van. *Why does the boulder leap over the van?* Unclear. There was a bug to catch, a looping ink line, a spinning stamp, and for a while you could doodle on the page, because why not.

*Here's why not.* A few days in, the doodling went. It's fun for ten seconds and then it's a page with scribbles on it. Some cursor extras went too, because they were distracting me on my own website, which is a bad sign.

> Adding a fun thing takes an afternoon. Admitting the fun thing is in the way takes longer.

The van survived. I have no professional justification for the van.

## A sheet where visitors leave a word

I wanted one corner where visitors leave something behind. Not a guestbook, and definitely not a "drop me a message" box.

It's a sheet where you stamp a word you're grateful for. You type it, it follows your pointer like a rubber stamp, and you press it wherever you like. No account, no name.

An anonymous text box on the public internet is, of course, an open invitation. So there are some checks to keep it pleasant. The internet will be the internet.

## What to try when you visit

It's still the same newspaper. It just looks up when you walk in.

So when you visit [tgoyal.me](https://tgoyal.me): twist the cube, stamp a word, and go find the van.

[Bruno Simon's portfolio](https://bruno-simon.com) lets you drive a car around it. I looked at it for a long time. I have accepted that I'm not beating that this week... *this week*.

It's also Austin Grand Prix weekend, so I'm choosing to be hopeful about Ferrari. One of us on this page should be allowed to be delusional.

---

*Built with Claude, on a branch, with me reviewing each round and saying "no, less" a lot. "[Vibe coding](https://en.wikipedia.org/wiki/Vibe_coding)", if you like, except the vibes get checked. Source on [GitHub](https://github.com/tejalgoyal2/portfolio). Next up: rebuilding Dime. Find me on [LinkedIn](https://linkedin.com/in/tejalgoyal).*
