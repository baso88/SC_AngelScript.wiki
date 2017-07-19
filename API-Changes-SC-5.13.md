### [](#api-changes)API Changes:

* `CSurvivalMode` is now available to server plugins.
* `CPlayerFuncs::FindPlayerByIndex()` function now returns valid pointer only if the given player is actually connected to the server.
* Added `CASSoundEngine::FindMaterialType()` function that returns material type for given texture. ([issue #24](https://github.com/baso88/SC_AngelScript/issues/24))
* Added `CASConCommandSystem::ServerCommand()` - more convenient way of executing custom AS commands from scripts. ([issue #21](https://github.com/baso88/SC_AngelScript/issues/21))
* Added `CHAN_MUSIC` value to the `SOUND_CHANNEL` enum.
* Removed `CHAN_NETWORKVOICE_BASE` and `CHAN_NETWORKVOICE_END` from the `SOUND_CHANNEL` enum.
* Added overloaded `CSoundEngine::PrecacheSound()` method that supports sound replacement for entities ([issue #28](https://github.com/baso88/SC_AngelScript/issues/28))
* Added `CBaseEntity::IsBreakable()` method that can be used to check whether this is a breakable brush entity or not.
* Exposed `CBaseEntity::StartPlayerFollowing()` and `CBaseEntity::StopPlayerFollowing()` methods.
* Removed `CBaseEntity::StopFollowing()` method (merged with `StopPlayerFollowing()`).
* Optional parameter was added to `StartPlayerFollowing()`/`StopPlayerFollowing()` methods and will make the monster start/stop following the player without playing any sentence.
* `string::SetCharAt()` is no longer const. ([issue #44](https://github.com/baso88/SC_AngelScript/issues/44))
* Added implicit conversion from `char` to `uint32`. ([issue #35](https://github.com/baso88/SC_AngelScript/issues/35))
* Fixed `File::ReadLine()` not handling `CRLF` line endings correctly. ([issue #43](https://github.com/baso88/SC_AngelScript/issues/43))
* Added override for `IgnoreConditions()` to the `CBaseCustomMonsterEntity` class. ([issue #15](https://github.com/baso88/SC_AngelScript/issues/15))
* `CEngine` is no longer const, selected members are non-const. ([issue #20](https://github.com/baso88/SC_AngelScript/issues/20))
* Added `CEngine::force_retouch`. ([issue #19](https://github.com/baso88/SC_AngelScript/issues/19))
* Added `MOVE_TYPE` enum for `MoveToOrigin()` movement types. ([issue #30](https://github.com/baso88/SC_AngelScript/issues/30))
* Removed `CEngineFuncs::AnimationAutomove()`. The corresponding function in the engine is empty. ([issue #32](https://github.com/baso88/SC_AngelScript/issues/32))
* Fixed return type of `CEngineFuncs::Voice_GetClientListening()` and `Voice_SetClientListening()`. ([issue #33](https://github.com/baso88/SC_AngelScript/issues/33))
* `CCVar` constructors now have proper default value for their `string` arguments. ([issue #22](https://github.com/baso88/SC_AngelScript/issues/22))
* `CEntityFuncs` methods will now release array references correctly if the array type is invalid. ([issue #34](https://github.com/baso88/SC_AngelScript/issues/34))
* Added missing `ItemInfo opAssign` method. ([issue #37](https://github.com/baso88/SC_AngelScript/issues/37))

#### [](#hooks)Hooks:

* `PlayerUse`, `PlayerPreThink`, `PlayerPostThink`, `GetPlayerSpawnSpot` hooks are now available to server plugins.
* Added `PlayerEnteredObserver` and `PlayerLeftObserver` hooks. Available to both - map scripts and server plugins.
* `WeaponPrimaryAttack`, `WeaponSecondaryAttack` and `WeaponTertiaryAttack` hooks are now available to server plugins.
* `WeaponPrimaryAttack`, `WeaponSecondaryAttack` and `WeaponTertiaryAttack` hooks - fixed invalid data type being used for the first function argument (caused run-time AS errors when hook arguments were accessed).

### [](#doc-changes)API Documentation Changes:

* The built-in doc. generator now stores values for enum items.
* The built-in doc. generator now stores document version and game version.
* Tweaked few documentation strings. (including [issue #25](https://github.com/baso88/SC_AngelScript/issues/25))
* Changed all the problematic `&lt;br/&gt;` and `&lt;/br&gt;` tags in the documentation strings to `"\n"`.

Format of the generated documentation was changed in SC 5.13. If you want to generate your own AS API documentation in HTML format, please use the updated ASDocGenerator utility (sources available [here](https://github.com/baso88/SC_AngelScript/tree/SC_AngelScript/tools/ASDocGenerator/current)).