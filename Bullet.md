The Bullet enum contains bullet types used by the game.

It is primarily used by CBaseEntity's FireBullets method to determine which skill setting to use for damage, and which damage type(s) to use. It also affects material type effects.

Note that FireBullets will draw decals for monster bullets, but not player bullets. This is because player bullets are normally handled by the game's client side prediction code, which will locally handle effects. Regardless of what value you pass for the draw argument, if the entity FireBullets is called on is a player, it will never draw decals.

HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/Bullet.htm).

### [](#constants)Constants

<table>

<thead>

<tr>

<th>Constant</th>

<th>Skill value</th>

<th>Damage types</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>BULLET_NONE</td>

<td>None</td>

<td>DMG_CLUB</td>

<td>No bullet. Always deals 50 melee damage, and creates impact decals on glass surfaces only.</td>

</tr>

<tr>

<td>BULLET_PLAYER_9MM</td>

<td>sk_plr_9mm_bullet</td>

<td>DMG_BULLET</td>

<td>9mm bullet. The Glock/Beretta pistol uses this.</td>

</tr>

<tr>

<td>BULLET_PLAYER_MP5</td>

<td>sk_plr_9mmAR_bullet</td>

<td>DMG_BULLET</td>

<td>MP5 bullet. The MP5 uses this.</td>

</tr>

<tr>

<td>BULLET_PLAYER_SAW</td>

<td>sk_556_bullet</td>

<td>DMG_BULLET</td>

<td>5.56 NATO bullet. The M249 SAW and M16 use this.</td>

</tr>

<tr>

<td>BULLET_PLAYER_SNIPER</td>

<td>sk_plr_762_bullet</td>

<td>DMG_SNIPER</td>

<td>7.62 NATO bullet. The sniper rifle uses this.</td>

</tr>

<tr>

<td>BULLET_PLAYER_357</td>

<td>sk_plr_357_bullet</td>

<td>DMG_BULLET</td>

<td>.357 revolver bullet. The Python uses this.</td>

</tr>

<tr>

<td>BULLET_PLAYER_EAGLE</td>

<td>( sk_plr_357_bullet ) / 3 * 2</td>

<td>DMG_BULLET</td>

<td>.357 revolver bullet. The Desert Eagle uses this. This is the same skill value, modified for the Eagle's speed over damage advantage.</td>

</tr>

<tr>

<td>BULLET_PLAYER_BUCKSHOT</td>

<td>sk_plr_buckshot</td>

<td>DMG_BULLET, DMG_LAUNCH</td>

<td>12 gauge buckshot shell. The shotgun uses this. The shotgun passes in a value of 8 for the number of bullets to fire to simulate 8 pellets in the shell in single shot mode, and 14 for weaponmode_shotgun's double barreled secondary attack.</td>

</tr>

<tr>

<td>BULLET_PLAYER_CROWBAR</td>

<td>sk_plr_9mm_bullet</td>

<td>DMG_BULLET</td>

<td>Crowbar swipe. Since FireBullets is not meant to be used by the crowbar, this will use 9mm bullet settings instead.</td>

</tr>

<tr>

<td>BULLET_PLAYER_CROWBAR_ELECTRIC</td>

<td>sk_plr_9mm_bullet</td>

<td>DMG_BULLET</td>

<td>Crowbar swipe. Since FireBullets is not meant to be used by the crowbar, this will use 9mm bullet settings instead.</td>

</tr>

<tr>

<td>BULLET_PLAYER_CUSTOMDAMAGE</td>

<td>None</td>

<td>DMG_BULLET</td>

<td>Used in conjunction with custom bullet damage (the iDamage argument).</td>

</tr>

<tr>

<td>BULLET_MONSTER_9MM</td>

<td>sk_9mm_bullet</td>

<td>DMG_BULLET</td>

<td>Monster 9mm bullet.</td>

</tr>

<tr>

<td>BULLET_MONSTER_MP5</td>

<td>sk_9mmAR_bullet</td>

<td>DMG_BULLET</td>

<td>Monster MP5 bullet.</td>

</tr>

<tr>

<td>BULLET_MONSTER_SAW</td>

<td>sk_556_bullet</td>

<td>DMG_BULLET</td>

<td>Monster 5.56 NATO bullet. Uses the same skill setting as player 5.56 bullets.</td>

</tr>

<tr>

<td>BULLET_MONSTER_12MM</td>

<td>sk_12mm_bullet</td>

<td>DMG_BULLET</td>

<td>Monster 12mm bullet. Used for large guns like the Apache's machine gun and fixed gun emplacements.</td>

</tr>

<tr>

<td>BULLET_MONSTER_EAGLE</td>

<td>sk_otis_bullet</td>

<td>DMG_BULLET</td>

<td>Monster .357 revolver bullet.</td>

</tr>

<tr>

<td>BULLET_MONSTER_SNIPER</td>

<td>sk_massassin_sniper</td>

<td>DMG_SNIPER</td>

<td>Monster 7.62 NATO bullet.</td>

</tr>

<tr>

<td>BULLET_MONSTER_BUCKSHOT</td>

<td>sk_grunt_buckshot</td>

<td>DMG_BULLET, DMG_LAUNCH</td>

<td>Monster 12 gauge buckshot shell. All monsters currently use the sk_hgrunt_pellets skill setting to determine how many pellets are fired.</td>

</tr>

<tr>

<td>DECAL_SCORCH_MARK</td>

<td>sk_plr_9mm_bullet</td>

<td>DMG_BULLET</td>

<td>Decal scorch mark. This constant isn't used by FireBullets, and will fall back to the default of using the player's 9mm settings.</td>

</tr>

</tbody>

</table>

The following types will also launch enemies (DMG_LAUNCH) if custom damage is specified, and the bullet type is not BULLET_PLAYER_CUSTOMDAMAGE:

*   BULLET_MONSTER_SAW
*   BULLET_PLAYER_SAW
*   BULLET_PLAYER_SNIPER
*   BULLET_MONSTER_BUCKSHOT
*   BULLET_PLAYER_BUCKSHOT

If custom damage is specified, and the bullet type is not BULLET_PLAYER_CUSTOMDAMAGE, monsters will always gib if the damage value is greater than their max health. If not, they will never gib.