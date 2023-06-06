# Registering characters & challenges
To keep track of the completion marks of a character you must first register them using the `UnlockAPI.Library.RegisterPlayer` function. The same applies for challenges, however this time using the `UnlockAPI.Library.RegisterChallenge` function.

### RegisterPlayer function
`UnlockAPI.Library:RegisterPlayer(modName, characterName)`
* `modName` : Name of the mod, as specified in `core.lua`
* `characterName` : Name of the character, specified in `players.xml`. For tainted characters you must also add "t." at the start of their name (ex. to keep track of tainted Isaac's completion marks `characterName` must be `"t.Isaac"` instead of `"Isaac"`).

### RegisterChallenge function
`UnlockAPI.Library:RegisterChallenge(modName, challengeName, finalStage)`
* `modName` : Name of the mod, as specified in `core.lua`
* `characterName` : Name of the challenge, the same as the one in `challenges.xml`
* `finalStage` : The final stage of the challenge. (ex. Pitch BLack ends at Depths II, so `finalStage` will be `LevelStage.STAGE3_2`).