You can use these functions to check if the player has unlocked specific things:

### IsTaintedUnlocked function
`UnlockAPI.Library:IsTaintedUnlocked(playerName)`
* `playerName` : Name of the tainted/regular character.

***

### IsCollectibleUnlocked function
`UnlockAPI.Library:IsCollectibleUnlocked(collectibleType)`
* `collectibleType` : The collectible's id.

***

### IsTrinketUnlocked function
`UnlockAPI.Library:IsTrinketUnlocked(trinketId)`
* `trinketId` : The trinket's type.

***

### IsCardUnlocked function
`UnlockAPI.Library:IsCardUnlocked(card)`
* `card` : The id of the card (the one returned by [`Isaac.GetCardIdByName`](https://wofsauge.github.io/IsaacDocs/rep/Isaac.html?h=getcard#getcardidbyname))

***

### IsEntityUnlocked function
`UnlockAPI.Library:IsEntityUnlocked(type, variant, subtype)`
* `type` : Type of the entity
* `variant` : Variant of the entity, nil to ignore
* `subtype` : SubType of the entity, nil to ignore

***

### IsCustomEntryUnlocked function
`UnlockAPI.Library:IsCustomEntryUnlocked(name)`
* `name` : Name of the custom entry