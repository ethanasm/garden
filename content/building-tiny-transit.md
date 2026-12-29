---
title: Tiny Transit
date: 2026-12-29
description: A live miniature of San Francisco with the actual trains moving on it, and the small lies required to make them move nicely.
tags:
  - projects
  - typescript
  - swift
  - maps
---

# Tiny Transit

San Francisco as an illustrated miniature, with the real trains and buses
moving around on it. Muni, BART, Caltrain, Golden Gate Transit and SamTrans,
live. Tap a station to see what's coming, or tell it where you're going and it
points at the vehicle to board. It's a model railway where somebody else pays
for the trains and I have no control over whether they show up.

- Live: [tiny-transit.ethanasm.me](https://tiny-transit.ethanasm.me)
- Source: [github.com/ethanasm/tiny-transit](https://github.com/ethanasm/tiny-transit)
- iPhone: in TestFlight, not on the App Store yet

## How it came about

Two apps I like, neither of which was the one I wanted. Transit answers the
question but does it with a list. [Tiny SFO](https://tinysfo.com) is a
wonderful little illustrated airport with live planes on it, and is no help at
all in getting to the Castro.

The thing is, "what do I take" isn't really a question about a line name and a
number. The answer is a specific vehicle, currently somewhere specific, and
either coming towards you or not. A countdown that says 4 minutes, then 4
minutes, then 6 minutes is asking for a lot of trust. A tiny train sitting
motionless at Van Ness is at least being upfront about it.

It started as one street, Market from the Embarcadero to Castro. It now opens on
the whole city, and the name leaves suspicious amounts of room for the rest of
the Bay Area.

**Stack**: TypeScript and Canvas on the web, SwiftUI and SpriteKit on iPhone,
one Cloudflare Worker with a Durable Object in the middle, and a pile of Python
that draws the city.

## A train every ninety seconds

Here is what "live" means in public transit. A Muni vehicle reports its position
every minute and a half, on a good day. That report can be thirty seconds old by
the time it reaches you. The regional feed also allows 60 requests an hour, for everything,
so all visitors share one set of answers and the Worker rations them like a
submarine rations air. In a two-hour simulation it peaked at 59.

Draw that data honestly and you get a slideshow. A train stands still for ninety
seconds, teleports four blocks, and stands still again.

So between reports the vehicles glide, and nearly all of the interesting work is
in deciding how much gliding you can get away with. The rules, each of which
exists because a train did something stupid:

* **Vehicles with a trip follow it.** Predicted stops give the train somewhere
  to be and a time to be there, so it can accelerate, brake and dwell.
* **Vehicles without one keep their recent pace.** In one recorded snapshot that
  was 124 of 200 Muni vehicles, so "edge case" was not the right name for it.
  They carry on until the next station or for 600 metres, whichever comes first,
  and then wait for news.
* **Nobody reverses.** If a report shows the guess ran too far ahead, the train
  holds still and lets reality catch up. If reality doesn't, it eases back too
  slowly to notice, or fades out and returns where it should have been. Trains
  backing down Market Street do not inspire confidence.
* **Nobody drives through anybody.** Each vehicle used to glide on its own,
  which put an M and an L nose-in-tail in the same tunnel, and a 9 bus directly on
  top of a 19. Now vehicles sharing a lane keep their order and a length
  between them. Overlapping pairs in the recorded snapshot went from six to
  zero, which is a safety record I'm proud of, given that none of the collisions
  were real.

## BART doesn't say where its trains are

Muni publishes GPS. BART publishes when a train will arrive, and leaves the rest
to your imagination.

So BART trains are placed by working backwards. If one is two minutes from
Powell, and we know the track, then it's about *there*. This works well, and it's
also a guess, so the app says so: estimated trains get a dashed outline on Market
Street and a note on their card on the city map.

It gets better under the bay. A train's last known fact might be that it will
reach Embarcadero shortly, so it's assumed to be coming through the Transbay Tube
at 17 metres per second, and fades into view on its way out of the water.

Trains underground are drawn see-through rather than hidden, which is not how
tunnels work. But a hidden train can't be tapped, and "it's down there
somewhere" is the experience I was trying to improve on.

## Drawing a city, several times

An early version of the map was redrawn by an image model, running locally, one
tile at a time. It was good at buildings and dangerous to laptops: run too many
at once and the Mac went down with them. It could not draw a train. Ask for a
BART car and a Muni car and you'd get their child. The vehicles are drawn in
code instead, and the model has since been retired from the map too.

The current city is built out of public records. Building footprints come from the city's
open data, heights and trees from a federal laser survey, and Market
Street's roofs, courtyards and parks from aerial photography that's free to
reuse. Façades along Market are picked using the assessor's records of when each building
went up and what it's for. Somewhere in San Francisco there is a tax assessment
whose only creative output is the windows on my map.

The streets stay drawn rather than photographed, and that one is deliberate.
Aerial photos come with cars in them. Real cars, parked in 2025, never moving,
sitting among the live buses and looking like a bug.

## The crash that wasn't in the app

One iPhone build died whenever you zoomed out. There was no crash report. iOS had
simply killed it for using 3.5 GB of memory, which is a lot for a map of
some trains.

The simulator insisted everything was fine, at around 300 MB. It was telling the
truth about the wrong process: in the simulator, GPU memory belongs to a separate
helper, so the app looked innocent while its accomplice held the bag.

The culprit was the soft fade where a tunnel passes behind buildings. It used a
SpriteKit crop node, which renders offscreen at the size of everything inside it.
Everything inside it was most of downtown. The fix draws the same fade without
the crop, and a test now fails if anyone puts one back. I am anyone.

## Dots, and the dignity of trains

Zoom out to the whole city and there isn't room for every badge. The first answer
was to drop the ones that didn't fit, which made Muni look like it was running a
much thinner service than it was. Muni can manage its own reputation without my
help.

Now nothing gets dropped. A badge with no room shrinks, and then becomes a dot in
its line's color. This fixed the count and introduced twitching: two trains right at the
edge of fitting would flip between sizes many times a second, shoving their
neighbours around as they went.

The layout had no memory, so it was making a fresh decision every frame and
changing its mind constantly. Now a marker keeps its size until something
actually covers it, and has to have room to spare for most of a second before it
grows back. Replaying 40 minutes of recorded traffic, sudden size changes went
from about 47 a minute to none. That's on the web so far, with the iPhone next in line.

## Honest notes

**The smooth part is the made-up part.** The reports are real, and the motion
between them is an estimate with good manners. That's the right trade for
something you glance at, but it is a trade, and it's why old reports fade and
estimates get labelled.

**The trip planner ignores buses.** You can watch them, tap them and follow them.
It will not suggest you board one. For San Francisco this is a sizeable omission,
and the 38 would like a word.

**Every feature exists twice, again.** Web in TypeScript, iPhone in Swift,
including two copies of the motion engine checked against the same file of
expected values. I complained about this exact tax in the
[[building-showbook|Showbook]] write-up, and then went and paid it in a second
language.

**The schedules expire.** Agencies publish timetables with an end date, so the app
ships with a best-before. Refreshing them is still a chore with my name on it.

**The little cars are fake.** The background traffic is simulated. It's the only
traffic in San Francisco that has never made anyone late.
