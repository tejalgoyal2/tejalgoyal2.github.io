---
title: "I Started Grading Victoria's Bus Predictions Every Night"
date: 2026-12-01
categories: [project, dev]
---

If you take the bus, you know this relationship. The app says four minutes. You wait. It says four minutes. Then the bus vanishes from existence and you begin to question your own.

I ride the bus in Victoria, and I got curious about a simple thing: *how wrong* are those predictions, really? Not how wrong they feel while you're standing in the rain. The actual number.

So I built [bide](https://bide.tgoyal.me), as in "bide your time". It's a live 3D map of the city where you can watch every bus move, with a quiet scorekeeper running underneath.

## The map came for free with a lot of extra work

The buses come from [BC Transit's open data](https://www.bctransit.com/open-data). The city under them is built from [OpenStreetMap](https://www.openstreetmap.org), with real hills, a real coastline and light that follows the actual sun and moon.

Did a bus scoreboard need moonlight? No. Did I consider not doing it? Also no.

Each bus drives along its own route, so it turns where the road turns instead of sliding through someone's living room. Tap one and you see its next stops. Then I kept adding switches for weather, tides, air quality, road work, power outages and earthquakes, until it turned into a window on the whole city.

## The scorekeeper is the real project

The pretty part is what gets you to stay. The part I care about is that every position and every arrival prediction gets saved.

Each night, a job goes back through the day and asks: you said the bus would arrive at this time, so when did it actually show up? On a normal weekday that's around 2.8 million predictions to mark.

Then I added my own guesses to the same exam. The first one is very simple: a bus that's three minutes late now will probably still be late at the next few stops, just a bit less the further you look. The second, bide+, blends BC Transit's prediction, mine and the timetable.

## Keeping myself from cheating

It's very easy to beat someone when you also write the rules. So I made them boring on purpose.

Everyone is scored on the same trips, at the same stops, from the same moment, against the same arrivals. bide+ only learns from earlier days, never the day it's being tested on.

Then November 1 happened. The clocks went back and the feed put every time exactly one hour out. I could have taken a very large and very fake win, but I corrected the error for both sides.

## The result, without the drum roll

From November 4 to 12, bide+ was closer than the official predictions every single day. Nine for nine.

The margin is where you should lower your eyebrows. Official average miss: 1 minute 21 seconds. Mine: 1 minute 17.

Four seconds will not change your morning. But it's measured, it held up across nine days, and it taught me something I didn't know: the official predictions lean early. A bus predicted 20 to 30 minutes out tends to arrive about three minutes later than promised, and correcting that lean is most of how I win.

So if it says 25 minutes, you probably have time for the coffee.

## Watch the buses

The map and the scoreboard are both live at [bide.tgoyal.me](https://bide.tgoyal.me), and the [code is public](https://github.com/tejalgoyal2/bide). If my model has a bad day, the scoreboard will say so, which is slightly terrifying and the whole point.

It's also the lesson I took from [Pit Wall](/posts/2026/11/16/pit-wall-ai-race-engineer/): a number is only interesting once you've tried hard to break it.

---

*Built on free tiers and open data, with thanks to everyone who maps sidewalks for fun. Say hi on [LinkedIn](https://linkedin.com/in/tejalgoyal).*
