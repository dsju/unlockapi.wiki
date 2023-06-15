## Collectibles, trinkets and cards
To create unlocks you must use the `UnlockAPI.Library.RegisterCollectible, UnlockAPI.Library.RegisterTrinket, UnlockAPI.Library.RegisterCard` functions.

### RegisterCollectible/RegisterTrinket/RegisterCard functions
`UnlockAPI.Library:RegisterCollectible(playerUnlockName, collectibleType, unlockRequirements, achievementGfx)`

`UnlockAPI.Library:RegisterTrinket(playerUnlockName, trinketType, unlockRequirements, achievementGfx)`

`UnlockAPI.Library:RegisterCard(playerUnlockName, cardId, unlockRequirements, achievementGfx)`
* `playerUnlockName` : Name of the character that completes the unlock, specified in `players.xml` (or their display name). For tainted characters you must also add "t." at the start of their name (ex. to keep track of tainted Isaac's completion marks `characterName` must be `"t.Isaac"` instead of `"Isaac"`).
* `collectibleType`/`trinketType`/`cardId` : The id of the collectible/trinket/card that is being locked.
* `unlockRequirements` : The requirements for the unlock to be completed (see [RequirementType](https://github.com/dsju/unlockapi/wiki/Enums#requirementtype))
* `achievementGfx` : The spritesheet for the unlock paper that appears when unlocked, start with `"!!NOPAPER!"` to show text, leave nil to show nothing.

## Entities and custom entries
They player can also register "locked" entities that trigger [custom callbacks](https://github.com/dsju/unlockapi/wiki/Enums#modcallbackscustom) when they spawn and create custom entries that do nothing but [can manually be checked if they are unlocked or not]()

### RegisterEntity function
`UnlockAPI.Library:RegisterEntity(playerUnlockName, entityType, entityVariant, entitySubType, unlockRequirements, achievementGfx)`
* `playerUnlockName` : Name of the character that completes the unlock, specified in `players.xml` (or their display name). For tainted characters you must also add "t." at the start of their name (ex. to keep track of tainted Isaac's completion marks `characterName` must be `"t.Isaac"` instead of `"Isaac"`).
* `entityType` : The id of the entity
* `entityVariant` : The variant of the entity, leave nil to ignore
* `entitySubType` : The subtype of the entity, leave nil to ignore
* `unlockRequirements` : The requirements for the unlock to be completed (see [RequirementType](https://github.com/dsju/unlockapi/wiki/Enums#requirementtype))
* `achievementGfx` : The spritesheet for the unlock paper that appears when unlocked, start with `"!!NOPAPER!!"` to show text, leave nil to show nothing.

***

### RegisterCustomEntry function
`UnlockAPI.Library:RegisterCustomEntry(playerUnlockName, entryName, unlockRequirements, achievementGfx)`
* `playerUnlockName` : Name of the character that completes the unlock, specified in `players.xml` (or their display name). For tainted characters you must also add "t." at the start of their name (ex. to keep track of tainted Isaac's completion marks `characterName` must be `"t.Isaac"` instead of `"Isaac"`).
* `entryName` : Name of the entry, should be distinct (ex. `"MyModShawnBeatsHush"`)
* `unlockRequirements` : The requirements for the unlock to be completed (see [RequirementType](https://github.com/dsju/unlockapi/wiki/Enums#requirementtype))
* `achievementGfx` : The spritesheet for the unlock paper that appears when unlocked, start with `"!!NOPAPER!!"` to show text, leave nil to show nothing.

## Tainted characters
You can lock tainted characters behind the closet in Home using the RegisterTaintedCharacter function

### RegisterTaintedCharacter function
`UnlockAPI.Library:RegisterTaintedCharacter(playerName, taintedPlayerName, taintedPlayerSpritesheet, achievementGfx)`
* `playerName` : Name of the character that unlocks the tainted (same as the one specified in players.xml)
* `taintedPlayerName` : Name of the tainted character (the same as the one specified in players.xml)
* `taintedPlayerSpritesheet` : Path to the spritesheet of the tainted character (eg. /gfx/characters/character_001_isaac.png)
* `achievementGfx` : The spritesheet for the unlock paper that appears when unlocked, start with `"!!NOPAPER!!"` to show text, leave nil to show nothing.

