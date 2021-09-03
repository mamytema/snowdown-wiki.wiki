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