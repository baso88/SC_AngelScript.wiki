Hooks are a form of events that scripts can hook into. When you register a hook, the function you've registered will be called whenever the associated event occurs.

Multiple scripts can hook into the same hook, and the same script can hook the same hook multiple times. Map scripts will always come first when hooks that both map scripts and plugins can use are executed.

## [](#hook-return-code)Hook return code

All hooks have to return a code to indicate whether they've handled the event or not.

If a hook has handled the event, it should return HOOK_HANDLED. Otherwise, it should return HOOK_CONTINUE.

## [](#hook-definition-and-usage)Hook definition and usage

All hooks are defined in the namespace "Hooks".

All hooks have funcdefs defined for them that have the syntax <name>Hook, where <name> is the name of the constant without any namespaces prepended. For example, the **Hooks::Game::MapChange** hook has the funcdef **MapChangeHook**. This can be used to register object methods as hooks.

You can get an up to date list of hook by typing as_dumphooks <filename> in the console. You must be the server admin to be able to do this. The filename should not have an extension. The file extension is .txt.

### [](#registering-hooks)Registering hooks

To register a hook, you must use the g_Hooks global object. This object is defined as follows:

    CModuleHookManager g_Hooks;

(The actual definition uses a global property accessor, but it behaves like a variable as shown above)

Registering a hook is done as follows:

    HookReturnCode MapChange()
    {
        //Handle map change
    }

    g_Hooks.RegisterHook( Hooks::Game::MapChange, @MapChange );

Removing a hook is done much like registering it:

    g_Hooks.RemoveHook( Hooks::Game::MapChange, @MapChange );

It is also possible to remove all of the hook functions registered for a particular hook in the current script by calling RemoveHook with just the hook ID parameter:

    g_Hooks.RemoveHook( Hooks::Game::MapChange );

### [](#stop-modes)Stop Modes

Hooks can have one of a few stop modes. This mode defines when hook execution should stop.

<table>

<thead>

<tr>

<th>Name</th>

<th>Action</th>

</tr>

</thead>

<tbody>

<tr>

<td>ON_HANDLED</td>

<td>As soon as a hook has returned HOOK_HANDLED, stop execution.</td>

</tr>

<tr>

<td>MODULE_HANDLED</td>

<td>As soon as a single script has return HOOK_HANDLED from any of its hooks, stop execution.</td>

</tr>

<tr>

<td>CALL_ALL</td>

<td>Regardless of the return code, execute all hooks.</td>

</tr>

</tbody>

</table>

## [](#available-hooks)Available hooks

### [](#canplayerusereservedslot)CanPlayerUseReservedSlot

Constant: Player::CanPlayerUseReservedSlot

Function signature: HookReturnCode Function( edict_t@ pEntity, const string& in szPlayerName, const string& in szIPAddress, bool& out bAllowJoin )

Availability: Plugins only

Stop Mode: ON_HANDLED

Called when a player connects to the server, and the number of slots left on the server is <= the number of reserved slots. Set bAllowJoin to true to allow the player to join (default false).

Note: At this point in time the player's CBasePlayer instance does not yet exist. Do not try to use it, as it will not work.

### [](#clientconnected)ClientConnected

Constant: Player::ClientConnected

Function signature: HookReturnCode Function( edict_t@ pEntity, const string& in szPlayerName, const string& in szIPAddress, bool& out bDisallowJoin, string& out szRejectReason )

Availability: Plugins only

Stop Mode: CALL_ALL

Called when a player connects to the server. if bDisallowJoin is set to false, the player is disconnected. szRejectReason is shown to the player if disconnected. the maximum length of the reject reason string is 127 characters.

Note: At this point in time the player's CBasePlayer instance does not yet exist. Do not try to use it, as it will not work.

### [](#clientputinserver)ClientPutInServer

Constant: Player::ClientPutInServer

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer )

Availability: All

Stop Mode: CALL_ALL

Called when a player has finished connecting and is put into the world. It is safe to send network messages to the player at this point. (Note: only in 5.0.4 and newer).

The player's CBasePlayer instance is created right before this hook is executed.

### [](#clientdisconnect)ClientDisconnect

Constant: Player::ClientDisconnect

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer )

Availability: All

Stop Mode: CALL_ALL

Called when a player disconnects. Note that this is only called if the player was fully connected, meaning the player went through ClientPutInServer. This is never called for the local host, since it can't disconnect before shutting the server itself down.

### [](#clientsay)ClientSay

Constant: Player::ClientSay

Function signature: HookReturnCode Function( [SayParameters](/baso88/SC_AngelScript/wiki/SayParameters)@ pParams )

Availability: All

Stop Mode: ON_HANDLED

Called when a player says something in game chat. The SayParameters class can be used to manipulate input and veto the message.

### [](#mapchange)MapChange

Constant: Game::MapChange

Function signature: HookReturnCode Function()

Availability: All

Stop Mode: CALL_ALL

When the map changes, this hook is called. Note that this happens when the world is destroyed. There may still be entities that exist at this point. This is caused by engine limitations.

### [](#playerspawn)PlayerSpawn

Constant: Player::PlayerSpawn

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer )

Availability: All

Stop Mode: CALL_ALL

Called when a player (re)spawns.

### [](#playercanrespawn)PlayerCanRespawn

Constant: Player::PlayerCanRespawn

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, bool& out bCanRespawn )

Availability: All

Stop Mode: ON_HANDLED

Called when the game wants to know if the player should be able to respawn or not. Set bCanRespawn to false to disallow, default true.

### [](#playerkilled)PlayerKilled

Constant: Player::PlayerKilled

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, CBaseEntity@ pAttacker, int iGib )

Availability: All

Stop Mode: CALL_ALL

Called when a player is killed. pAttacker is the entity responsible for killing the player, and may be null. iGib is one of the GIB enum values, indicating whether or not the player should be gibbed or not.

### [](#playeruse)PlayerUse

Constant: Player::PlayerUse

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, uint& out uiFlags )

Availability: Map scripts only

Stop Mode: ON_HANDLED

Called when the game is processing player use input. Note that this occurs even if the player has not pressed their use key. uiFlags is used to skip player use processing after the hook returns. Setting the flag PlrHook_SkipUse will skip processing.

### [](#playerprethink)PlayerPreThink

Constant: Player::PlayerPreThink

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, uint& out uiFlags )

Availability: Map scripts only

Stop Mode: ON_HANDLED

Called when the player is processing pre think events. uiFlags is used to skip pre think processing after the hook returns. Setting the flag PlrHook_SkipVehicles will skip vehicle processing.

### [](#playerpostthink)PlayerPostThink

Constant: Player::PlayerPostThink

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer )

Availability: Map scripts only

Stop Mode: CALL_ALL

Called when the player is processing post think events.

### [](#getplayerspawnspot)GetPlayerSpawnSpot

Constant: Player::GetPlayerSpawnSpot

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, CBaseEntity@& out ppEntSpawnSpot )

Availability: Map scripts only

Stop Mode: MODULE_HANDLED

Called when the game is trying to find a spawn spot for a player. To specify a spawn spot (or no spawn spot), set ppEntSpawnSpot to the spot you wish to use, and return HOOK_HANDLED. Setting null will cause the game to spawn the player dead.

### [](#playerdecal)PlayerDecal

Constant: Player::PlayerDecal

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, const TraceResult& in trace )

Availability: Plugins only

Stop Mode: CALL_ALL

Called when a player is spraypainting a decal onto a surface. The given trace result contains the surface information.

### [](#weaponprimaryattack)WeaponPrimaryAttack

Constant: Player::WeaponPrimaryAttack

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, CBasePlayerWeapon@ pWeapon )

Availability: Map scripts only

Stop Mode: ON_HANDLED

Called when a player fires a weapon's primary attack.

### [](#weaponsecondaryattack)WeaponSecondaryAttack

Constant: Player::WeaponSecondaryAttack

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, CBasePlayerWeapon@ pWeapon )

Availability: Map scripts only

Stop Mode: ON_HANDLED

Called when a player fires a weapon's secondary attack.

### [](#weapontertiaryattack)WeaponTertiaryAttack

Constant: Player::WeaponTertiaryAttack

Function signature: HookReturnCode Function( CBasePlayer@ pPlayer, CBasePlayerWeapon@ pWeapon )

Availability: Map scripts only

Stop Mode: ON_HANDLED

Called when a player fires a weapon's tertiary attack.