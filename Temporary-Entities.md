### [](#introduction)Introduction:

Temporary entities are like normal entities except that they automatically kill themselves, use less bandwidth, and don't crash the map if there are too many of them. All effects are visual only and don't deal any damage or interact with other entities. Everything here is created using [NetworkMessage](/baso88/SC_AngelScript/wiki/NetworkMessage), which lets you control which players can see the effect.

The point of this page is to demonstrate what each of the TE_* effects do and how you can customize them. Some of these effects can be created via API functions, but using NetworkMessages can give you a little more flexibility in those cases.

Everything I know is from [this post](https://forums.alliedmods.net/showpost.php?p=1480471&postcount=2) and my own testing. I probably made some mistakes, and I couldn't get all effects to work. Let me (w00tguy) know of any inaccuracies or if you were able to get [TE_LIGHTNING](/baso88/SC_AngelScript/wiki/TE_LIGHTNING) or [TE_BSPDECAL](/baso88/SC_AngelScript/wiki/TE_BSPDECAL) to work.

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

<table>

<thead>

<tr>

<th align="center"><span></span></th>

<th align="center"><span></span></th>

</tr>

</thead>

<tbody>

<tr>

<td align="center">[TE_BEAMPOINTS](/baso88/SC_AngelScript/wiki/TE_BEAMPOINTS)  
![](https://camo.githubusercontent.com/bc6a026dbcfeb67e9858b6be17e8f0d7d28d0c60/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d504f494e54532e474946)</td>

<td align="center">[TE_BEAMENTPOINT](/baso88/SC_AngelScript/wiki/TE_BEAMENTPOINT)  
![](https://camo.githubusercontent.com/bbb6a4c39a0cd3adc46058a05cf89f4918ccd8a4/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d454e54504f494e542e474946)</td>

</tr>

<tr>

<td align="center">[TE_BEAMENTS](/baso88/SC_AngelScript/wiki/TE_BEAMENTS)  
![](https://camo.githubusercontent.com/fea7113e9910a684f736050cece1527bd50421de/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d454e54532e474946)</td>

<td align="center">[TE_BEAMDISK](/baso88/SC_AngelScript/wiki/TE_BEAMDISK)  
![](https://camo.githubusercontent.com/9d17e2bb9fe2caa6fc9c1bb1e076b297096b964a/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d4449534b2e474946)</td>

</tr>

<tr>

<td align="center">[TE_BEAMCYLINDER](/baso88/SC_AngelScript/wiki/TE_BEAMCYLINDER)  
![](https://camo.githubusercontent.com/006d1e02d8a08e9891d4626b988a56a0953aae24/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d43594c494e4445522e474946)</td>

<td align="center">[TE_BEAMTORUS](/baso88/SC_AngelScript/wiki/TE_BEAMTORUS)  
![](https://camo.githubusercontent.com/2a2d84fb3d02b3364c26ad6a23ee3cb91c810983/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d544f5255532e474946)</td>

</tr>

<tr>

<td align="center">[TE_BEAMRING](/baso88/SC_AngelScript/wiki/TE_BEAMRING)  
![](https://camo.githubusercontent.com/df087e3aa96672449f1ed182d9bd0e008b794f19/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d52494e472e474946)</td>

<td align="center">[TE_LIGHTNING](/baso88/SC_AngelScript/wiki/TE_LIGHTNING)  
???</td>

</tr>

<tr>

<td align="center">[TE_BEAMSPRITE](/baso88/SC_AngelScript/wiki/TE_BEAMSPRITE)  
![](https://camo.githubusercontent.com/58bf3844b3fc0864a53d2fc982dcab4356c58a3b/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d5350524954452e474946)</td>

<td align="center">[TE_BEAMFOLLOW](/baso88/SC_AngelScript/wiki/TE_BEAMFOLLOW)  
![](https://camo.githubusercontent.com/9aa3a5b4598b34458104e1cab47b1cb65a4e0ffd/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4245414d464f4c4c4f572e474946)</td>

</tr>

<tr>

<td align="center">[TE_KILLBEAM](/baso88/SC_AngelScript/wiki/TE_KILLBEAM)</td>

</tr>

</tbody>

</table>

## [](#explosions--simple-sprite-effects)Explosions & Simple Sprite Effects

<table>

<thead>

<tr>

<th align="center"><span></span></th>

<th align="center"><span></span></th>

</tr>

</thead>

<tbody>

<tr>

<td align="center">[TE_EXPLOSION](/baso88/SC_AngelScript/wiki/TE_EXPLOSION)  
![](https://camo.githubusercontent.com/cd0261adc52b6ca1495b37a1b19a8f404fffef5f/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4558504c4f53494f4e2e474946)</td>

<td align="center">[TE_SMOKE](/baso88/SC_AngelScript/wiki/TE_SMOKE)  
![](https://camo.githubusercontent.com/1a0532d4e1b5264ad69c1a7e46c5a98b7960afa9/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f534d4f4b452e474946)</td>

</tr>

<tr>

<td align="center">[TE_SPARKS](/baso88/SC_AngelScript/wiki/TE_SPARKS)  
![](https://camo.githubusercontent.com/948d3d9094d147ee826bdfaf87ff72ddc8b2fbde/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f535041524b532e474946)</td>

<td align="center">[TE_SPRITE](/baso88/SC_AngelScript/wiki/TE_SPRITE)  
![](https://camo.githubusercontent.com/a000ca5ad7d0d56985d2b04ecac8871c55fecfcc/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f5350524954452e474946)</td>

</tr>

<tr>

<td align="center">[TE_GLOWSPRITE](/baso88/SC_AngelScript/wiki/TE_GLOWSPRITE)  
![](https://camo.githubusercontent.com/0a68cc423e973ece68d3e0f18065960724fc966c/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f474c4f575350524954452e474946)</td>

<td align="center">[TE_ARMOR_RICOCHET](/baso88/SC_AngelScript/wiki/TE_ARMOR_RICOCHET)  
![](https://camo.githubusercontent.com/0b097a828904d3cb3d0c9f5bacc27ac46ecfa6e6/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f41524d4f525f5249434f434845542e474946)</td>

</tr>

<tr>

<td align="center">[TE_DLIGHT](/baso88/SC_AngelScript/wiki/TE_DLIGHT)  
![](https://camo.githubusercontent.com/1ca09d18a46a45d510988380c3b55f4b266b2237/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f444c494748542e474946)</td>

<td align="center">[TE_ELIGHT](/baso88/SC_AngelScript/wiki/TE_ELIGHT)  
![](https://camo.githubusercontent.com/b3c6728db50b9ca3d121ea1b7979544c1f3ad59d/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f454c494748542e474946)</td>

</tr>

<tr>

<td align="center">[TE_PLAYERATTACHMENT](/baso88/SC_AngelScript/wiki/TE_PLAYERATTACHMENT)  
![](https://camo.githubusercontent.com/efe1501f0a472e0748379bbaa634a799d127322b/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f504c415945524154544143484d454e542e474946)</td>

<td align="center">[TE_KILLPLAYERATTACHMENTS](/baso88/SC_AngelScript/wiki/TE_KILLPLAYERATTACHMENTS)</td>

</tr>

</tbody>

</table>

## [](#sprite-based-particle-effects)Sprite-based Particle Effects

<table>

<thead>

<tr>

<th align="center"><span></span></th>

<th align="center"><span></span></th>

</tr>

</thead>

<tbody>

<tr>

<td align="center">[TE_SPRITETRAIL](/baso88/SC_AngelScript/wiki/TE_SPRITETRAIL)  
![](https://camo.githubusercontent.com/3c7e2f3aec54031916e11a30d4b631da57b6a756/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f535052495445545241494c2e474946)</td>

<td align="center">[TE_BUBBLETRAIL](/baso88/SC_AngelScript/wiki/TE_BUBBLETRAIL)  
![](https://camo.githubusercontent.com/8085f490952f3549e7624c110efa76aa3d6ce268/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f425542424c45545241494c2e474946)</td>

</tr>

<tr>

<td align="center">[TE_LARGEFUNNEL](/baso88/SC_AngelScript/wiki/TE_LARGEFUNNEL)  
![](https://camo.githubusercontent.com/c452c190c1d0233651905dd02fdc9856c4805d4f/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4c4152474546554e4e454c2e474946)</td>

<td align="center">[TE_FIZZ](/baso88/SC_AngelScript/wiki/TE_FIZZ)  
![](https://camo.githubusercontent.com/5c8c598c1bea994baf84f58497076ac2f3cd4f82/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f46495a5a2e474946)</td>

</tr>

<tr>

<td align="center">[TE_BUBBLES](/baso88/SC_AngelScript/wiki/TE_BUBBLES)  
![](https://camo.githubusercontent.com/5390fd2dc20b8eddc02692fa68af14b3370e88e3/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f425542424c45532e474946)</td>

<td align="center">[TE_SPRITE_SPRAY](/baso88/SC_AngelScript/wiki/TE_SPRITE_SPRAY)  
![](https://camo.githubusercontent.com/71f72c343ce6dc61c2ca26a20e76fb601d41f3ff/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f5350524954455f53505241592e474946)</td>

</tr>

<tr>

<td align="center">[TE_SPRAY](/baso88/SC_AngelScript/wiki/TE_SPRAY)  
![](https://camo.githubusercontent.com/d36a66ac293185a78081081ee58d9ee376321de4/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f53505241592e474946)</td>

<td align="center">[TE_BLOODSPRITE](/baso88/SC_AngelScript/wiki/TE_BLOODSPRITE)  
![](https://camo.githubusercontent.com/b923cbc789ce5db06f97a7fe47aa68130fdac441/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f424c4f4f445350524954452e474946)</td>

</tr>

<tr>

<td align="center">[TE_FIREFIELD](/baso88/SC_AngelScript/wiki/TE_FIREFIELD)  
![](https://camo.githubusercontent.com/27a982dbafd235fc3518efbc084653f6e8b013a4/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f464952454649454c442e474946)</td>

<td align="center">[TE_PLAYERSPRITES](/baso88/SC_AngelScript/wiki/TE_PLAYERSPRITES)  
![](https://camo.githubusercontent.com/cf876397ab4ecd7973d9633de07243710ce21115/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f504c41594552535052495445532e474946)</td>

</tr>

</tbody>

</table>

## [](#quake-style-effects)Quake-style Effects

<table>

<thead>

<tr>

<th align="center"><span></span></th>

<th align="center"><span></span></th>

</tr>

</thead>

<tbody>

<tr>

<td align="center">[TE_GUNSHOT](/baso88/SC_AngelScript/wiki/TE_GUNSHOT)  
![](https://camo.githubusercontent.com/1b625e061b3fc25daf41aa98a704580b3210f5e4/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f47554e53484f542e474946)</td>

<td align="center">[TE_TAREXPLOSION](/baso88/SC_AngelScript/wiki/TE_TAREXPLOSION)  
![](https://camo.githubusercontent.com/813d22e991d41576beb4a9ce7698031950c6378a/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f5441524558504c4f53494f4e2e474946)</td>

</tr>

<tr>

<td align="center">[TE_EXPLOSION2](/baso88/SC_AngelScript/wiki/TE_EXPLOSION2)  
![](https://camo.githubusercontent.com/0e3728c49b28141c7b7df4c6f807ee4df59775a1/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4558504c4f53494f4e322e474946)</td>

<td align="center">[TE_PARTICLEBURST](/baso88/SC_AngelScript/wiki/TE_PARTICLEBURST)  
![](https://camo.githubusercontent.com/9d7233926f45464dea474e93d645c5c26f2497c5/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f5041525449434c4542555253542e474946)</td>

</tr>

<tr>

<td align="center">[TE_LAVASPLASH](/baso88/SC_AngelScript/wiki/TE_LAVASPLASH)  
![](https://camo.githubusercontent.com/8f8361925049f870a032be0ecb7ef3d9f52120e3/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4c41564153504c4153482e474946)</td>

<td align="center">[TE_TELEPORT](/baso88/SC_AngelScript/wiki/TE_TELEPORT)  
![](https://camo.githubusercontent.com/022c9e46df10d2203f2162c6aa69689095693248/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f54454c45504f52542e474946)</td>

</tr>

<tr>

<td align="center">[TE_LINE](/baso88/SC_AngelScript/wiki/TE_LINE)  
![](https://camo.githubusercontent.com/851b41313925211d6996fc2301a5a78033a90242/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4c494e452e474946)</td>

<td align="center">[TE_SHOWLINE](/baso88/SC_AngelScript/wiki/TE_SHOWLINE)  
![](https://camo.githubusercontent.com/20e98d18f99cdda16ec51ba84c422307d78b1768/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f53484f574c494e452e474946)</td>

</tr>

<tr>

<td align="center">[TE_BOX](/baso88/SC_AngelScript/wiki/TE_BOX)  
![](https://camo.githubusercontent.com/a4cc26d5dd374b51422ca974c32392e9d87f939c/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f424f582e474946)</td>

<td align="center">[TE_BLOODSTREAM](/baso88/SC_AngelScript/wiki/TE_BLOODSTREAM)  
![](https://camo.githubusercontent.com/6f2d9df2a33d28da95f27149368a59f4a98faf65/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f424c4f4f4453545245414d2e474946)</td>

</tr>

<tr>

<td align="center">[TE_BLOOD](/baso88/SC_AngelScript/wiki/TE_BLOOD)  
![](https://camo.githubusercontent.com/438d2f5d486fc982e9f3edaddbc7b543ca024924/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f424c4f4f442e474946)</td>

</tr>

</tbody>

</table>

## [](#gibs--other-model-effects)Gibs & Other Model Effects

<table>

<thead>

<tr>

<th align="center"><span></span></th>

<th align="center"><span></span></th>

</tr>

</thead>

<tbody>

<tr>

<td align="center">[TE_MODEL](/baso88/SC_AngelScript/wiki/TE_MODEL)  
![](https://camo.githubusercontent.com/4bdcc0df7b0b58d6e6218daa02bd50f1a8ee121c/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4d4f44454c2e474946)</td>

<td align="center">[TE_EXPLODEMODEL](/baso88/SC_AngelScript/wiki/TE_EXPLODEMODEL)  
![](https://camo.githubusercontent.com/7dac5c7985f238e5f3a757e39ee1476185514edb/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4558504c4f44454d4f44454c2e474946)</td>

</tr>

<tr>

<td align="center">[TE_BREAKMODEL](/baso88/SC_AngelScript/wiki/TE_BREAKMODEL)  
![](https://camo.githubusercontent.com/bb97eb29b03a7a12a89ebe98182772fcdee6a53f/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f425245414b4d4f44454c2e474946)</td>

<td align="center">[TE_PROJECTILE](/baso88/SC_AngelScript/wiki/TE_PROJECTILE)  
![](https://camo.githubusercontent.com/5a3e9ea309fbccfb74af69492c6f0532a30efa8b/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f50524f4a454354494c452e474946)</td>

</tr>

</tbody>

</table>

## [](#tracer-effects)Tracer Effects

<table>

<thead>

<tr>

<th align="center"><span></span></th>

<th align="center"><span></span></th>

</tr>

</thead>

<tbody>

<tr>

<td align="center">[TE_TRACER](/baso88/SC_AngelScript/wiki/TE_TRACER)  
![](https://camo.githubusercontent.com/9100fb84258df7683e642a5f9e086644e31107fb/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f5452414345522e474946)</td>

<td align="center">[TE_IMPLOSION](/baso88/SC_AngelScript/wiki/TE_IMPLOSION)  
![](https://camo.githubusercontent.com/51b02b4d5d6ea7090f3d25c3481f1068f0766ada/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f494d504c4f53494f4e2e474946)</td>

</tr>

<tr>

<td align="center">[TE_STREAK_SPLASH](/baso88/SC_AngelScript/wiki/TE_STREAK_SPLASH)  
![](https://camo.githubusercontent.com/5bb749c2e53ebb5709ac14c99bac710150e7385e/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f53545245414b5f53504c4153482e474946)</td>

<td align="center">[TE_USERTRACER](/baso88/SC_AngelScript/wiki/TE_USERTRACER)  
![](https://camo.githubusercontent.com/8872feae3920f7881cc88398dc5120024a860f4a/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f555345525452414345522e474946)</td>

</tr>

</tbody>

</table>

## [](#decals)Decals

I don't recommend using these directly. Use the API functions defined in CUtility instead.

<table>

<thead>

<tr>

<th align="center"><span></span></th>

<th align="center"><span></span></th>

</tr>

</thead>

<tbody>

<tr>

<td align="center">[TE_DECAL](/baso88/SC_AngelScript/wiki/TE_DECAL)  
![](https://camo.githubusercontent.com/2947258886c536d3375880e7aa192af7fb2349ad/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f444543414c2e474946)</td>

<td align="center">[TE_PLAYERDECAL](/baso88/SC_AngelScript/wiki/TE_PLAYERDECAL)  
![](https://camo.githubusercontent.com/7694fad18edd7aadca870b078295d0a2f48f735c/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f504c41594552444543414c2e474946)</td>

</tr>

<tr>

<td align="center">[TE_GUNSHOTDECAL](/baso88/SC_AngelScript/wiki/TE_GUNSHOTDECAL)  
![](https://camo.githubusercontent.com/435dd8bf09a9a4025c7f5e6d26bb27e4d9efb80c/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f47554e53484f54444543414c2e474946)</td>

<td align="center">[TE_MULTIGUNSHOT](/baso88/SC_AngelScript/wiki/TE_MULTIGUNSHOT)  
![](https://camo.githubusercontent.com/564d796e56fc97cd4b6c5229a4859ba4ba8f8d22/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4d554c544947554e53484f542e474946)</td>

</tr>

<tr>

<td align="center">[TE_DECALHIGH](/baso88/SC_AngelScript/wiki/TE_DECALHIGH)</td>

<td align="center">[TE_WORLDDECAL](/baso88/SC_AngelScript/wiki/TE_WORLDDECAL)</td>

</tr>

<tr>

<td align="center">[TE_WORLDDECALHIGH](/baso88/SC_AngelScript/wiki/TE_WORLDDECALHIGH)</td>

<td align="center">[TE_BSPDECAL](/baso88/SC_AngelScript/wiki/TE_BSPDECAL)</td>

</tr>

</tbody>

</table>

### [](#miscellaneous)Miscellaneous:

[TE_TEXTMESSAGE](/baso88/SC_AngelScript/wiki/TE_TEXTMESSAGE)

#### [](#engine-pallete-1)Engine pallete #1

*   used with [TE_PARTICLEBURST](/baso88/SC_AngelScript/wiki/TE_PARTICLEBURST), [TE_BLOOD](/baso88/SC_AngelScript/wiki/TE_BLOOD), [TE_BLOODSTREAM](/baso88/SC_AngelScript/wiki/TE_BLOODSTREAM), and [TE_BLOODSPRITE](/baso88/SC_AngelScript/wiki/TE_BLOODSPRITE)

![](https://camo.githubusercontent.com/f01e0d040297f8a26bc962bd71b803b475daebf4/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f636f6c6f7273312e706e67)

#### [](#engine-pallete-2)Engine pallete #2

*   used with [TE_STREAK_SPLASH](/baso88/SC_AngelScript/wiki/TE_STREAK_SPLASH) and [TE_USERTRACER](/baso88/SC_AngelScript/wiki/TE_USERTRACER)
*   **Note: Indexes greater than 11 are [technically undefined](http://forums.svencoop.com/showthread.php/43898-Change-crowbar-sound-on-hitting-snow?p=520649&viewfull=1#post520649), so you may just get a random color instead of what you see here**

![](https://camo.githubusercontent.com/d0a479eb5ad2c3fd99696a143d3f9045d711bbf4/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f636f6c6f7273322e706e67)

### [](#code-comments)Code Comments:

Anywhere you see a "sprite" parameter, assume that you can use either a sprite or a model (the same goes for "model" parameters).

When you see a parameter of type "Color", that's referring to a helper class I made. Copy paste this into your script so that the color args work:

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

[This script](http://w00tguy.no-ip.org/files/te_gifs/Effects.as) includes all code snippets in one file. Enable/disable lines in the doEffect() function to test out different effects. Some of these functions have API equivalents, so just use those unless you have special needs.