
***


# General Framework
Admin stuff is stored in Core/Menu/Admin/...\
Majority of features comes from: **vanish**\
Vanish uses metadata tags: "vanished",  & "hardVanished" they are either **true**, or **<none>**

# Documentation

all conditions/effects stored in Admin/Vanish.sk

## Conditions

### `condition %player% is{n't| not} (soft|silent) vanished`
checks metadata tag "softVanished" of player

### `condition %player% is{n't| not} (hard|normal) vanished`
checks if the player is fully vanished or "hard vanished"\
does it by checking metadata tag "hardVanished" of the player

### `condition %player% is{n't| not} vanished`
checks if the player is vanished at all
this is preferred way of knowing if player is hard vanished or soft vanished\
![](https://cdn.discordapp.com/attachments/824691332478926858/882638942225199134/tipsmall.png)\
instead of checking both soft & hard vanish conditions you should use this instead

## Effects

### `effect make %player% hard vanish`
![](https://cdn.discordapp.com/attachments/824691332478926858/882638942225199134/tipsmall.png)\
leave message is **HARDCODED** any changes to system leave message will not apply here\
\
makes the player vanish fully, sending a leave message, removing from scoreboard **visually**, prevents player from sending messages\

### `effect make %player% hard unvanish`
![](https://cdn.discordapp.com/attachments/824691332478926858/882638942225199134/tipsmall.png)\
join message is **HARDCODED** any changes to system join message will not apply here\
\
makes the player re-appear, also sending a join message

### `effect make %player% (soft|silent) vanish`
hides you from players

### `effect make %player% (soft|silent| unvanish`
makes you show up again to everyone

## Functions

### `function allVanishedAdmins(player: player)`
sends all vanished admin message reminder to player
### `function sendAllVanishedAdminsToAdmins()`
runs `function allVanishedAdmins(player: player)` to all admins with permission `vanish.see`
***

