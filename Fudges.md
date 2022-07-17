# Fudge Overview
Fudges are a system specific item.

## Who
The who can be the GM, a player (by extension all actors associated with them), or a player actor.

## What
What are system specific roll types (Ex: 5e has Skill Roll, Ability Save, Ability Test, etc...) or a raw dice roll

## How
Is a fudge formula

# Fudge State
A defined fudge is stored as a flag in the object it is associated with:
* GM = As a flag called fudges in a GM User object (can be multiple)
* Player = As a flag called fudges in the User object
* Actor = As a flag called fudges in the Actor object