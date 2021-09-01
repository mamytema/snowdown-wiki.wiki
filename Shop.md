
***


# General Framework
Shop stuff is stored in Core/Menu/Shop/...\

# Documentation

## Internal Functions
![](https://cdn.discordapp.com/attachments/824691332478926858/882638942225199134/tipsmall.png)\
Better to not use externally out of ../Shop/

### `function getShopItemRequirerments(priceType: string, player: player) -> objects(needsVariable, needsText)`
based on priceType returns hard-coded formats\
note: should be moved

### `function makeShopFrame(player: player, [gui: string] = "snowGunsGUI")`
sets player's metadata tag to gui with size 6, with borders and preset items

### `function makeBasicShop(player: player, tab: string, metadataTag: string)`
`function makeShopFrame` but with extra steps, naming the gui and opening it to player

### `function snowGunsShop(player: player, gui: string)`
opens guns shop to player

### buyItem(player: player, slot: number, item: item)`
buys item and sets it to their toolbar **slot** to the item

## Core Functions

### `function meleeShop(player: player, gui: string)`
opens melee shop to player

### `function perksShop(player: player, gui: string)`
opens perks shop to player

### `function snowGunsShop(player: player, gui: string)`
opens guns shop to player


***

