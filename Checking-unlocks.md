You can use these functions to check if the player has unlocked specific things:

### IsTaintedUnlocked function
`UnlockAPI.Library:IsTaintedUnlocked(playerName): bool`
* `playerName` : Name of the tainted/regular character.

***

### IsCollectibleUnlocked function
`UnlockAPI.Library:IsCollectibleUnlocked(collectibleType): bool`
* `collectibleType` : The collectible's id.

***

### IsTrinketUnlocked function
`UnlockAPI.Library:IsTrinketUnlocked(trinketId): bool`
* `trinketId` : The trinket's type.

***

### IsCardUnlocked function
`UnlockAPI.Library:IsCardUnlocked(card): bool`
* `card` : The id of the card (the one returned by [`Isaac.GetCardIdByName`](https://wofsauge.github.io/IsaacDocs/rep/Isaac.html?h=getcard#getcardidbyname))

***

### IsEntityUnlocked function
`UnlockAPI.Library:IsEntityUnlocked(type, variant, subtype): bool`
* `type` : Type of the entity
* `variant` : Variant of the entity, nil to ignore
* `subtype` : SubType of the entity, nil to ignore

***

### IsCustomEntryUnlocked function
`UnlockAPI.Library:IsCustomEntryUnlocked(name): bool`
* `name` : Name of the custom entry