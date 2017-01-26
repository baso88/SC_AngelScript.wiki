The class CEntityFuncs provides an interface that can be used to access methods that operate on entities.

HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/CEntityFuncs.htm).

A single global instance exists:

    CEntityFuncs g_EntityFuncs;

### [](#methods)Methods

#### [](#createentity)CreateEntity

    CBaseEntity@ CreateEntity(const string& in szClassName, dictionary@ pDictionary = null, bool fSpawn = true)

Create an entity by class name. Pass keyvalues in using the dictionary, if any. Keyvalues must be strings. The class name can be either one of the entities included with the game or a custom entity.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szClassName</td>

<td>Class name of the entity to create.</td>

</tr>

<tr>

<td>pDictionary</td>

<td>Dictionary of keyvalues to initialize the entity with.</td>

</tr>

<tr>

<td>fSpawn</td>

<td>Whether or not to call DispatchSpawn on the entity.</td>

</tr>

</tbody>

</table>

Returns the entity on success, false otherwise.

#### [](#create)Create

    CBaseEntity@ Create(const string& in szClassname, const Vector& in vecOrigin, const Vector& in vecAngles, bool fCreateAndDontSpawn, edict_t@ entOwner = null)

Creates an entity by class name.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szClassName</td>

<td>Class name of the entity to create.</td>

</tr>

<tr>

<td>vecOrigin</td>

<td>Origin in the world to place the entity.</td>

</tr>

<tr>

<td>vecAngles</td>

<td>Angles to set on the entity.</td>

</tr>

<tr>

<td>fCreateAndDontSpawn</td>

<td>If true, creates the entity but does not call DispatchSpawn on it.</td>

</tr>

<tr>

<td>entOwner</td>

<td>Entity that owns this entity.</td>

</tr>

</tbody>

</table>

Returns the entity on success, false otherwise.

#### [](#createdecal)CreateDecal

    void CreateDecal(const string& in szDecalName, const Vector& in vecOrigin, const string& in szTargetName = "")

Creates a decal with the specified name. Creating a decal with no name will only work correctly if done at map spawn time.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szDecalName</td>

<td>Name of the decal texture.</td>

</tr>

<tr>

<td>vecOrigin</td>

<td>Origin in the world to place the decal.</td>

</tr>

<tr>

<td>szTargetName</td>

<td>If not empty, the decal will not be applied immediately, but instead will be applied when triggered.</td>

</tr>

</tbody>

</table>

#### [](#createsprite)CreateSprite

    CSprite@ CreateSprite(const string& in szSpriteName, const Vector& in vecOrigin, bool fAnimated, float flFrameRate = 10.0f)

Creates a sprite. flFrameRate must be set to a valid value to animate the sprite.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szSpriteName</td>

<td>Name of the sprite file to use. Must be precached.</td>

</tr>

<tr>

<td>vecOrigin</td>

<td>Location in the world to place the sprite at.</td>

</tr>

<tr>

<td>fAnimated</td>

<td>If true, the sprite is animated.</td>

</tr>

<tr>

<td>flFrameRate</td>

<td>Framerate for animated sprites.</td>

</tr>

</tbody>

</table>

Returns the sprite on success, null otherwise.

#### [](#createbeam)CreateBeam

    CBeam@ CreateBeam(const string& in szSpriteName, int width)

Creates a beam entity with the given sprite and width set.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szSpriteName</td>

<td>Name of the sprite file to use. Must be precached.</td>

</tr>

<tr>

<td>width</td>

<td>Width of the beam in units.</td>

</tr>

</tbody>

</table>

Returns the beam on success, null otherwise.

#### [](#createexplosion)CreateExplosion

    void CreateExplosion(const Vector& in vecCenter, const Vector& in vecAngles, edict_t@ pOwner, int iMagnitude, bool fDoDamage)

Creates an explosion.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>vecCenter</td>

<td>Center point of the explosion.</td>

</tr>

<tr>

<td>vecAngles</td>

<td>Angles of the explosion entity.</td>

</tr>

<tr>

<td>pOwner</td>

<td>Owner of the explosion.</td>

</tr>

<tr>

<td>iMagnitude</td>

<td>Damage and radius of the explosion. Radius is 2.5 times the amount of damage.</td>

</tr>

<tr>

<td>fDoDamage</td>

<td>Whether to do damage or not. Explosions that deal no damage will be a visual effect only.</td>

</tr>

</tbody>

</table>

#### [](#createdisplacerportal)CreateDisplacerPortal

    CBaseEntity@ CreateDisplacerPortal(const Vector& in vecOrigin, const Vector& in vecVelocity, edict_t@ pOwner, float flDamage, float flRadius)

Creates a displacer portal.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>vecOrigin</td>

<td>Origin in the world of the displacer portal.</td>

</tr>

<tr>

<td>vecVelocity</td>

<td>Velocity of the portal. Determines the direction and speed.</td>

</tr>

<tr>

<td>pOwner</td>

<td>Owner of the portal. Can be null.</td>

</tr>

<tr>

<td>flDamage</td>

<td>Damage to deal on touch and on detonation.</td>

</tr>

<tr>

<td>flRadius</td>

<td>Radius of the detonation.</td>

</tr>

</tbody>

</table>

Returns the portal entity on success, null otherwise.

#### [](#createrpgrocket)CreateRPGRocket

    CBaseEntity@ CreateRPGRocket(const Vector& in vecOrigin, const Vector& in vecAngles, edict_t@ pOwner)

Creates an rpg rocket.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>vecOrigin</td>

<td>Origin in the world to place the rocket.</td>

</tr>

<tr>

<td>vecAngles</td>

<td>Angles of the rocket. Converted to a velocity.</td>

</tr>

<tr>

<td>pOwner</td>

<td>Owner of the rocket.</td>

</tr>

</tbody>

</table>

Returns the rocket entity on success, null otherwise.

#### [](#createrpgrocket-1)CreateRPGRocket

    CBaseEntity@ CreateRPGRocket(const Vector& in vecOrigin, const Vector& in vecAngles, const Vector& in vecVelocity, edict_t@ pOwner)

Creates an rpg rocket with custom velocity.

Creates an rpg rocket.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>vecOrigin</td>

<td>Origin in the world to place the rocket.</td>

</tr>

<tr>

<td>vecAngles</td>

<td>Angles of the rocket.</td>

</tr>

<tr>

<td>vecVelocity</td>

<td>Velocity of the rocket.</td>

</tr>

<tr>

<td>pOwner</td>

<td>Owner of the rocket.</td>

</tr>

</tbody>

</table>

Returns the rocket entity on success, null otherwise.

#### [](#creategib)CreateGib

    CGib@ CreateGib( const Vector& in vecOrigin, const Vector& in vecAngles)

Creates a server side gib.

#### [](#shoottimed)ShootTimed

    CGrenade@ ShootTimed(entvars_t@ pevOwner, const Vector& in vecStart, const Vector& in vecVelocity, float flTime)

Spawns a timed (hand) grenade.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pevOwner</td>

<td>Owner of the grenade.</td>

</tr>

<tr>

<td>vecStart</td>

<td>Origin in the world to place the grenade.</td>

</tr>

<tr>

<td>vecVelocity</td>

<td>Velocity of the grenade.</td>

</tr>

<tr>

<td>flTime</td>

<td>Time in seconds until explosion.</td>

</tr>

</tbody>

</table>

Returns the grenade entity on success, null otherwise.

#### [](#shootcontact)ShootContact

    CGrenade@ ShootContact(entvars_t@ pevOwner, const Vector& in vecStart, const Vector& in vecVelocity)

Spawns a contact (AR) grenade.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pevOwner</td>

<td>Owner of the grenade.</td>

</tr>

<tr>

<td>vecStart</td>

<td>Origin in the world to place the grenade.</td>

</tr>

<tr>

<td>vecVelocity</td>

<td>Velocity of the grenade.</td>

</tr>

</tbody>

</table>

Returns the grenade entity on success, null otherwise.

#### [](#shootmortar)ShootMortar

    CGrenade@ ShootMortar(entvars_t@ pevOwner, const Vector& in vecStart, const Vector& in vecVelocity)

Spawns a mortar grenade.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pevOwner</td>

<td>Owner of the mortar.</td>

</tr>

<tr>

<td>vecStart</td>

<td>Origin in the world to place the mortar.</td>

</tr>

<tr>

<td>vecVelocity</td>

<td>Velocity of the mortar.</td>

</tr>

</tbody>

</table>

Returns the mortar entity on success, null otherwise.

#### [](#shootbananacluster)ShootBananaCluster

    CGrenade@ ShootBananaCluster(entvars_t@ pevOwner, const Vector& in vecStart, const Vector& in vecVelocity)

Spawn a banana bomb.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pevOwner</td>

<td>Owner of the bomb.</td>

</tr>

<tr>

<td>vecStart</td>

<td>Origin in the world to place the bomb.</td>

</tr>

<tr>

<td>vecVelocity</td>

<td>Velocity of the bomb.</td>

</tr>

</tbody>

</table>

Returns the bomb entity on success, null otherwise.

#### [](#usesatchelcharges)UseSatchelCharges

    void UseSatchelCharges(entvars_t@ pevOwner, SATCHELCODE code)

Triggers all satchel charges owned by pevOwner to either be released from ownership, or detonated.

See the [SATCHELCODE](/baso88/SC_AngelScript/wiki/SATCHELCODE) enum.

#### [](#spawnheadgib)SpawnHeadGib

    void SpawnHeadGib(entvars_t@ pevVictim)

Spawns a head gib for the target victim.

#### [](#spawnrandomgibs)SpawnRandomGibs

    void SpawnRandomGibs(entvars_t@ pevVictim, int cGibs, int iHuman)

Spawns random gibs for the target victim.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pevVictim</td>

<td>Entity to spawn gibs for.</td>

</tr>

<tr>

<td>cGibs</td>

<td>Ignored.</td>

</tr>

<tr>

<td>iHuman</td>

<td>Whether the gibs should be human (1) or alien (0).</td>

</tr>

</tbody>

</table>

#### [](#spawnstickygibs)SpawnStickyGibs

    void SpawnStickyGibs(entvars_t@ pevVictim, const Vector& in vecOrigin, int cGibs)

Spawns sticky gibs for the target victim.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pevVictim</td>

<td>Entity to spawn gibs for.</td>

</tr>

<tr>

<td>vecOrigin</td>

<td>Origin in the world to spawn the gibs at.</td>

</tr>

<tr>

<td>cGibs</td>

<td>Number of gibs to spawn.</td>

</tr>

</tbody>

</table>

#### [](#setorigin)SetOrigin

    void SetOrigin(CBaseEntity@ entity, const Vector& in vecOrigin)

Sets the origin of an entity.

#### [](#setmodel)SetModel

    void SetModel(CBaseEntity@ entity, const string& in szFileName)

Sets the model of an entity. Also sets the entity's bounds (entvars_t::mins and entvars_t::maxs). Call SetSize after this if you need to change the entity's bounds.

#### [](#setsize)SetSize

    void SetSize(entvars_t@ pev, const Vector& in vecMin, const Vector& in vecMax)

Sets the size of an entity.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pev</td>

<td>Entity whose bounds will be set.</td>

</tr>

<tr>

<td>vecMin</td>

<td>Minimum bounds to set.</td>

</tr>

<tr>

<td>vecMax</td>

<td>Maximum bounds to set.</td>

</tr>

</tbody>

</table>

#### [](#findentityinsphere)FindEntityInSphere

    CBaseEntity@ FindEntityInSphere(CBaseEntity@ pStartEntity, const Vector& in vecCenter, float flRadius, const string& in szValue = "", const string& in szKeyword = "targetname")

Finds an entity in a sphere. You can optionally filter by keyvalue.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pStartEntity</td>

<td>if null, finds the first entity in the given sphere. Otherwise, finds the next entity after the given entity that is in the sphere.</td>

</tr>

<tr>

<td>vecCenter</td>

<td>Sphere center.</td>

</tr>

<tr>

<td>flRadius</td>

<td>Sphere radius.</td>

</tr>

<tr>

<td>szValue</td>

<td>Value to filter by.</td>

</tr>

<tr>

<td>szKeyword</td>

<td>Key to filter by.</td>

</tr>

</tbody>

</table>

Returns the next entity, or null.

#### [](#findentitybystring)FindEntityByString

    CBaseEntity@ FindEntityByString(CBaseEntity@ pStartEntity, const string& in szKeyword, const string& in szValue)

Finds an entity based on a key value pair.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pStartEntity</td>

<td>if null, finds the first entity that matches the keyvalue pair. Otherwise, finds the next entity after the given entity.</td>

</tr>

<tr>

<td>szKeyword</td>

<td>Key to filter by.</td>

</tr>

<tr>

<td>szValue</td>

<td>Value to filter by.</td>

</tr>

</tbody>

</table>

Returns the next entity, or null.

#### [](#findentitybyclassname)FindEntityByClassname

    CBaseEntity@ FindEntityByClassname(CBaseEntity@ startEntity, const string& in name)

Finds an entity by class name.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pStartEntity</td>

<td>if null, finds the first entity with the given classname. Otherwise, finds the next entity after the given entity.</td>

</tr>

<tr>

<td>name</td>

<td>Classname to filter by.</td>

</tr>

</tbody>

</table>

Returns the next entity, or null.

#### [](#findentitytargetname)FindEntityTargetname

    CBaseEntity@ FindEntityByTargetname(CBaseEntity@ startEntity, const string& in name)

Finds an entity by target name.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pStartEntity</td>

<td>if null, finds the first entity with the given targetname. Otherwise, finds the next entity after the given entity.</td>

</tr>

<tr>

<td>name</td>

<td>Targetname to filter by.</td>

</tr>

</tbody>

</table>

Returns the next entity, or null.

#### [](#findentitygeneric)FindEntityGeneric

    CBaseEntity@ FindEntityGeneric(const string& in szName, const Vector& in vecSrc, float flRadius)

Finds an entity by target name in a sphere.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szName</td>

<td>Targetname to filter by.</td>

</tr>

<tr>

<td>vecSrc</td>

<td>Sphere center.</td>

</tr>

<tr>

<td>flRadius</td>

<td>Sphere radius.</td>

</tr>

</tbody>

</table>

Returns the first entity it finds, or null.

#### [](#monstersinsphere)MonstersInSphere

    int MonstersInSphere(array<CBaseEntity@>@ pArray, const Vector& in vecCenter, float flRadius)

Finds monsters in a sphere.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pArray</td>

<td>Array of entity handles. This array must be resized to the maximum number of entities you wish to find.</td>

</tr>

<tr>

<td>vecCenter</td>

<td>Sphere center.</td>

</tr>

<tr>

<td>flRadius</td>

<td>Sphere radius.</td>

</tr>

</tbody>

</table>

Returns the number of entities it found.

#### [](#entitiesinbox)EntitiesInBox

    int EntitiesInBox(array<CBaseEntity@>@ pArray, const Vector& in mins, const Vector& in maxs, int flagMask)

Finds entities in a box.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pArray</td>

<td>Array of entity handles. This array must be resized to the maximum number of entities you wish to find.</td>

</tr>

<tr>

<td>mins</td>

<td>Minimum bounds.</td>

</tr>

<tr>

<td>maxs</td>

<td>Maximum bounds.</td>

</tr>

<tr>

<td>flagMask</td>

<td>Bit vector containing [EdictFlags](/baso88/SC_AngelScript/wiki/EdictFlags) constants. Ignored if 0, if an entity does not have any of the flags contained in this mask, it is not added to the list.</td>

</tr>

</tbody>

</table>

Returns the number of entities it found.

#### [](#targetsinbox)TargetsInBox

    int TargetsInBox(array<CBaseEntity@>@ pArray, const Vector& in mins, const Vector& in maxs)

Finds targets in a box. Anything that could be a target for a monster, like clients, monsters, or brush entities are considered.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pArray</td>

<td>Array of entity handles. This array must be resized to the maximum number of entities you wish to find.</td>

</tr>

<tr>

<td>mins</td>

<td>Minimum bounds.</td>

</tr>

<tr>

<td>maxs</td>

<td>Maximum bounds.</td>

</tr>

</tbody>

</table>

Returns the number of entities it found.

#### [](#brushentsinbox)BrushEntsInBox

    int BrushEntsInBox(array<CBaseEntity@>@ pArray, const Vector& in mins, const Vector& in maxs)

Finds brush entities in a box.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pArray</td>

<td>Array of entity handles. This array must be resized to the maximum number of entities you wish to find.</td>

</tr>

<tr>

<td>mins</td>

<td>Minimum bounds.</td>

</tr>

<tr>

<td>maxs</td>

<td>Maximum bounds.</td>

</tr>

</tbody>

</table>

Returns the number of entities it found.

#### [](#dispatchspawn)DispatchSpawn

    int DispatchSpawn(edict_t@ entity)

Dispatches the spawning of an entity.

Returns 0 if the entity was successfully spawned, -1 if it has been/should be deleted.

#### [](#dispatchkeyvalue)DispatchKeyValue

    bool DispatchKeyValue(edict_t@ entity, const string& in szKeyName, const string& in szValue)

Dispatches the passing of a key value pair to an entity.

#### [](#entvarskeyvalue)EntvarsKeyvalue

    bool EntvarsKeyvalue(edict_t@ entity, const string& in szKeyName, const string& in szValue)

Handles the initialization of keyvalues located in the entity's entvars_t object.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>entity</td>

<td>Entity to initialize a keyvalue for.</td>

</tr>

<tr>

<td>szKeyName</td>

<td>Key to initialize.</td>

</tr>

<tr>

<td>szValue</td>

<td>Value to initialize with.</td>

</tr>

</tbody>

</table>

Returns true if the key existed and was initialized.

#### [](#dispatchobjectcollisionbox)DispatchObjectCollisionBox

    void DispatchObjectCollisionBox(edict_t@ entity)

Dispatches the initialization of the collision box of an entity.

#### [](#instance)Instance

    CBaseEntity@ Instance(edict_t@ edict)

Gets the entity instance of an edict instance.

    CBaseEntity@ Instance(entvars_t@ vars)

Gets the entity instance of an entvars instance.

    CBaseEntity@ Instance(int iEdictNum)

Gets the entity instance based on an edict number.

#### [](#firetargets)FireTargets

    void FireTargets(const string& in szTargetName, CBaseEntity@ pActivator, CBaseEntity@ pCaller, USE_TYPE useType, float flValue = 0.0f, float flDelay = 0.0f)

Triggers targets. If flDelay is nonzero, causes a temporary entity to be spawned to trigger the target at the given time. The temporary entity becomes the caller, not the entity passed in.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szTargetName</td>

<td>Name of the target(s) to trigger.</td>

</tr>

<tr>

<td>pActivator</td>

<td>Activator to pass to the target(s).</td>

</tr>

<tr>

<td>pCaller</td>

<td>Current caller. If flDelay is 0, this will become the caller for the target(s).</td>

</tr>

<tr>

<td>useType</td>

<td>Use type to pass to the target(s).</td>

</tr>

<tr>

<td>flValue</td>

<td>Value to pass to the target(s).</td>

</tr>

<tr>

<td>flDelay</td>

<td>Delay before fire.</td>

</tr>

</tbody>

</table>

#### [](#ismastertriggered)IsMasterTriggered

    bool IsMasterTriggered(const string& in szMaster, CBaseEntity@ pActivator)

Returns whether the master with the given name would be triggered if activated by the given entity.

#### [](#remove)Remove

    void Remove(CBaseEntity@ pEntity)

Removes the given entity before the next frame starts.

#### [](#isvalidentity)IsValidEntity

    bool IsValidEntity(edict_t@ pEntity)

Returns whether this is a valid entity.

#### [](#entindex)EntIndex

    int EntIndex(edict_t@ pEdict)

Gets the index for the given edict.

#### [](#indexent)IndexEnt

    edict_t@ IndexEnt(int iEdictNum)

Gets the edict for the given index.

#### [](#ejectbrass)EjectBrass

    void EjectBrass(const Vector& in vecOrigin, const Vector& in vecVelocity, float flRotation, int iModel, TE_BOUNCE soundtype)

Tosses a brass shell from passed origin at passed velocity.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>vecOrigin</td>

<td>Origin in the world to place the shell at.</td>

</tr>

<tr>

<td>vecVelocity</td>

<td>Direction and speed of the shell.</td>

</tr>

<tr>

<td>flRotation</td>

<td>Initial yaw rotation.</td>

</tr>

<tr>

<td>iModel</td>

<td>Index of the model to use.</td>

</tr>

<tr>

<td>soundtype</td>

<td>Sound type to use. See the [TE_BOUNCE](/baso88/SC_AngelScript/wiki/TE_BOUNCE) enum.</td>

</tr>

</tbody>

</table>

#### [](#casttoscriptclass)CastToScriptClass

    ScriptClassInterface@ CastToScriptClass(CBaseEntity@ pEntity)

Casts an CBaseEntity@ representing a custom entity to the ScriptClassBaseClass type.

#### [](#randomtargetname)RandomTargetname

    CBaseEntity@ RandomTargetname(const string& in szTargetname)

Returns a randomly selected entity that has the given target name.

#### [](#precachematerialsounds)PrecacheMaterialSounds

    void PrecacheMaterialSounds(const Materials material)

Precaches the sounds used by a particular material. See the [Materials](/baso88/SC_AngelScript/wiki/Materials) enum.