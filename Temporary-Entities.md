Temporary entities are like normal entities except that they automatically kill themselves, use less bandwidth, and don't crash the map if there are too many of them. All effects are visual only and don't deal any damage or interact with other entities. Everything here is created using [NetworkMessage](NetworkMessage), which lets you control which players can see the effect.

The point of this page is to demonstrate what each of the TE_* effects do and how you can customize them. Some of these effects can be created via [API functions](https://baso88.github.io/SC_AngelScript/docs/CUtility.htm), but using [NetworkMessages](https://baso88.github.io/SC_AngelScript/docs/NetworkMessage.htm) can give you a little more flexibility in those cases.

Most of the information presented here is based on [this post](https://forums.alliedmods.net/showpost.php?p=1480471&postcount=2), Half-Life SDK source files, and testing done by w00tguy and me (GeckonCZ). Please let us know of any inaccuracies or omissions.

See the [Code Comments](#code-comments) section or the [example script](https://github.com/baso88/SC_AngelScript/tree/SC_AngelScript/samples/scripts/plugins/Effects.as) if the code snippets are unclear and/or don't work for you.

## [](#contents)Contents

*   [Beam Effects](#beam-effects)  
*   [Explosions & Simple Sprite Effects](#explosions--simple-sprite-effects)  
*   [Sprite-based Particle Effects](#sprite-based-particle-effects)  
*   [Quake-style Effects](#quake-style-effects)  
*   [Gibs & Other Model Effects](#gibs--other-model-effects)  
*   [Tracer Effects](#tracer-effects)  
*   [Decals](#decals)  
*   [Miscellaneous](#miscellaneous)  

### [](#beam-effects)Beam Effects

|       |       |
| :---: | :---: |
| [TE_BEAMPOINTS](TE_BEAMPOINTS) ![](images/TE_BEAMPOINTS.gif) | [TE_BEAMENTPOINT](TE_BEAMENTPOINT) ![](images/TE_BEAMENTPOINT.gif) |
| [TE_BEAMENTS](TE_BEAMENTS) ![](images/TE_BEAMENTS.gif) | [TE_BEAMDISK](TE_BEAMDISK) ![](images/TE_BEAMDISK.gif) |
| [TE_BEAMCYLINDER](TE_BEAMCYLINDER) ![](images/TE_BEAMCYLINDER.gif) | [TE_BEAMTORUS](TE_BEAMTORUS) ![](images/TE_BEAMTORUS.gif) |
| [TE_BEAMRING](TE_BEAMRING) ![](images/TE_BEAMRING.gif) | [TE_LIGHTNING](TE_LIGHTNING) ![](images/no_preview.png) |
| [TE_BEAMSPRITE](TE_BEAMSPRITE) ![](images/TE_BEAMSPRITE.gif) | [TE_BEAMFOLLOW](TE_BEAMFOLLOW) ![](images/TE_BEAMFOLLOW.gif) |
| [TE_KILLBEAM](TE_KILLBEAM) ![](images/no_preview.png) |

### [](#explosions--simple-sprite-effects)Explosions & Simple Sprite Effects

|       |       |
| :---: | :---: |
| [TE_EXPLOSION](TE_EXPLOSION) ![](images/TE_EXPLOSION.gif) | [TE_SMOKE](TE_SMOKE) ![](images/TE_SMOKE.gif) |
| [TE_SPARKS](TE_SPARKS) ![](images/TE_SPARKS.gif) | [TE_SPRITE](TE_SPRITE) ![](images/TE_SPRITE.gif) |
| [TE_GLOWSPRITE](TE_GLOWSPRITE) ![](images/TE_GLOWSPRITE.gif) | [TE_ARMOR_RICOCHET](TE_ARMOR_RICOCHET) ![](images/TE_ARMOR_RICOCHET.gif) |
| [TE_DLIGHT](TE_DLIGHT) ![](images/TE_DLIGHT.gif) | [TE_ELIGHT](TE_ELIGHT) ![](images/TE_ELIGHT.gif) |
| [TE_PLAYERATTACHMENT](TE_PLAYERATTACHMENT) ![](images/TE_PLAYERATTACHMENT.gif) | [TE_KILLPLAYERATTACHMENTS](TE_KILLPLAYERATTACHMENTS) ![](images/no_preview.png) |

### [](#sprite-based-particle-effects)Sprite-based Particle Effects

|       |       |
| :---: | :---: |
| [TE_SPRITETRAIL](TE_SPRITETRAIL) ![](images/TE_SPRITETRAIL.gif) | [TE_BUBBLETRAIL](TE_BUBBLETRAIL) ![](images/TE_BUBBLETRAIL.gif) |
| [TE_LARGEFUNNEL](TE_LARGEFUNNEL) ![](images/TE_LARGEFUNNEL.gif) | [TE_FIZZ](TE_FIZZ) ![](images/TE_FIZZ.gif) |
| [TE_BUBBLES](TE_BUBBLES) ![](images/TE_BUBBLES.gif) | [TE_SPRITE_SPRAY](TE_SPRITE_SPRAY) ![](images/TE_SPRITE_SPRAY.gif) |
| [TE_SPRAY](TE_SPRAY) ![](images/TE_SPRAY.gif) | [TE_BLOODSPRITE](TE_BLOODSPRITE) ![](images/TE_BLOODSPRITE.gif) |
| [TE_FIREFIELD](TE_FIREFIELD) ![](images/TE_FIREFIELD.gif) | [TE_PLAYERSPRITES](TE_PLAYERSPRITES) ![](images/TE_PLAYERSPRITES.gif) |

### [](#quake-style-effects)Quake-style Effects

|       |       |
| :---: | :---: |
| [TE_GUNSHOT](TE_GUNSHOT) ![](images/TE_GUNSHOT.gif) | [TE_TAREXPLOSION](TE_TAREXPLOSION) ![](images/TE_TAREXPLOSION.gif) |
| [TE_EXPLOSION2](TE_EXPLOSION2) ![](images/TE_EXPLOSION2.gif) | [TE_PARTICLEBURST](TE_PARTICLEBURST) ![](images/TE_PARTICLEBURST.gif) |
| [TE_LAVASPLASH](TE_LAVASPLASH) ![](images/TE_LAVASPLASH.gif) | [TE_TELEPORT](TE_TELEPORT) ![](images/TE_TELEPORT.gif) |
| [TE_LINE](TE_LINE) ![](images/TE_LINE.gif) | [TE_SHOWLINE](TE_SHOWLINE) ![](images/TE_SHOWLINE.gif) |
| [TE_BOX](TE_BOX) ![](images/TE_BOX.gif) | [TE_BLOODSTREAM](TE_BLOODSTREAM) ![](images/TE_BLOODSTREAM.gif) |
| [TE_BLOOD](TE_BLOOD) ![](images/TE_BLOOD.gif) |

### [](#gibs--other-model-effects)Gibs & Other Model Effects

|       |       |
| :---: | :---: |
| [TE_MODEL](TE_MODEL) ![](images/TE_MODEL.gif) | [TE_EXPLODEMODEL](TE_EXPLODEMODEL) ![](images/TE_EXPLODEMODEL.gif) |
| [TE_BREAKMODEL](TE_BREAKMODEL) ![](images/TE_BREAKMODEL.gif) | [TE_PROJECTILE](TE_PROJECTILE) ![](images/TE_PROJECTILE.gif) |

### [](#tracer-effects)Tracer Effects

|       |       |
| :---: | :---: |
| [TE_TRACER](TE_TRACER) ![](images/TE_TRACER.gif) | [TE_IMPLOSION](TE_IMPLOSION) ![](images/TE_IMPLOSION.gif) |
| [TE_STREAK_SPLASH](TE_STREAK_SPLASH) ![](images/TE_STREAK_SPLASH.gif) | [TE_USERTRACER](TE_USERTRACER) ![](images/TE_USERTRACER.gif) |

### [](#decals)Decals

I don't recommend using these directly. Use the API functions defined in [CUtility](https://baso88.github.io/SC_AngelScript/docs/CUtility.htm) instead.

|       |       |
| :---: | :---: |
| [TE_DECAL](TE_DECAL) ![](images/TE_DECAL.gif) | [TE_PLAYERDECAL](TE_PLAYERDECAL) ![](images/TE_PLAYERDECAL.gif) |
| [TE_GUNSHOTDECAL](TE_GUNSHOTDECAL) ![](images/TE_GUNSHOTDECAL.gif) | [TE_MULTIGUNSHOT](TE_MULTIGUNSHOT) ![](images/TE_MULTIGUNSHOT.gif) |
| [TE_DECALHIGH](TE_DECALHIGH) ![](images/no_preview.png) | [TE_WORLDDECAL](TE_WORLDDECAL) ![](images/no_preview.png) |
| [TE_WORLDDECALHIGH](TE_WORLDDECALHIGH) ![](images/no_preview.png) | [TE_BSPDECAL](TE_BSPDECAL) ![](images/no_preview.png) |

### [](#miscellaneous)Miscellaneous

|       |       |
| :---: | :---: |
| [TE_TEXTMESSAGE](TE_TEXTMESSAGE)<br/>![](images/no_preview.png) | &nbsp;<br/> ![](images/transparent.png) |


## [](#engine-color-palette)Engine Color Palettes

### [](#engine-palette-1)Palette #1

Palette #1 is slightly modified Quake palette and is used by [TE_PARTICLEBURST](TE_PARTICLEBURST), [TE_BLOOD](TE_BLOOD), [TE_BLOODSTREAM](TE_BLOODSTREAM), and [TE_BLOODSPRITE](TE_BLOODSPRITE) effects.

![](images/engine_palette_1.png)

### [](#engine-palette-2)Palette #2

Palette #2 is used by tracer effects, namely [TE_USERTRACER](TE_USERTRACER) and [TE_STREAK_SPLASH](TE_STREAK_SPLASH). [TE_TRACER](TE_TRACER) uses color #4 from this palette.  

![](images/engine_palette_2.png)

**Notes:**
* This color palette is hardcoded into the engine and **only the first 12 colors are defined** (index 0 through 11).
* Index 4 holds the Default Tracer Color. Its initial value is `{0,0,0}` (Black), but the actual run-time color depends on a value of `tracerred`, `tracergreen` and `tracerblue` cvars. Opacity is determined by `traceralpha` cvar. Default RGB values are `0.8`, `0.8` and `0.4`. Defaut alpha is `0.5`.

## [](#code-comments)Code Comments

Anywhere you see a "sprite" parameter, assume that you can use either a sprite or a model (the same goes for "model" parameters).

When you see a parameter of type "Color", that's referring to a helper class I made. Copy paste this into your script so that the color args work:

```
class Color
{ 
	uint8 r, g, b, a;
	
	Color() { r = g = b = a = 0; }
	Color(uint8 _r, uint8 _g, uint8 _b, uint8 _a = 255 ) { r = _r; g = _g; b = _b; a = _a; }
	Color (Vector v) { r = int(v.x); g = int(v.y); b = int(v.z); a = 255; }
	string ToString() { return "" + r + " " + g + " " + b + " " + a; }
}

const Color RED(255,0,0);
const Color GREEN(0,255,0);
const Color BLUE(0,0,255);
```

[This script](https://github.com/baso88/SC_AngelScript/tree/SC_AngelScript/samples/scripts/plugins/Effects.as) includes all code snippets in one file.
Load the plugin and say `/te #` where `#` is index of the effect you want to test. For example, to test TE_EXPLOSION effect say:

`/te 3`

See [DoEffect()](https://github.com/baso88/SC_AngelScript/blob/c401d89affd5ff386aeca3cf5f04f2ee7b62d5cd/samples/scripts/plugins/Effects.as#L1175) function for more information.
Some of these functions have [API equivalents](https://baso88.github.io/SC_AngelScript/docs/CUtility.htm), so just use those unless you have special needs.
