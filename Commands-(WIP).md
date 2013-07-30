ulx restrict [type] [item] [groups]<br/>
_Separate the groups with spaces.  Types are restricted to the list mentioned in the Features._

ulx unrestrict [type] [item] [groups]<br/>
_Same as above._

ulx setlimit [type] [group] [number]<br/>
_Only supports one group at a time.  You can use -1 to set it back to the default sbox limit._

ulx loadoutadd [group] [weapons]<br/>
_Separate the groups with spaces.  First weapon listed is the one the player will spawn with._<br/>
_Example:  ulx loadoutadd superadmin weapon_physgun weapon_crowbar_

ulx loadoutremove [group] [weapons]<br/>
_Same as above._<br/>

ulx print [limits/restrictions/loadouts/all]<br/>
_Prints loadouts, restrictions, limits, or all into your console.  This is temporary to make up for not having a menu._

xgui_urs<br/>
_Gives access to the XGUI URS menu._

ulx_echours [0/1]<br/>
_Decides whether to echo URS commands silently or not.  (1=Yes, 0=No)_

ulx_urs_weaponpickups [0/1/2]<br/>
_0=Disabled, 1=Include with swep restrictions, 2=Separate restrictions (pickups)_