***

#### References you should know before using:  <br/> 
type - The type of restriction or limit you are using.  They will be listed under each command that uses them.<br/>
item - This refers to what you wish to restrict.  It could be a prop, swep, anything.  It is only used in restrictions.<br/>
group(s) - The group or groups you wish this to be applied to.  If plural, use spaces to separate.  You may use steamIDs for individuals.<br/> 
weapon(s) - The same as groups only with weapons.<br/>
number - Simply a number value to specify.  Only used in setlimit.<br/>
[0/1] - If something has a forward slash like so, this simply means it is limited to these choices and the list is small enough to fit.

***
#### Fast Travel
* <a href="#restrict">restrict</a>
* <a href="#unrestrict">unrestrict</a>
* <a href="#setlimit">setlimit</a>
* <a href="#loadoutadd">loadoutadd</a> 
* <a href="#loadoutremove">loadoutremove</a>
* <a href="#xgui">xgui_urs</a> 
* <a href="#echocom">ulx_echo_commands</a>
* <a href="#echospawn">ulx_echo_spawns</a>
* <a href="#pickups">ulx_urs_weaponpickups</a>
* <a href="#sbox">ulx_urs_overwrite_sbox</a>

***

<a name="restrict"></a>**ulx restrict [type] [item] [groups]**<br/>
<a name="unrestrict"></a>**ulx unrestrict [type] [item] [groups]**<br/>
_The types of restrictions are limited to: prop, tool, vehicle, effect, swep, npc, ragdoll, sent, pickup, advdupe, and all.  Use * to invert the list making it a whitelist._

_advdupe - Refers to misc stuff (not props, sents, etc.) spawned by <a href="http://wiremod.com">Wiremod's Advanced Duplicator</a> or the <a href="http://www.facepunch.com/threads/showthread.php?t=1136597">Advanced Duplicator 2</a>.  You use the  entity's classname._<br/>
_swep - Weapons spawned._ <br/>
_pickup - Weapon pickups._ <br/>
_all - Everything of a specific type.  Limited to the above types as well._<br/>

_Example Usages:<br/>_
_ulx restrict swep weapon_ak47 admin<br/>_
_ulx restrict all swep user<br/>_
_ulx restrict tool gmod_dynamite * superadmin   (restricts from everyone except superadmin)_

***

<a name="setlimit"></a>**ulx setlimit [type] [group] [number]**<br/>
_Use this to set custom limits for different types of entities.  If there is no custom limit, it will default to the default sbox limit.  You can use -1 to set it back to the default sbox limit.  The types are limited to :  vehicle, effect, npx, ragdoll, prop, and sent._

_Example Usages:<br/>_
_ulx setlimit prop superadmin 1337<br/>_
_ulx setlimit prop superadmin -1   (resets to default sbox limits)<br/>_

***

<a name="loadoutadd"></a>**ulx loadoutadd [group] [weapons]**<br/>
<a name="loadoutremove"></a>**ulx loadoutremove [group] [weapons]**<br/>
_Separate the groups with spaces.  First weapon listed is the one the player will spawn with._<br/>
<br/>
_Example Usages:<br/>_
_ulx loadoutadd superadmin weapon_physgun weapon_crowbar<br/>_
_ulx loadoutremove superadmin * (Deletes the entire loadout)_

***


<a name="xgui"></a>**xgui_urs**<br/>
_Gives access to the XGUI URS menu._

***

<a name="echocom"></a>**ulx_echo_commands [0/1]**<br/>
_Decides whether to echo URS commands silently or not.  (1=Yes, 0=No)_

***

<a name="echospawn"></a>**ulx_echo_spawns [0/1]**<br/>
_Decides whether to echo tool usage, swep spawns, or restricted items spawned.  (1=Yes, 0=No)_

***

<a name="pickups"></a>**ulx_urs_weaponpickups [0/1/2]**<br/>
_0=Disabled, 1=Include with swep restrictions, 2=Separate restrictions (pickups)_

***

<a name="sbox"></a>**ulx_urs_overwrite_sbox [0/1/2]**<br/>
_Use URS limits over default sbox limits (1=Yes, 0=No)_