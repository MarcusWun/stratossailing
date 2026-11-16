---
title: "I built my own race-replay system because Expedition is expensive and I am stubborn"
date: 2026-11-15
draft: false
---

For anyone who has watched the SailGP broadcasts and quietly thought _"I would love to see our Wednesday night race rendered like that,"_ this post is for you. I would too, which is why I spent the fall building a pair of apps instead of varnishing the toe rail like a normal person.

## The itch

Every sailor at some point asks a simple question after a race: _what actually happened out there?_ You remember the start as a scrum, the second beat as "pretty good," and the leeward mark as "the one where we gybed too early." That is it. The rest is vibes.

The commercial tools that answer this question — Expedition, Adrena, Deckman — are fantastic. They are also expensive, Windows-only, and designed for navigators who live inside them. I wanted something different: record everything the boat is doing on a cheap mini-PC bolted inside the cabin, then look at it later with a cup of coffee on dry land.

So I built two apps. One records. One replays. They talk to each other through a boring little SQLite file called `race.db`.

## Aeolus — the recording end

Aeolus is a small Electron app that runs on a Geekom mini-PC I've screwed to a shelf next to the nav station. It plugs into the boat's NMEA 2000 bus through an Actisense NGT-1 gateway, which is the sailing-electronics equivalent of a USB cable: unglamorous but essential.

Aeolus sits there quietly and records everything that matters — our position, speed over ground, course, heading, wind speed, wind direction, and every AIS target in range. It also knows about our polars, so it computes how fast we _should_ be going for the wind conditions we're actually seeing. That number, the polar percentage, is the one that haunts you in bar arguments afterwards.

The whole thing runs headless. I press one button at the dock and forget about it. When we get home, I pull the `race.db` file off and open it in...

![Aeolus dashboard — STW, SOG, TWS, TWA, heading, wind, heel, VMG, and polar percentage live from the NMEA 2000 bus](../../assets/photos/2026/aeolus-replay/aeolus-dashboard.png)

## Regatta Replay — the couch end

Regatta Replay is a Tauri app on my desktop. You load a `race.db` plus a GPX file of the course marks, and it draws your race on a map with every boat moving in real time. You can scrub the timeline back and forth. You can see who was where when the breeze shifted. You can watch yourself make the tactical call you later described to the crew as "deliberate" and realise it was, in fact, an accident.

Underneath are a few things that were harder than they had any right to be:

- Figuring out when a boat has actually _rounded_ a mark versus just driven near it. Turns out "near-hairpin geometry" and "normal-direction sign flips" are things one worries about now. I did not grow up imagining this.
- Showing times on charts in actual wall-clock time (14:35 ET) rather than the elapsed-time nonsense ("T+1:35:12") that makes you do arithmetic to match it to a memory.
- Letting you type in the committee's gun time, since Replay is bad at guessing when a race started and the race committee knows exactly.

You can export stuff too — the mark-rounding times as a CSV for post-race analysis, chart snapshots as PNGs for the group chat, a GPX of your track for Strava equivalents.

![Regatta Replay — four boats, two marks, full analytics panel with mark-rounding times and distance-to-leader bars](../../assets/photos/2026/aeolus-replay/regatta-replay-map.png)

## The fleet, for free

Here's a trick that genuinely changed how I think about post-race analysis: nearly every keelboat with modern electronics is broadcasting its position, speed, and heading over AIS, every few seconds, whether it wants to be useful to you or not. Commercial traffic (Class A) broadcasts constantly and loudly. Yachts with Class B transponders broadcast a little more quietly and a little less often — maybe one fix every 30 seconds — but still, there they are.

Aeolus picks up every one of those transmissions through the same NMEA 2000 bus it uses for our own instruments. So without doing anything special, we end up with a `race.db` that contains not just _our_ race but _everyone's_ race, at least for every competitor who had their transponder on and was within VHF range (20-ish nautical miles, in practice).

Before a race starts I open a "scan the fleet" window in Aeolus, watch the AIS targets light up around the start area, and tick the boxes next to the boats I actually care about — the ones in my class, the ones I've been trading places with all season, the ones whose skippers owe me a beer. Once added, they get the full treatment: positions, speeds, headings, all stored alongside my own track. Stuff I don't tick — the water taxis, the Staten Island Ferry, that one tugboat that always seems to be exactly where I want to be — gets filtered out.

![Aeolus AIS Logger — fleet list with MMSI numbers, and Race Controls ready to start logging](../../assets/photos/2026/aeolus-replay/aeolus-ais-logger.png)

Then in Regatta Replay, the whole fleet shows up on the map, each boat on its own colored trail, scrubbable in time. And this is where the real learning starts. You can finally answer the questions the beer in your hand can't: _Who got the better lane off the line? Who called the shift and who got lucky? Was that port-tack approach actually the fast way or did we just sail into dirty air?_ The map doesn't lie, and neither do the mark-rounding times — now exportable to CSV so you can line them up in a spreadsheet and settle the debate once and for all.

The downside is that the truth is sometimes unflattering. You will discover that the boat you thought you beat around the windward mark actually rounded forty seconds before you. You will see your friend who insisted he had you covered on the second beat and realize he was, in fact, correct. You will see the fleet's collective wisdom in real time: when ten boats all tack at the same moment, there is almost always a reason, and if you weren't one of them, you can now watch yourself not notice it.

![Aeolus scan mode — 118 AIS targets visible, fleet members flagged, everything else waiting to be identified or ignored](../../assets/photos/2026/aeolus-replay/aeolus-scan-mode.png)

## Status

The boat is now hauled out for the winter, which means Aeolus is powered down and I'm testing Regatta Replay entirely against our October race recordings. Spring will tell me whether all this actually helps us make better calls on the water — or whether I'll just have better-looking proof of the ones we blew.
