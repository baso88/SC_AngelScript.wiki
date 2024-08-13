This is a list of the animation extensions that can be used for custom weapons and players.  
Use the parameter `szAnimExt` in the method below inside the **CBasePlayerWeapon** class to set them.  
| CBasePlayerWeapon Method | Description |
| --- | --- |
| _bool_ DefaultDeploy(**const** _string_& in szViewModel, **const** _string_& in szWeaponModel, _int_ iAnim, **const** _string_& in szAnimExt, _int_ skiplocal = 0, _int_ body = 0) | Deploys the Weapon. Parameters: Viewmodel, Playermodel, Viewmodel Animation, Animation Extension, Clientside prediction (**Always use 0**), Viewmodel Bodygroup. |

It can also be used in `m_szAnimExtension` inside the **CBasePlayer** class.
| CBasePlayer Method | Description |
| --- | --- |
| _string_ get_m_szAnimExtension() **const** | Gets the current animation extension. |
| _void_ set_m_szAnimExtension(**const** _string_& in szAnimExtension) | Sets the current animation extension. |

Below are all the Animation Extensions that can be used in the methods above:
| Extension String | Extension Description |
| --- | --- |
| crowbar | Crowbar |
| wrench | Pipe Wrench (When winding it up/swinging it) |
| gren | Grenade |
| trip | Tripmine/Satchel/Medkit |
| onehanded | Pistol/Deagle/Single Uzi |
| python | .357 Magnum |
| gauss | Gauss |
| mp5 | MP5 |
| shotgun | Shotgun |
| rpg | RPG |
| egon | Egon |
| squeak | Snarks |
| hive | Hive Hand/Barnacle |
| bow | Crossbow/Shockrifle |
| bowscope | Crossbow (Aiming) |
| uzis | Double Uzis |
| uzis_right | Double Uzis (When only shooting/reloading the Right Uzi) |
| uzis_left | Double Uzis (When only shooting/reloading the Left Uzi) |
| m16 | M16 |
| m203 | M16 (When only shooting/reloading the Grenade Launcher) |
| sniper | Sniper Rifle |
| sniperscope | Sniper Rifle (Aiming) |
| saw | M249 |
| minigun | Minigun |