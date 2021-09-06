# Framework
Assets is a folder in Core and has a lot of useful skripts

# Spawn.sk

## Options

`option testing = false` (by default `false`)
if `true` prevents the check of spawn region\
by default false, should only be changed in testing

## Conditions

`condition %location% is (at|in) spawn`

![](https://cdn.discordapp.com/attachments/824691332478926858/882648677531910264/small.png)\
will always return true if `option testing` is `true`\
\
returns true if location is in region *spawn*

## Functions

`function respawnPlayer(player: player), [penalty: boolean] = true)`

 * Respawns player resetting majority of their statistics, runs `function removeMine`\
resets killstreak, snow and other stuff\
if **penalty** is `false`, it will not add 1 death to player, if `true` (by default), it will

`function respawnPlayerWithoutTeleporting(player: player)`

 * Resets players inventory and tools (armor too)

# Spread.sk
## Functions
`function vectorInsideUnitSphere() :: vector:`

 * Gets a random vector from a sphere. Used in the spread(...) function for calculations

`function vectorInsideUnitDome() :: vector:`

 * Gets a random vector from a dome (half sphere). Used in explosions e.g. Snownade for calculations

`function spread(dir: vector, spread: number) :: vector:`

 * Used when shooting to create spread/innacuracy in the shots. Accepts a direction and a max offset degree as parameters

# Toasts.sk
## Effects
```vb
effect send {task|challenge|goal} toast titled %string%[( with|,| and) desc[ription] %-string%] [and] with icon %itemtype% [to %-players%]:
```

Used to send an achievement toast popup to a player. There are 3 different types: Task, Challenge, and Goal, each having its own hardcoded into MC message, color and/or sound. The title will be the displayed text. Description won't be visiable to the player unless they open their achievements MC tab in the correct momeny. Icon will be the displayed icon and the last optional parameter is the player this will be sent to

# Bossbar.sk

##Effects

`effect send bossbar %string% to %player% for %timespan%:`

Send a bossbar to a player for specific duration. The string will be the displayed text. The value of the bossbar will gradually decrease to 0 in the duration of the given timespan.

![](https://cdn.discordapp.com/attachments/824691332478926858/882648677531910264/small.png)
 * Currently the bossbar is hardcoded to be blue
 * Currently only one bossbar is supported per player



`effect (stop|clear|remove) bossbar of %player%:`

Clears the bossbar being shown to the player