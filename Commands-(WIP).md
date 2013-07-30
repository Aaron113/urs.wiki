* <a href="#restrict">restrict</a>
* <a href="#unrestrict">unrestrict</a>
* <a href="#setlimit">setlimit</a>
* <a href="#loadoutadd">loadoutadd</a> 
* <a href="#loadoutremove">loadoutremove</a>
* <a href="#print">print</a> 
* <a href="#xgui">xgui_urs</a> 
* <a href="#echo">ulx_echours</a> 
* <a href="#pickups">ulx_urs_weaponpickups</a>

***

<a name="restrict"></a>ulx restrict [type] [item] [groups]<br/>
_Separate the groups with spaces.  Types are restricted to the list mentioned in the Features._

Example:  ulx restrict swep weapon_ak47 admin
***

<a name="unrestrict"></a>ulx unrestrict [type] [item] [groups]<br/>
_Same as above._

***

<a name="setlimit"></a>ulx setlimit [type] [group] [number]<br/>
_Only supports one group at a time.  You can use -1 to set it back to the default sbox limit._

***

<a name="loadoutadd"></a>ulx loadoutadd [group] [weapons]<br/>
_Separate the groups with spaces.  First weapon listed is the one the player will spawn with._<br/>
_Example:  ulx loadoutadd superadmin weapon_physgun weapon_crowbar_

***

<a name="loadoutremove"></a>ulx loadoutremove [group] [weapons]<br/>
_Same as above._<br/>

***

<a name="print"></a>ulx print [limits/restrictions/loadouts/all]<br/>
_Prints loadouts, restrictions, limits, or all into your console.  This is a tool used for debugging._

***

<a name="xgui"></a>xgui_urs<br/>
_Gives access to the XGUI URS menu._

***

<a name="echo"></a>ulx_echours [0/1]<br/>
_Decides whether to echo URS commands silently or not.  (1=Yes, 0=No)_

***

<a name="pickups"></a>ulx_urs_weaponpickups [0/1/2]<br/>
_0=Disabled, 1=Include with swep restrictions, 2=Separate restrictions (pickups)_