 To fix some crash issues related to invalid pointers, we had to change how
 entities are stored in the game. This might affect some scripts that access
 the pointers (handles) we've updated. Please see the list below for what exactly changed in the API.
 If your script accesses the old pointer types, it won't work anymore and needs to be updated.
 
 We'll gladly help you, should you have trouble with the changes.
 
 
### [](#changed-class-members)Changed Class Members

| API in SC v.5.10 and earlier | API in SC v.5.11 |
| --- | --- |
| `CBaseMonster@ CItemInventory.m_pHolder` | `EHandle CItemInventory.m_hHolder` |
| `CBaseEntity@ CItemInventory.m_pEntity` | `EHandle CBaseMonster.m_hEntity` |
| `CCineMonster@ CBaseMonster.m_pCine` | `EHandle CBaseMonster.m_hCine` |
| `CBaseEntity@ CBaseMonster.m_pCineBlocker` | `EHandle CBaseMonster.m_hCineBlocker` |
| `EHandle CBaseMonster.m_pGuardEnt` | `EHandle CBaseMonster.m_hGuardEnt` |
| `CPathTrack CPathTrack.m_pnext` | `EHandle CPathTrack.m_hNext` |
| `CPathTrack CPathTrack.m_pprevious` | `EHandle CPathTrack.m_hPrevious` |
| `CPathTrack CPathTrack.m_paltpath` | `EHandle CPathTrack.m_hAltpath` |
| `EHandle CBasePlayer.m_pTank` | `EHandle CBasePlayer.m_hTank` |
| `CBasePlayer CBasePlayerItem.m_pPlayer` | `EHandle CBasePlayerItem.m_hPlayer` |
| `edict_t@ CSound.pOwner` | `EHandle CSound.hOwner` |
| `CItemInventory@ inventory_t.pItem` | `EHandle inventory_t.hItem` |


### [](#changed-methods)Changed Methods

| API in SC v.5.10 and earlier | API in SC v.5.11 |
| --- | --- |
| `void Observer.SetObserverTarget(CBaseEntity@ pEntity)` | `void Observer.SetObserverTarget(CBasePlayer@ pPlayer)` |
| `bool FNullEnt(CBaseEntity@ pEnt)` | Removed. Use `pEnt is null` instead. |


### [](#other-changes)Other Changes

Other notable changes:

* It's possible to register and create custom entities in server plugins (this includes custom weapons/items). ([issue #46](https://github.com/baso88/SC_AngelScript/issues/46))
* Survival Mode was extended and moved to native code. Access to Survival Mode functionality is provided via AS API. The original Survival.as script was updated to serve as a simple compatiblity layer for 3rd party survival maps.
* Issues related to use of temporary strings were fixed. ([issue #27](https://github.com/baso88/SC_AngelScript/issues/27), [issue #31](https://github.com/baso88/SC_AngelScript/issues/31))
