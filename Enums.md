## RequirementType
To lock achievements behind certain bosses you must use the RequirementType enum (`UnlockAPI.Enums.RequirementType`). It consists of bitmasks you can combine to create unlock combinations.

#### Values
* `MOMSFOOT`
* `MOMSHEART`
* `ISAAC`
* `SATAN`
* `LAMB`
* `BLUEBABY`
* `BOSSRUSH`
* `HUSH`
* `MEGASATAN`
* `MOTHER`
* `WITNESS `
* `BEAST`
* `DELIRIUM `
* `GREED`
* `HARDMODE`
* `TAINTED`

#### Examples:
To lock something behind Mom's Heart you would do:

`UnlockAPI.Enums.RequirementType.MOMSHEART`

To lock something behind Isaac AND Blue Baby you would do:

`UnlockAPI.Enums.RequirementType.ISAAC | UnlockAPI.Enums.RequirementType.BLUEBABY`

To lock something behind Greedier mode completion you would do:
`UnlockAPI.Enums.RequirementType.GREED | UnlockAPI.Enums.RequirementType.HARDMODE`

To lock something behind hard-mode Hush, Satan and Mega Satan you would do:

`UnlockAPI.Enums.RequirementType.HARDMODE | UnlockAPI.Enums.RequirementType.HUSH | UnlockAPI.Enums.RequirementType.SATAN | UnlockAPI.Enums.RequirementType.MEGASATAN`

## ModCallbacksCustom
The mods custom callbacks, can be bound through `[mod reference].AddCallback`.

#### Values

* `MC_PRE_LOCKED_ENTITY_SPAWN` : `(entityType, entityVariant, entitySubType)`, `entityType`

Behaves the same as [`MC_PRE_ENTITY_SPAWN`](https://wofsauge.github.io/IsaacDocs/rep/enums/ModCallbacks.html?h=modcallback#mc_pre_entity_spawn) and gets called before a locked entity gets spawned. Optional argument is the entity's type.

* `MC_POST_LOCKED_ENTITY_INIT_LATE` : `(entity)`, `entityType`

Gets called after the locked entity has been initialized, on `MC_POST_RENDER`. Returning any value won't have any effect. Optional argument is the entity's type.

* `MC_UNLOCK_COLLECTIBLE/MC_UNLOCK_CARD/MC_UNLOCK_TRINKET/MC_UNLOCK_ENTITY/MC_UNLOCK_CUSTOMENTRY/MC_UNLOCK_TAINTED` : `(achievementData)`, `achievementId`

Gets called when you complete the specified unlock. `achievementId` is the `collectibleType`, `cardId`, `trinketType`, `entityType`, `customEntryName` and `taintedPlayerType` respectively. `achievementData` is structured as seen in [`register.lua`](https://github.com/dsju/unlockapi/blob/main/library/register.lua)

* `MC_BEAT_REQUIREMENT` : (`player`, `requirementId`), `requirementId`

Gets called when a specific boss/unlock is completed (ex. unlocking a tainted or beating boss rush/a quest boss etc.). Will **NOT** work if the optional argument is a combinations of bosses. **Can** be used with `UnlockAPI.Enums.RequirementType.HARDMODE` to only be triggered when hard-mode is enabled.

* `MC_PRE_CHANGE_PICKUP_COLLECTIBLE/MC_PRE_CHANGE_PICKUP_TRINKET/MC_PRE_CHANGE_PICKUP_CARD` : `(pickup, collectibleType/trinketType/cardId)`, `collectibleType/trinketType/cardId`

Gets called before a locked pickup is changed. Return true to not reroll the pickup.

* `MC_PRE_CHANGE_HELD_COLLECTIBLE/MC_PRE_CHANGE_HELD_TRINKET/MC_PRE_CHANGE_HELD_CARD` : `(player, collectibleType/trinketType/cardId)`, `collectibleType/trinketType/cardId`

Gets called before a locked item that the player has is rerolled. Useful for ex. character-specific items that must be unlocked to appear in-game. Return true to not reroll the pickup.