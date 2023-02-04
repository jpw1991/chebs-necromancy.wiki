# Neckro Gatherer Pylon

Image | Name | Made with | Internal Name
--- | --- | --- | ---
![](img/chebgonaz_neckrogathererpylon_icon.png) | Neckro Gatherer Pylon | Hammer | `ChebGonaz_NeckroGathererPylon`

**Requires**

- 24 NeckTail
- 15 Stone
- 1 Surtling Core

## Description

The Neckro Gatherer Pylon is a utility structure that spawns Neckro Gatherers from Neck Tails that you put inside it. Every 60 seconds a tail is consumed and a Neckro comes out.

## Neckro Gatherer

The Neckro Gatherer is an undead neck with a container on its back that wanders around picking up items off the floor. When its box is full, it will find the nearest container (any container) with room and walk to it, drop off the items, then keep looking.

## Known Problems

- Can't be killed
	+ The Container component on the minion prevents the usual method of dispatching a minion, with a Butcher Knife, from working. As such the Tameable component is not added and a different solution is needed. As of 1.6.2 there is a command to kill all of them: `chebgonaz_killallneckros`.
- Dumb AI
	+ Necks are very cute but have stupid AI. Maybe a skeleton gatherer should be used instead.