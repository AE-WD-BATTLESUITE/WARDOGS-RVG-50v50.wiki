# Why the rules are what they are

Every rule in this thing exists becuase somthing went wrong first. This is the reasoning,
kept out of the readme so the readme can stay about using it.

## Never move a settled player mid match

The one that matters. Every other autobalancer I've seen picks somebody at random and
teleports them to the other team, mid firefight, mid objective. It works exactly once.
That player leaves, and so does everybody who watched it happen.

So: balance by placing NEW people on the lighter side. Somebody who is just playing is
never touched. The only exception is a match boundary, when everybody is respawning anyway
and nobody is mid fight.

Its slower. It also dosent cost you the player.

## The round it starts on is left alone

If it reshuffled the match that was allready running when you installed it, youd uninstall
it the same evening and youd be right to. It writes everyone down as settled on its first
look and starts working at the next map change.

## It remembers across a restart

State goes to disk every couple of seconds. Without that, restarting the balancer looks
identical to starting it fresh, so it would decide nobody is settled and rearrange a live
match.

**This one was a real bug, found by stress testing.** An empty or half finished player list
from the game API was being read as "everyone left", wich wiped its memory and then re
placed the entire server mid match. On a 40 v 18 server a single bad response moved ten
settled players. Absent players now keep their place for five minutes, so a blip cant do
that.

Free bonus: leaving and rejoining to get onto the stacked side now reads as a switch and
gets bounced.

## The closed door

A settled player who switches sides THEMSELVES gets put back, but only if they jumped onto
a side thats full or allready heavier than the tolerance. Jumping to the lighter side is
allways allowed, becuase somebody volenteering to even it up is doing your job for you.

Note it only ever fires on somebody who moved themselves. Thats what keeps the no mid match
moves promise honest.

## Clans stay together, but only if its cheap

This is the most arguable rule in the tool and the criticism is fair: keeping a twenty man
clan together puts twenty coordinated players on one side.

The answer is that its a prefrence, not an override. It yields to the cap and to the gap,
so a clan can never push a side past either. And people leaving becuase they got split up
from their mates costs you more than a few points of imbalance does.

If you disagree, `clanGrouping: false`.

## Why 40% and not somthing else

The rescue fires when the small side drops under 40% of the server. Raw player gap is
useless for this, becuase a gap of 10 means somthing very different at 100 players than at
30.

The number came from four real matches judged by eye: 59v48 fine, 40v30 fine, 40v25 not
fine, 45v23 not fine. As a share of the server on the small side thats 44.9 / 42.9 / 38.5 /
33.8, so the line sits between 42.9 and 38.5. Forty is the clean number in the middle.

Then it got checked against **344,000 real kills** from live servers, and heres the honest
result: **there is no cliff.** The bigger teams share of the kills climbs smoothly from
50.3% at even teams to 64.3% at three to one, with no kink anywhere. At 40v25 the smaller
team still takes 41.6% of the kills.

So 40% is a judgement call, not a discovery. Its consistent with real matches and nothing
in the data argues against it, but no amount of data will tell you where the line "should"
be, becuase the underlying relationship dosent have one.

Worth knowing: for two teams, every scale invariant way of writing this is the same number
in different clothes. Small side at 40% == big side is 1.5x bigger == a Lanchester square
law power ratio of 2.25. Picking a different model dosent change anything, only the line
does.

## Why it needs a server people are joining

It balances by placing arrivals. On a busy box thats invisible and the teams just stay
even. On a dead box it has almost nothing to work with, and a collapse only gets fixed by
the next map change.

Checked this too. From a 45 v 23: busy server back to even inside ten minutes, a trickle of
one join every forty seconds took about thirty, nobody joining at all stayed 45 v 23 until
the map changed.

Thats the honest limit of the approach, and its why `rescue` exists as a last resort.
