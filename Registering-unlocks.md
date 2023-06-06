## RequirementType
To lock achievements behind certain bosses you must use the RequirementType enum (`UnlockAPI.Enums.RequirementType`). It consists of bitmasks you can combine to create unlock combinations.

### Examples:
To lock something behind Mom's Heart you would do:

`UnlockAPI.Enums.RequirementType.MOMSHEART`

To lock something behind Isaac AND Blue Baby you would do:

`UnlockAPI.Enums.RequirementType.ISAAC | UnlockAPI.Enums.RequirementType.BLUEBABY`

To lock something behind hard-mode Hush, Satan and Mega Satan you would do:

`UnlockAPI.Enums.RequirementType.HARDMODE | UnlockAPI.Enums.RequirementType.HUSH | UnlockAPI.Enums.RequirementType.SATAN | UnlockAPI.Enums.RequirementType.MEGASATAN`

etc.

###Registering unlocks