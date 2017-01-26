The sound system allows you to play sounds, sentences and sentence groups, complete with sound replacement.

HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/CSoundEngine.htm).

Implemented in the CSoundEngine class.

A single global instance exists:

    CSoundEngine g_SoundSystem;

### [](#constants)Constants

#### [](#sound_channel)SOUND_CHANNEL

Sound channels represent a number of audio channels that can simultaneously play sounds for any given entity. Note that despite what the name of some channels might imply, none of them are intended for any particular type of sound, with the exception of CHAN_STATIC due to its special behavior in networking code.

<table>

<thead>

<tr>

<th>Channel</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>CHAN_AUTO</td>

<td>Automatically selects a channel for use. You cannot stop sounds while using this channel with StopSound, or in conjunction with the SND_STOP flag.</td>

</tr>

<tr>

<td>CHAN_WEAPON</td>

<td>Sound channel recommended for weapons.</td>

</tr>

<tr>

<td>CHAN_VOICE</td>

<td>Sound channel recommended for voice (speaking).</td>

</tr>

<tr>

<td>CHAN_ITEM</td>

<td>Sound channel recommended for items (pickup sounds, etc).</td>

</tr>

<tr>

<td>CHAN_BODY</td>

<td>Sound channel recommended for body events (footsteps, clothes, etc).</td>

</tr>

<tr>

<td>CHAN_STREAM</td>

<td>General purpose channel.</td>

</tr>

<tr>

<td>CHAN_STATIC</td>

<td>Channel used for sounds that loop, or sounds that play for a long time (e.g. music). Is always sent to players, even if they are not within the Potentially Audible Set (i.e. outside of the audible range).</td>

</tr>

<tr>

<td>CHAN_NETWORKVOICE_BASE</td>

<td>Reserved for player voice data. Do not use.</td>

</tr>

<tr>

<td>CHAN_NETWORKVOICE_END</td>

<td>Reserved for player voice data. Do not use.</td>

</tr>

</tbody>

</table>

#### [](#sound-flags)Sound flags

<table>

<thead>

<tr>

<th>Constant</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>SND_VOLUME</td>

<td>If set, a volume other than 1 is used. Do not use directly, automatically set.</td>

</tr>

<tr>

<td>SND_PITCH</td>

<td>If set, a pitch other than 100 is used. Do not use directly, automatically set.</td>

</tr>

<tr>

<td>SND_ATTENUATION</td>

<td>If set, an attenuation other than ATTN_NORM is used. Do not use directly, automatically set.</td>

</tr>

<tr>

<td>SND_ORIGIN</td>

<td>If set, an origin is sent instead of using the entity origin. Do not use directly, automatically set.</td>

</tr>

<tr>

<td>SND_ENT</td>

<td>If set, the sound is being played for an entity and its origin should be used. Do not use directly, automatically set.</td>

</tr>

<tr>

<td>SND_STOP</td>

<td>Tells the client to stop playing a sound.</td>

</tr>

<tr>

<td>SND_CHANGE_VOL</td>

<td>If set, instead of restarting the sound, just changes its volume.</td>

</tr>

<tr>

<td>SND_CHANGE_PITCH</td>

<td>If set, instead of restarting the sound, just changes its pitch.</td>

</tr>

<tr>

<td>SND_SENTENCE</td>

<td>If set, this is a sentence. Do not use directly, automatically set.</td>

</tr>

<tr>

<td>SND_REFRESH</td>

<td>If set, the sound is refreshed so clients that previously did not receive the sound due to not being in the Potentially Audible Set (for all channels except CHAN_STATIC) or not on the server when the sound started (all channels) will still hear it.</td>

</tr>

<tr>

<td>SND_FORCE_SINGLE</td>

<td>If set, the sound will not loop even if it normally would, e.g. if it has a cue point.</td>

</tr>

<tr>

<td>SND_FORCE_LOOP</td>

<td>If set, the sound will loop even if it normally wouldn't, e.g. if it does not have a cue point.</td>

</tr>

<tr>

<td>SND_LINEAR</td>

<td>If set, the given attenuation has linear falloff. See [Attenuation](/baso88/SC_AngelScript/wiki/SoundSystem#Attenuation).</td>

</tr>

<tr>

<td>SND_SKIP_ORIGIN_USE_ENT</td>

<td>Don't send the sound's origin, instead, rely on entity index to re-create origin on client dll.</td>

</tr>

</tbody>

</table>

#### [](#attenuation)Attenuation

Attenuation affects sound falloff.

Falloff normally occurs between 64 and ( 4 / attenuation ) * 256\. The flag SND_LINEAR can override this to provide a custom falloff range. When SND_LINEAR is used, the attenuation value is defined as follows: The lower 4 bits are minimum falloff, the higher 4 bits are maximum falloff. Minimum is multiplied by 256, maximum is multiplied by 256 and added to 32.

<table>

<thead>

<tr>

<th>Constant</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>const float ATTN_NONE</td>

<td>No attenuation is applied. Falloff is defined as minimum and maximum 10000\. Equivalent to ambient_generic "play everywhere" flag.</td>

</tr>

<tr>

<td>const float ATTN_NORM</td>

<td>Normal attenuation. Equivalent to ambient_generic "large radius" flag.</td>

</tr>

<tr>

<td>const float ATTN_IDLE</td>

<td>Idle attenuation. Equivalent to ambient_generic "small radius" flag.</td>

</tr>

<tr>

<td>const float ATTN_STATIC</td>

<td>Static attenuation. Equivalent to ambient_generic "medium radius" flag.</td>

</tr>

</tbody>

</table>

#### [](#pitch)Pitch

Pitch affects playback speed and can be used to simulate different voice depths.

Values are possible in the range [0, 255], where 255 is very high.

<table>

<thead>

<tr>

<th>Constant</th>

<th>Value</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>PITCH_NORM</td>

<td>100</td>

<td>Non-pitch shifted.</td>

</tr>

<tr>

<td>PITCH_LOW</td>

<td>95</td>

<td>Low pitch. Can be used for deep voices.</td>

</tr>

<tr>

<td>PITCH_HIGH</td>

<td>120</td>

<td>High pitch. Can be used for high voices (helium, children, etc).</td>

</tr>

</tbody>

</table>

#### [](#other)Other

<table>

<thead>

<tr>

<th>Constant</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>const float VOL_NORM</td>

<td>Normal volume level.</td>

</tr>

</tbody>

</table>

### [](#methods)Methods

#### [](#precachesound)PrecacheSound

    void PrecacheSound(const string& in szFilename)

This method allows you to precache a sound for use. Sounds must be precached in MapInit or an entity's Precache method.

The file path starts in sound/.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szFilename</td>

<td>Name of the file to precache.</td>

</tr>

</tbody>

</table>

#### [](#findsoundreplacementsample)FindSoundReplacementSample

    string FindSoundReplacementSample(CBaseEntity@ pEntity, const string& in szSample) const

Finds the sound replacement sample for the given entity and sample. If the sample is replaced, it will return the sample that is used instead. Otherwise, szSample is returned.

Both the entity's sound replacement file as well as the global file will be checked.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pEntity</td>

<td>Entity whose sound replacement file will be checked. Must be valid.</td>

</tr>

<tr>

<td>szSample</td>

<td>Sample to look up.</td>

</tr>

</tbody>

</table>

#### [](#playsound)PlaySound

    void PlaySound(edict_t@ entity, SOUND_CHANNEL channel, const string& in sample, float volume, float attenuation, int flags = 0, int pitch = PITCH_NORM, int target_ent_unreliable = 0, bool setOrigin = false, const Vector& in vecOrigin = g_vecZero)

Plays a sound. The sound is not considered for sound replacement.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pEntity</td>

<td>Entity that the sound will be attached to. Sounds are played at the entity's origin.</td>

</tr>

<tr>

<td>channel</td>

<td>Sound channel to use. An entity can have a sound playing on every channel it has at the same time. See [SOUND_CHANNEL](/baso88/SC_AngelScript/wiki/SoundSystem#SOUND_CHANNEL).</td>

</tr>

<tr>

<td>sample</td>

<td>Name of the sound to play.</td>

</tr>

<tr>

<td>volume</td>

<td>Volume to play the sound at. This value has a range of [0, 1], where 0 is muted, and 1 is maximum volume.</td>

</tr>

<tr>

<td>attenuation</td>

<td>Attenuation. Values lie in the range [0, 4]. Higher values decrease the falloff range. See [Attenuation](/baso88/SC_AngelScript/wiki/SoundSystem#Attenuation).</td>

</tr>

<tr>

<td>flags</td>

<td>Bit vector containing a number of flags. See [Sound flags](/baso88/SC_AngelScript/wiki/SoundSystem#sound-flags).</td>

</tr>

<tr>

<td>pitch</td>

<td>Pitch to use. See [Pitch](/baso88/SC_AngelScript/wiki/SoundSystem#Pitch).</td>

</tr>

<tr>

<td>target_ent_unreliable</td>

<td>If not zero, this is the entity index of a player to send this sound to unreliably. Useful for non-critical sounds.</td>

</tr>

<tr>

<td>setOrigin</td>

<td>If true, use the given origin to play the sound, instead of the entity origin.</td>

</tr>

<tr>

<td>vecOrigin</td>

<td>If setOrigin is true, this is the origin in the world to play the sound at.</td>

</tr>

</tbody>

</table>

#### [](#stopsound)StopSound

    void StopSound(edict_t@ entity, SOUND_CHANNEL channel, const string& in szSample, const bool fUseSoundReplacement = true)

Stops a sound that is playing on the given entity's channel.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pEntity</td>

<td>Entity whose sound will be stopped.</td>

</tr>

<tr>

<td>channel</td>

<td>Sound channel to stop.</td>

</tr>

<tr>

<td>sample</td>

<td>Name of the sound to stop.</td>

</tr>

<tr>

<td>fUseSoundReplacement</td>

<td>Whether to use sound replacement to find the actual sample or not.</td>

</tr>

</tbody>

</table>

#### [](#emitsounddyn)EmitSoundDyn

    void EmitSoundDyn(edict_t@ entity, SOUND_CHANNEL channel, const string& in szSample, float flVolume, float flAttenuation, int iFlags = 0, int iPitch = PITCH_NORM, int target_ent_unreliable = 0)

Plays a sound on the given entity's channel. The sound may be sound replaced if there is a replacement sample provided by a replacement file.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pEntity</td>

<td>Entity that the sound will be attached to. Sounds are played at the entity's origin.</td>

</tr>

<tr>

<td>channel</td>

<td>Sound channel to use. An entity can have a sound playing on every channel it has at the same time. See [SOUND_CHANNEL](/baso88/SC_AngelScript/wiki/SoundSystem#SOUND_CHANNEL).</td>

</tr>

<tr>

<td>szSample</td>

<td>Name of the sound to play.</td>

</tr>

<tr>

<td>flVolume</td>

<td>Volume to play the sound at. This value has a range of [0, 1], where 0 is muted, and 1 is maximum volume.</td>

</tr>

<tr>

<td>flAttenuation</td>

<td>Attenuation. Values lie in the range [0, 4]. Higher values decrease the falloff range. See [Attenuation](/baso88/SC_AngelScript/wiki/SoundSystem#Attenuation).</td>

</tr>

<tr>

<td>iFlags</td>

<td>Bit vector containing a number of flags. See [Sound flags](/baso88/SC_AngelScript/wiki/SoundSystem#Sound-flags).</td>

</tr>

<tr>

<td>iPitch</td>

<td>Pitch to use. See [Pitch](/baso88/SC_AngelScript/wiki/SoundSystem#Pitch).</td>

</tr>

<tr>

<td>target_ent_unreliable</td>

<td>If not zero, this is the entity index of a player to send this sound to unreliably. Useful for non-critical sounds.</td>

</tr>

</tbody>

</table>

#### [](#emitsound)EmitSound

    void EmitSound(edict_t@ entity, SOUND_CHANNEL channel, const string& in szSample, float flVolume, float flAttenuation)

Identical to EmitSoundDyn, but provides default values for omitted arguments.

#### [](#emitsoundsuit)EmitSoundSuit

    void EmitSoundSuit(edict_t@ entity, const string& in szSample)

Play a specific sentence over the HEV suit speaker - just pass player entity, and !sentencename. Pitch is randomly calculated to fall around PITCH_NORM, volume is determined by the suitvolume cvar. Attenuation is ATTN_NORM.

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

<td>Entity where the suit sound will be played. Can be any entity, not just a player.</td>

</tr>

<tr>

<td>szSample</td>

<td>Sentence to play.</td>

</tr>

</tbody>

</table>

#### [](#emitgroupidsuit)EmitGroupIdSuit

    void EmitGroupIdSuit(edict_t@ entity, int isentencereg)

Play a sentence, randomly selected from the passed in group id, over the HEV suit speaker.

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

<td>Entity where the suit sound will be played. Can be any entity, not just a player.</td>

</tr>

<tr>

<td>isentencereg</td>

<td>Sentence group to play. Must be a sentence group id retrieved using the sound system's sentence methods.</td>

</tr>

</tbody>

</table>

#### [](#emitgroupnamesuit)EmitGroupNameSuit

    void EmitGroupNameSuit(edict_t@ entity, const string& in szSample)

Play a sentence, randomly selected from the passed in groupname.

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

<td>Entity where the suit sound will be played. Can be any entity, not just a player.</td>

</tr>

<tr>

<td>szSample</td>

<td>Sentence group to select a sentence from.</td>

</tr>

</tbody>

</table>

#### [](#lookupsentenceindex)LookupSentenceIndex

    int LookupSentenceIndex(const string& in sentenceName)

Looks up the sentence index of the given sentence.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>sentenceName</td>

<td>Name of the sentence to find.</td>

</tr>

</tbody>

</table>

Return value:

Sentence index if it was found, 0 otherwise.

#### [](#lookupsentencegroupindex)LookupSentenceGroupIndex

    int LookupSentenceGroupIndex(const string& in szGroup)

Looks up the sentence group index of the given sentence.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>szGroup</td>

<td>Name of the sentence group to find.</td>

</tr>

</tbody>

</table>

Return value:

Sentence group index if it was found, 0 otherwise.

#### [](#playsentencegroup)PlaySentenceGroup

    int PlaySentenceGroup(edict_t@ entity, const string& in szGroupName, float volume, float attenuation, int flags, int pitch)

Plays a sentence from a sentence group. The sentence is randomly selected.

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

<td>Entity where the sentence will be played.</td>

</tr>

<tr>

<td>szGroupName</td>

<td>Group to select a sentence from.</td>

</tr>

<tr>

<td>volume</td>

<td>Volume.</td>

</tr>

<tr>

<td>attenuation</td>

<td>Attenuation.</td>

</tr>

<tr>

<td>flags</td>

<td>Sound flags.</td>

</tr>

<tr>

<td>pitch</td>

<td>Pitch.</td>

</tr>

</tbody>

</table>

Return value: Index of the sentence that was played, or -1 if no such sentence group exists.

#### [](#playsentencegroup-1)PlaySentenceGroup

    int PlaySentenceGroup(edict_t@ entity, int iGroupIndex, float volume, float attenuation, int flags, int pitch)

Plays a sentence from a sentence group. The sentence is randomly selected.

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

<td>Entity where the sentence will be played.</td>

</tr>

<tr>

<td>iGroupIndex</td>

<td>Group index to select a sentence from.</td>

</tr>

<tr>

<td>volume</td>

<td>Volume.</td>

</tr>

<tr>

<td>attenuation</td>

<td>Attenuation.</td>

</tr>

<tr>

<td>flags</td>

<td>Sound flags.</td>

</tr>

<tr>

<td>pitch</td>

<td>Pitch.</td>

</tr>

</tbody>

</table>

Return value:

Index of the sentence that was played.

#### [](#playsentencegroupsequential)PlaySentenceGroupSequential

    int PlaySentenceGroupSequential(edict_t@ entity, const string& in szGroupName, float volume, float attenuation, int flags, int pitch, int ipick, const bool bReset)

Plays a sentence group sequentially.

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

<td>Entity where the sentence will be played.</td>

</tr>

<tr>

<td>szGroupName</td>

<td>Name of the group to get the next sentence from.</td>

</tr>

<tr>

<td>volume</td>

<td>Volume.</td>

</tr>

<tr>

<td>attenuation</td>

<td>Attenuation.</td>

</tr>

<tr>

<td>flags</td>

<td>Sound flags.</td>

</tr>

<tr>

<td>pitch</td>

<td>Pitch.</td>

</tr>

<tr>

<td>ipick</td>

<td>Sentence to pick.</td>

</tr>

<tr>

<td>bReset</td>

<td>If true, the first sentence in the group will be used instead of ipick.</td>

</tr>

</tbody>

</table>

Return value:

Index of the sentence after the sentence that was played.

#### [](#emitambientsound)EmitAmbientSound

    void EmitAmbientSound(edict_t@ entity, const Vector& in vecOrigin, const string& in szSample, float flVolume, float flAttenuation, int fFlags, int iPitch)

Plays an ambient sound. Ambient sounds use CHAN_STATIC.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>pEntity</td>

<td>Entity that the sound will be attached to. Sounds are played at the entity's origin.</td>

</tr>

<tr>

<td>vecOrigin</td>

<td>Origin to play the sound at.</td>

</tr>

<tr>

<td>szSample</td>

<td>Name of the sound to play.</td>

</tr>

<tr>

<td>flVolume</td>

<td>Volume to play the sound at. This value has a range of [0, 1], where 0 is muted, and 1 is maximum volume.</td>

</tr>

<tr>

<td>flAttenuation</td>

<td>Attenuation. Values lie in the range [0, 4]. Higher values decrease the falloff range. See [Attenuation](/baso88/SC_AngelScript/wiki/SoundSystem#Attenuation).</td>

</tr>

<tr>

<td>iFlags</td>

<td>Bit vector containing a number of flags. See [Sound flags](/baso88/SC_AngelScript/wiki/SoundSystem#Sound-flags).</td>

</tr>

<tr>

<td>iPitch</td>

<td>Pitch to use. See [Pitch](/baso88/SC_AngelScript/wiki/SoundSystem#Pitch).</td>

</tr>

</tbody>

</table>

#### [](#playhitsound)PlayHitSound

    float PlayHitSound( TraceResult& in tr, const Vector& in vecSrc, const Vector& in vecEnd, int iBulletType )

Plays a hit sound based on the trace result's hit target. Returns the volume at which the hit is being played.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>tr</td>

<td>Traceline to use.</td>

</tr>

<tr>

<td>vecSrc</td>

<td>Starting point for texture trace. Typically the location where a bullet is being fired from, or where a melee weapon starts its trace from.</td>

</tr>

<tr>

<td>vecEnd</td>

<td>End point for texture trace. Typically the location that defines the end position that a bullet traceline goes to, or where a melee weapon ends its trace at.</td>

</tr>

<tr>

<td>iBulletType</td>

<td>See the [Bullet](/baso88/SC_AngelScript/wiki/Bullet) enum.</td>

</tr>

</tbody>

</table>