# Info
All custom conditions/properties/effects/functions related to player **data** and management


# Documentation

## Properties

### `GET` `SET` `ADD` `REMOVE` `player property snow` -> number 
player's ammo

### `GET` `player property snow` -> number **[PLACEHOLDER]**
returns player's max snow

![](https://cdn.discordapp.com/attachments/824691332478926858/882638942225199134/tipsmall.png)\
always returns 100

### `GET` `SET` `offline player property tool [slot] %number%` -> item
%number% being
1. SnowGuns
2. Melees
3. Perks\
anything apart from that will return nothing

### `GET` `SET` `ADD` `DELETE` `offline player property %string% statistic` -> number
returns/changes variable %string%

### ~`GET` `SET` `ADD` `DELETE` `player property kills` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property (top|best) killstreak` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property deaths` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property [current] killstreak` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property (ranged|gun) kills` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property (melee|sword|knife) kills` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property (grenade|snownade) kills` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property (furthest|longest) [sniper] kill` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property headshot[s]) [kills]` -> number~

### ~`GET` `SET` `ADD` `DELETE` `player property total damage` -> number~

## Conditions
(more in depth: Weapons Framework)
### `condition %player% {has|has(n't| not)} scope[d]`
returns true/false based on condition

## Effects

### `effect make %player% {scope|unscope}[ing]`
makes player loose the virtual pumpkin thus making player unscope

## Functions

### `function getGear(player: player)` -> items
returns player's tool player's offhand tool, player's helmet, chestplate, leggings and boots in this order\
![](https://cdn.discordapp.com/attachments/824691332478926858/882648677531910264/small.png)\
does not return players toolbar only player's held and equipped items\
for such function look into [this property](https://github.com/mamytema/snowdown-wiki/wiki/Player#get-set-offline-player-property-tool-slot-number---item)

## Useful function links

### [`function respawnPlayer(player: player), [penalty: boolean] = true)`](https://github.com/mamytema/snowdown-wiki/wiki/Assets#function-respawnplayerplayer-player-penalty-boolean--true)

