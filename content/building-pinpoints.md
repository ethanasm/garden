---
title: Pinpoints
date: 2026-12-29
description: A map of 35,009 chain hotels, who flies where and where the trains go, and the surprisingly philosophical question of where Las Vegas is.
tags:
  - projects
  - typescript
  - maps
  - open-data
---

# Pinpoints

A map that answers one question: I have loyalty to a hotel chain, for
reasons that made sense at the time, so where can I go and be loyal? Pick a
place, filter by chain or brand, and see what's there. It covers Marriott
Bonvoy, Hilton, Hyatt, IHG, Accor, Four Seasons and Rosewood, which comes to
35,009 hotels under 176 brand names. Nobody needs 176 brand names. More than
3,300 of the hotels are Hamptons.

- Site: [pinpoints.ethanasm.me](https://pinpoints.ethanasm.me). It isn't open to the public
  yet, so for now you'll only see the front page.
- Source: [github.com/ethanasm/pinpoints](https://github.com/ethanasm/pinpoints)

## How it came about

Every chain has a perfectly good map of its own hotels, and no interest in
showing you anyone else's. Booking sites show you everybody, but first they'd
like your dates, your party size, and a moment of your time regarding a sale
that ends in eleven minutes.

I wanted the step before all that. Take a region, Tuscany say, with no dates
yet: which of these programs has anything there at all? That's a list and a map.

So it has no ads and no room prices. Prices are what
[[building-vacation-price-tracker|Vacation Price Tracker]] is for, and that app
has a database, a workflow engine and feelings about cabin class. This one is
mostly a folder of files.

**Stack**, for skimmers: TypeScript, Preact and Vite, with MapLibre drawing
OpenFreeMap tiles. The data is a set of files, rebuilt from open sources by weekly
GitHub Actions. A small Cloudflare Worker and database handle signing in. The Google
panel with a hotel's rating and photos stops at 300 requests a day, which
is well inside the free amount. After writing
[[building-mcp-budget-governor|an entire library]] about surprise invoices, I
decided to try not having any.

## Thirty-five thousand hotels, some of them real

The hotels mostly come from [All The Places](https://www.alltheplaces.xyz/), an
open project that collects the chains' own hotel finders every week. It's a
wonderful resource. It is also a photograph of the internet, and sometimes the
internet blinked. One run in December had 1,631 Hiltons. Hilton has rather
more than that.

So the build never trusts one run. It merges months of them, remembers when each
hotel was last seen, and fills in the Marriott brands the scraper skips from
[Overture Maps](https://overturemaps.org/). Merged, those 1,631 Hiltons become
10,044.

Then come the entries that need a bouncer:

* Test records, including the kind whose name politely asks you not to reserve
  it.
* Cruise ships, which are hotels right up until you try to put a pin in one.
* Hotels that haven't opened yet.

And one group that gets in, but only after a wash: hotels in the lovely city of
`${hotelInfo.address.city}`, whose pages were saved before the template was
filled in.

Four Seasons and Rosewood are small enough to be checked by hand, so they are.
Four Seasons lists 144 properties. Three weren't open and one is a boat, which
is how I ended up with 140 and an opinion about boats.

### When is a hotel gone?

The obvious rule is to drop anything not seen for a while. The obvious rule
would have been a massacre. About a fifth of the Hiltons were last seen in one
single run in January 2026, so on some quiet Monday they'd all have hit the age
limit together and two thousand hotels would have vanished before breakfast.

Age alone never removes a hotel now. It has to be missing from several *complete*
runs, because being absent from a broken list isn't evidence of anything. And if
any chain loses more than 10% of its hotels in one refresh, the job refuses to
publish and keeps last week's data. Either the scrape broke or a hotel company
collapsed over the weekend, and both deserve a human look.

## Where is Las Vegas?

I thought the hotels would be the hard part and the places would be a lookup.
Take official boundaries, see which hotels fall inside, done.

The first version found five hotels in Las Vegas.

That's correct, in the way that gets people uninvited from things. Most of the
Strip isn't in the City of Las Vegas. It's in unincorporated Clark County, along
with the fountains, the pyramid and most of the regret. London did worse. The
boundary data has no outline for London at all, so the count there was zero.

It turns out a place is less a polygon than a shared agreement, and the build
now has a rule for each way the agreement breaks:

* **A city includes hotels that say they're in it.** If the address says Las
  Vegas, it's Las Vegas. The county is welcome to write in.
* **Beach hotels can borrow a town.** Some sit so close to the water that the
  map thinks they're in the sea. They take their place names from the nearest
  neighbor that's on dry land.
* **Nobody flies to Maui County.** It's Maui. The official name still works if
  you're searching on behalf of the government.
* **Some of the best places aren't on the official map.** Napa Valley, the French
  Riviera and Lake Tahoe are things people say, not boundaries in the data, so
  there are 136 of those as hand-drawn shapes. Cinque Terre was one of them. It has no
  hotels from any of the seven chains, so it doesn't appear, and good for it.

That makes 19,162 searchable places, including five called Paris and twelve
called Springfield, three of which are in Ohio. Ohio also has a London and a
Paris. Ohio is doing Europe from home.

## The list doesn't need the map

It's a map site, so naturally one of the firmest rules is that it has to work without the
map. The tiles come from a free service that promises no uptime, which is fair,
because I pay it nothing. If it goes down, the pins sit on a blank background
looking brave. If the browser can't do WebGL there's no map at all, and the list
of hotels carries on as though nothing happened.

The same thinking runs through the rest of it. Hotels are split into files by
country, so looking at Tuscany downloads Italy and not the planet. Whatever is
on screen lives in the address bar, so a view can be sent to somebody. And every
place keeps its id forever, even if its last hotel closes, because a shared link
should break before it quietly takes you to a different Springfield.

Seven chains also means seven pin colors. They're deliberately not the chains'
own colors. They were chosen as a set, so that any two can be told apart, with
the common kinds of color blindness too. No logos either. Those belong to people
with legal departments.

## Then I added planes

Once you know where you could stay, the next question is how you'd get there. So
there's now a [Flights side](https://pinpoints.ethanasm.me/?fly). Pick an airport
to see who flies where, pick an airline to see its whole map, or type a route and
see who flies it and about how often. Then go back to the hotels at the other
end, which was the point.

Schedules cost money, and I've covered how I feel about that. Planes, on the
other hand, announce themselves to anyone with an antenna.
[adsb.lol](https://www.adsb.lol/) collects those signals from volunteers and
publishes the lot, about 4 GB for each day. Every Tuesday a job reads the
week and works out who took off from where and landed where. It comes to about
17,000 routes, 426 airlines and 2,250 airports. Nobody is quoted a price.

Planes turn out to be unreliable narrators:

* **SkyWest is four airlines in a trench coat.** Its planes fly as United Express,
  Delta Connection, American Eagle and Alaska. You can't buy a ticket on SkyWest,
  so each flight counts as the airline that sold it.
* **Not every flight is a route.** One day in December, planes bound for Redmond,
  Oregon landed in Portland instead and hopped over later. For a short while
  the site believed United flew Portland to Redmond. Now an airline has to be
  tracked going both ways, several times, before it gets a line on the map.
* **Some do only go one way.** Aeroméxico flies Seoul to Mexico City nonstop, but not
  back. That one gets to stay.

I checked a week in October against what US airlines reported to the government.
The site had 98% of their routes. About 1% of what it showed was wrong, mostly planes
being moved around with nobody aboard to ask.

## Then, inevitably, trains

There's a [Trains side](https://pinpoints.ethanasm.me/?train) now too. Pick a city to
see everywhere a direct train goes, sorted by how long you'd be sitting down. Pick a
route and you get every train of the day, with its stops. If nothing runs direct, it
looks for a trip with one change. And it shows the plane beside the train, so they can
settle it between themselves.

Railways publish their timetables, free, which after the airlines felt like a trap.
It covers long-distance trains in 23 countries: 72 companies, about 4,900 towns and
93,000 trains a week. The files had some views of their own:

* **One train, two names.** Several times a day, Paris to Strasbourg is listed as a
  German ICE and a French TGV, leaving in the same minute and arriving in the same
  minute. I counted them twice, then once.
* **Vancouver is not Vancouver.** Amtrak's file put Vancouver, Washington on the clock
  of Vancouver, Canada. Trains went back in time there, then got a
  whole extra day to make up for it.
* **Treviso had moved.** One Italian file puts its station 5 km east of the
  town. I moved it back.

South Korea's timetable is a copy from November 1 that nobody has updated, so every
result from it says so.

## Honest notes

**The flights aren't a timetable.** They're flights that were seen. Where few
volunteers are listening, such as much of China and Africa, some are missing, and
those airports say so.

**The trains are a timetable,** which has never stopped a train from being late. A country
that isn't covered says there's no timetable for it, not that it has no trains.

**Some of these hotels may not be there.** The price of never deleting a hotel
on a hunch is keeping a few that have closed or changed flags, mostly those
January Hiltons. Anything not confirmed in the last 60 days says so. Check
before you drive to one.

**It hasn't been tested on an actual phone.** Every change runs in the engines
behind Chrome, Safari and Firefox, and it has been through an iPhone simulator.
Real thumbs are, for now, a matter of faith.

**It isn't affiliated with any hotel company, airline or railway,** which should be clear from the
tone.

**One hotel isn't there, because it isn't anywhere yet.** The Regent Kuala Lumpur
has a page, a name and a city. It opens in 2027, and it can have a pin then.
