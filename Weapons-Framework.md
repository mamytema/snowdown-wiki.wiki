# Framework

as in general the framework structure of the entire Weapons/ is quite poor, needing a lot of improvements but here are all the effects/functions


***

# Damage

## Effects

[`condition %player% {has|has(n't| not)} scope[d]`](https://github.com/mamytema/snowdown-wiki/wiki/Player#effect-make-player-scopeunscopeing)

`effect deal %number% damage to [the] %player1% caused by %player2% with [%text1%][( and|,| with)] [%text2%]`

each variable and what it means:
* %number%: damage in health points
* %player1%: victim of attack
* %player2%: attacker
* %text1%: death message or death reason (formats to: ATTACKER <DEATH MESSAGE> VICTIM)
* %text2%: rewards for attacker which can be:
    + "ranged kill"
    + "melee kill"
    + "snownade kill"
    + "headshot"
    + "gatling gun kill"
    + "mine kill"
    + "poison mine kill"
    + "impact grenade kill"

`effect kill rewards [depending on] %text% to %player%`

gives kill reward %text% to player\
%text% being one of these:
+ "ranged kill"
+ "melee kill"
+ "snownade kill"
+ "headshot"
+ "gatling gun kill"
+ "mine kill"
+ "poison mine kill"
+ "impact grenade kill"

![](https://cdn.discordapp.com/attachments/824691332478926858/882648677531910264/small.png)\
Internal effect to be used only by Damage.sk from AssetsDamage.sk. Use outside is not recommended

## Functions

`function checkPlayerKillstreak(victim: player, attacker: player)`

resets victim's killstreak to 0\
adds 1 death to victim\
does calculations to victims best kill streak\
runs `function respawnPlayerWithoutTeleporting()` on the attacker if killstreak is divisible

![](https://cdn.discordapp.com/attachments/824691332478926858/882648677531910264/small.png)\
Internal function to be used only by Damage.sk from AssetsDamage.sk. Use outside is not recommended

`function sendDeathMessage(victim: player, attacker: player, message: string)`
sends death message to everyone with specific setting on

# Perks
Recently rewritten in an event-based style, the Perks skript allows easy managment and addition of new perks. The main magic happens in `Weapons/Perks/!Perks.sk` with the custom event `on perk use:`

## Events
`on perk use:`

Called whenever a perk is used. The event is called when you right click non edible items, or consume an edible item if the custom nbt tag "Perk" is set.
It calls with the following event-specific data expressions:

* `event-item` - the clicked item

* `event-perk` - the name of the perk

* `event-block` - the clicked block, if there is one

It calls with the following event-values:

* `player` - the player

## Functions

A perk specific function, for now is

`removeHealingEffects(player: player)`

This is used to remove the Medkit and Bandage healings from the player

## Registering a new perk

To register a new perk the following code is added to that perk's file:

```vb
event "perkPerkNameUsed":
	patterns: 
		perk perk name use
	event-values: player
```

This will create a new event `on perk perk name use:` for a perk called "PerkName"

## Coding the perk

Adding the logic to the perk is also straight forward:

```vb
on perk perk name use:
	event is not cancelled
	# perk actions
```

## Accessing data

Accessing the event-specific data from perk events happens by adding the following code:

For e.g. `event-item`

```vb
expression event-item:
	return type: item type
	usable in:
		custom event "perkPerkNameUsed"
	get:
		return event.getData("item")
```

## Canceling the event

Cancelling an `on perk use` event won't apply cooldown to the item if there is one and will also not perform the perk action.

## Perk NBT Values
* `ItemCooldown` - cooldown for use in ticks. E.g. 20 is 1 second
* `Perk` - the name of the perk. E.g. "Snownade"
* `Value` - TODO _soon_ - will be used as value for the perk

### Using NBT Values in the event

This will be used for Value mainly

```vb
expression event-value:
	return type: number
	usable in:
		custom event "perkPerkNameUsed"
	get:
		return (tag "Value" of nbt of event.getData("item")) ? 0
```