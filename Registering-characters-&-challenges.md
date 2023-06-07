To keep track of the completion marks of a character you must first register them using the `UnlockAPI.Library.RegisterPlayer` function. The same applies for challenges, however this time using the `UnlockAPI.Library.RegisterChallenge` function.

### RegisterPlayer function
`UnlockAPI.Library:RegisterPlayer(modName, characterName)`
* `modName` : Name of the mod, as specified in `core.lua`
* `characterName` : Name of the character, specified in `players.xml` (or their display name). For tainted characters you must also add "t." at the start of their name (ex. to keep track of tainted Isaac's completion marks `characterName` must be `"t.Isaac"` instead of `"Isaac"`).


***

If your player has a name that is already used by the game (for example a d-side character might also use the name Isaac), you can create a display name for this character, to correctly save their data.

### RegisterDisplayName function
`UnlockAPI.Library:RegisterPlayer(playerName, playerType)`
* `playerName` : "Display name" of the player, also used in RegisterPlayer
* `playerType` : The player's PlayerType.

***

### RegisterChallenge function
`UnlockAPI.Library:RegisterChallenge(modName, challengeName, finalStage, achievementGfx)`
* `modName` : Name of the mod, as specified in `core.lua`
* `characterName` : Name of the challenge, the same as the one in `challenges.xml`
* `finalStage` : The final stage of the challenge. (ex. Pitch BLack ends at Depths II, so `finalStage` will be `LevelStage.STAGE3_2`).
* `achievementGfx` : The spritesheet for the unlock paper that appears when the challenge is completed, start with `"!!NOPAPER!!"` to show text, leave nil to show nothing.