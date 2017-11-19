# How to create your custom weapon?

## Example code: [here](https://github.com/YourSenpaiElite/Deathmatch/blob/master/entities/weapons/weapon_dm_ak47.lua)

## Code

`SWEP.Base = "weapon_dmbase"`

All weapons in DM must derive from weapon_tttbase, directly or indirectly, unless you really know what you're doing. The weapon_dmbase baseclass provides functions that DM expects to be there.

## Required fields

The most important DM-specific bit is:

`SWEP.Kind = WEAPON_ARIFLE`

Every DM weapon must have a Kind specified. It's the category or class the weapon belongs to. You can't carry two weapons of the same Kind, and certain other behavior also depends on type.

The following categories are available:

* WEAPON_MELEE: crowbar, swords, knifes and other things
* WEAPON_PISTOL: small arms like the pistol and the deagle.
* WEAPON_SHOTGUN: shotguns
* WEAPON_SMG: smg
* WEAPON_ARIFLE: assault rifles
* WEAPON_RIFLE: rifles
* WEAPON_NADE: grenades.

Next important thing is:

`SWEP.Available = true`

If this option does not exist in your weapon, it will not be displayed in the weapon shop

Price for your weapon:

`SWEP.Price = 10000`

You can set price to your weapon in weapon shop

Weapon description(only client):

`SWEP.Description = "Some words about a gun."`