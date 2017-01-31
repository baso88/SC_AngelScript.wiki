### [](#introduction)Introduction:

Temporary entities are like normal entities except that they automatically kill themselves, use less bandwidth, and don't crash the map if there are too many of them. All effects are visual only and don't deal any damage or interact with other entities. Everything here is created using [NetworkMessage](NetworkMessage), which lets you control which players can see the effect.

The point of this page is to demonstrate what each of the TE_* effects do and how you can customize them. Some of these effects can be created via API functions, but using NetworkMessages can give you a little more flexibility in those cases.

Everything I know is from [this post](https://forums.alliedmods.net/showpost.php?p=1480471&postcount=2) and my own testing. I probably made some mistakes, and I couldn't get all effects to work. Let me (w00tguy) know of any inaccuracies or if you were able to get [TE_LIGHTNING](TE_LIGHTNING) or [TE_BSPDECAL](TE_BSPDECAL) to work.

See the [Code Comments](#code-comments) section or the [example script](http://w00tguy.no-ip.org/files/te_gifs/Effects.as) if the code snippets are unclear and/or don't work for you.

### [](#contents)Contents:

*   [Beam Effects](#beam-effects)  
*   [Explosions & Simple Sprite Effects](#explosions--simple-sprite-effects)  
*   [Sprite-based Particle Effects](#sprite-based-particle-effects)  
*   [Quake-style Effects](#quake-style-effects)  
*   [Gibs & Other Model Effects](#gibs--other-model-effects)  
*   [Tracer Effects](#tracer-effects)  
*   [Decals](#decals)  
*   [Miscellaneous](#miscellaneous)  

## [](#beam-effects)Beam Effects

|       |       |
| :---: | :---: |
| [TE_BEAMPOINTS](TE_BEAMPOINTS) ![](images/TE_BEAMPOINTS.gif) | [TE_BEAMENTPOINT](TE_BEAMENTPOINT) ![](images/TE_BEAMENTPOINT.gif) |
| [TE_BEAMENTS](TE_BEAMENTS) ![](images/TE_BEAMENTS.gif) | [TE_BEAMDISK](TE_BEAMDISK) ![](images/TE_BEAMDISK.gif) |
| [TE_BEAMCYLINDER](TE_BEAMCYLINDER) ![](images/TE_BEAMCYLINDER.gif) | [TE_BEAMTORUS](TE_BEAMTORUS) ![](images/TE_BEAMTORUS.gif) |
| [TE_BEAMRING](TE_BEAMRING) ![](images/TE_BEAMRING.gif) | [TE_LIGHTNING](TE_LIGHTNING) |
| [TE_BEAMSPRITE](TE_BEAMSPRITE) ![](images/TE_BEAMSPRITE.gif) | [TE_BEAMFOLLOW](TE_BEAMFOLLOW) ![](images/TE_BEAMFOLLOW.gif) |
| [TE_KILLBEAM](TE_KILLBEAM) |

## [](#explosions--simple-sprite-effects)Explosions & Simple Sprite Effects

|       |       |
| :---: | :---: |
| [TE_EXPLOSION](TE_EXPLOSION) ![](images/TE_EXPLOSION.gif) | [TE_SMOKE](TE_SMOKE) ![](images/TE_SMOKE.gif) |
| [TE_SPARKS](TE_SPARKS) ![](images/TE_SPARKS.gif) | [TE_SPRITE](TE_SPRITE) ![](images/TE_SPRITE.gif) |
| [TE_GLOWSPRITE](TE_GLOWSPRITE) ![](images/TE_GLOWSPRITE.gif) | [TE_ARMOR_RICOCHET](TE_ARMOR_RICOCHET) ![](images/TE_ARMOR_RICOCHET.gif) |
| [TE_DLIGHT](TE_DLIGHT) ![](images/TE_DLIGHT.gif) | [TE_ELIGHT](TE_ELIGHT) ![](images/TE_ELIGHT.gif) |
| [TE_PLAYERATTACHMENT](TE_PLAYERATTACHMENT) ![](images/TE_PLAYERATTACHMENT.gif) | [TE_KILLPLAYERATTACHMENTS](TE_KILLPLAYERATTACHMENTS) |

## [](#sprite-based-particle-effects)Sprite-based Particle Effects

|       |       |
| :---: | :---: |
| [TE_SPRITETRAIL](TE_SPRITETRAIL) ![](images/TE_SPRITETRAIL.gif) | [TE_BUBBLETRAIL](TE_BUBBLETRAIL) ![](images/TE_BUBBLETRAIL.gif) |
| [TE_LARGEFUNNEL](TE_LARGEFUNNEL) ![](images/TE_LARGEFUNNEL.gif) | [TE_FIZZ](TE_FIZZ) ![](images/TE_FIZZ.gif) |
| [TE_BUBBLES](TE_BUBBLES) ![](images/TE_BUBBLES.gif) | [TE_SPRITE_SPRAY](TE_SPRITE_SPRAY) ![](images/TE_SPRITE_SPRAY.gif) |
| [TE_SPRAY](TE_SPRAY) ![](images/TE_SPRAY.gif) | [TE_BLOODSPRITE](TE_BLOODSPRITE) ![](images/TE_BLOODSPRITE.gif) |
| [TE_FIREFIELD](TE_FIREFIELD) ![](images/TE_FIREFIELD.gif) | [TE_PLAYERSPRITES](TE_PLAYERSPRITES) ![](images/TE_PLAYERSPRITES.gif) |

## [](#quake-style-effects)Quake-style Effects

|       |       |
| :---: | :---: |
| [TE_GUNSHOT](TE_GUNSHOT) ![](images/TE_GUNSHOT.gif) | [TE_TAREXPLOSION](TE_TAREXPLOSION) ![](images/TE_TAREXPLOSION.gif) |
| [TE_EXPLOSION2](TE_EXPLOSION2) ![](images/TE_EXPLOSION2.gif) | [TE_PARTICLEBURST](TE_PARTICLEBURST) ![](images/TE_PARTICLEBURST.gif) |
| [TE_LAVASPLASH](TE_LAVASPLASH) ![](images/TE_LAVASPLASH.gif) | [TE_TELEPORT](TE_TELEPORT) ![](images/TE_TELEPORT.gif) |
| [TE_LINE](TE_LINE) ![](images/TE_LINE.gif) | [TE_SHOWLINE](TE_SHOWLINE) ![](images/TE_SHOWLINE.gif) |
| [TE_BOX](TE_BOX) ![](images/TE_BOX.gif) | [TE_BLOODSTREAM](TE_BLOODSTREAM) ![](images/TE_BLOODSTREAM.gif) |
| [TE_BLOOD](TE_BLOOD) ![](images/TE_BLOOD.gif) |

## [](#gibs--other-model-effects)Gibs & Other Model Effects

|       |       |
| :---: | :---: |
| [TE_MODEL](TE_MODEL) ![](images/TE_MODEL.gif) | [TE_EXPLODEMODEL](TE_EXPLODEMODEL) ![](images/TE_EXPLODEMODEL.gif) |
| [TE_BREAKMODEL](TE_BREAKMODEL) ![](images/TE_BREAKMODEL.gif) | [TE_PROJECTILE](TE_PROJECTILE) ![](images/TE_PROJECTILE.gif) |

## [](#tracer-effects)Tracer Effects

|       |       |
| :---: | :---: |
| [TE_TRACER](TE_TRACER) ![](images/TE_TRACER.gif) | [TE_IMPLOSION](TE_IMPLOSION) ![](images/TE_IMPLOSION.gif) |
| [TE_STREAK_SPLASH](TE_STREAK_SPLASH) ![](images/TE_STREAK_SPLASH.gif) | [TE_USERTRACER](TE_USERTRACER) ![](images/TE_USERTRACER.gif) |

## [](#decals)Decals

I don't recommend using these directly. Use the API functions defined in CUtility instead.

|       |       |
| :---: | :---: |
| [TE_DECAL](TE_DECAL) ![](images/TE_DECAL.gif) | [TE_PLAYERDECAL](TE_PLAYERDECAL) ![](images/TE_PLAYERDECAL.gif) |
| [TE_GUNSHOTDECAL](TE_GUNSHOTDECAL) ![](images/TE_GUNSHOTDECAL.gif) | [TE_MULTIGUNSHOT](TE_MULTIGUNSHOT) ![](images/TE_MULTIGUNSHOT.gif) |
| [TE_DECALHIGH](TE_DECALHIGH) | [TE_WORLDDECAL](TE_WORLDDECAL) |
| [TE_WORLDDECALHIGH](TE_WORLDDECALHIGH) | [TE_BSPDECAL](TE_BSPDECAL) |

### [](#miscellaneous)Miscellaneous:

[TE_TEXTMESSAGE](TE_TEXTMESSAGE)

#### [](#engine-palette-1)Engine palette #1

*   used with [TE_PARTICLEBURST](TE_PARTICLEBURST), [TE_BLOOD](TE_BLOOD), [TE_BLOODSTREAM](TE_BLOODSTREAM), and [TE_BLOODSPRITE](TE_BLOODSPRITE)

![](images/engine_palette_1.png)

#### [](#engine-palette-2)Engine palette #2

*   used with [TE_STREAK_SPLASH](TE_STREAK_SPLASH) and [TE_USERTRACER](TE_USERTRACER)
*   **Note: Indexes greater than 11 are [technically undefined](http://forums.svencoop.com/showthread.php/43898-Change-crowbar-sound-on-hitting-snow?p=520649&viewfull=1#post520649), so you may just get a random color instead of what you see here**

![](images/engine_palette_2.png)

### [](#code-comments)Code Comments:

Anywhere you see a "sprite" parameter, assume that you can use either a sprite or a model (the same goes for "model" parameters).

When you see a parameter of type "Color", that's referring to a helper class I made. Copy paste this into your script so that the color args work:

```
class Color
{ 
	uint8 r, g, b, a;
	Color() { r = g = b = a = 0; }
	Color(uint8 r, uint8 g, uint8 b) { this.r = r; this.g = g; this.b = b; this.a = 255; }
	Color(uint8 r, uint8 g, uint8 b, uint8 a) { this.r = r; this.g = g; this.b = b; this.a = a; }
	Color(float r, float g, float b, float a) { this.r = uint8(r); this.g = uint8(g); this.b = uint8(b); this.a = uint8(a); }
	Color (Vector v) { this.r = uint8(v.x); this.g = uint8(v.y); this.b = uint8(v.z); this.a = 255; }
	string ToString() { return "" + r + " " + g + " " + b + " " + a; }
	Vector getRGB() { return Vector(r, g, b); }
}

Color PURPLE = Color(127,0,255);
Color WHITE  = Color(255,255,255);
```

[This script](http://w00tguy.no-ip.org/files/te_gifs/Effects.as) includes all code snippets in one file. Enable/disable lines in the doEffect() function to test out different effects. Some of these functions have API equivalents, so just use those unless you have special needs.
