# Framework

as in general the framework structure of the entire Weapons/ is quite poor, needing a lot of improvements but here are all the effects/functions


***

# Damage

## Effects

### [`condition %player% {has|has(n't| not)} scope[d]`](https://github.com/mamytema/snowdown-wiki/wiki/Player#effect-make-player-scopeunscopeing)

### `effect deal %number% damage to [the] %player1% caused by %player2% with [%text1%][( and|,| with)] [%text2%]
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

### `effect kill rewards [depending on] %text% to %player%`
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

### `function checkPlayerKillstreak(victim: player, attacker: player)`
resets victim's killstreak to 0\
adds 1 death to victim\
does calculations to victims best kill streak\
runs `function respawnPlayerWithoutTeleporting()` on the attacker if killstreak is divisible

![](https://cdn.discordapp.com/attachments/824691332478926858/882648677531910264/small.png)\
Internal function to be used only by Damage.sk from AssetsDamage.sk. Use outside is not recommended

### `function sendDeathMessage(victim: player, attacker: player, message: string)`
sends death message to everyone with specific setting on
