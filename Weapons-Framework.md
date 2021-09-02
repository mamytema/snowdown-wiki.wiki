# Framework

as in general the framework structure of the entire Weapons/ is quite poor, needing a lot of improvements but here are all the effects/functions


***

# Damage

## Effects

### `effect deal %number% damage to [the] %player1% caused by %player2% with [%text1%][( and|,| with)] [%text2%]
each variable and what it means:\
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

