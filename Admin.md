# General Framework
Admin stuff is stored in Core/Menu/Admin/...
Majority of features comes from: **vanish**
Vanish uses metadata tags: "vanished" & "hardVanished" they are either **true**, or **<none>**

# Documentation

## Conditions

### `condition <player> is{n't| not} (soft|silent) vanished`
checks metadata tag "softVanished" of player

### `condition <player> is{n't| not} (hard|normal) vanished`
checks if the player is fully vanished or "hard vanished"
does it by checking metadata tag "hardVanished" of the player

## Effects

### `effect make <player> hard vanish`

![](https://cdn.discordapp.com/attachments/824691332478926858/882635510533718056/tipsmall.png)\
modifies **both** "hardVanished" & "vanished" metadata tags of player to **true**, keep that in mind
