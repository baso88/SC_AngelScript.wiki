This class contains methods integral to the operation of the game. You will often use these.

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/CGame.htm).

A single global instance exists:

    CGame g_Game;

### [](#methods)Methods

#### [](#alertmessage)AlertMessage

    bool AlertMessage(ALERT_TYPE aType, const string& in szFormat, ...)

Outputs a message to the console. Uses [SC printf formatting style](/baso88/SC_AngelScript/wiki/SCPrintf). Supports a [variable number of arguments](/baso88/SC_AngelScript/wiki/Varargs).

See the [ALERT_TYPE](/baso88/SC_AngelScript/wiki/ALERT_TYPE) enum.

#### [](#precachemodel)PrecacheModel

    int PrecacheModel(const string& in szFileName)

Precaches a model.

Shuts down the game if not found. Can only be called from MapInit.

Returns the model's index.

#### [](#precachemodel-1)PrecacheModel

    int PrecacheModel(CBaseEntity@ pEntity, const string& in szFileName)

Precaches a model.

Shuts down the game if not found. Can only be called from entity Precache methods.

Returns the model's index.

#### [](#precacheother)PrecacheOther

    void PrecacheOther(const string& in szClassName)

Precaches an entity.

This effectively instances an entity with the given class name, calls precache on it, and removes the entity.

#### [](#precachemonster)PrecacheMonster

    void PrecacheMonster(const string& in szClassName, bool fAlly)

Precaches a monster entity.

This effectively instances a monster entity with the given class name, calls precache on it, and removes the entity.

<table>

<thead>

<tr>

<th>Argument</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>szClassName</td>

<td>Entity class name.</td>

</tr>

<tr>

<td>fAlly</td>

<td>Whether this is an ally or enemy monster.</td>

</tr>

</tbody>

</table>

#### [](#precachegeneric)PrecacheGeneric

    void PrecacheGeneric(const string& in szFileName)

Precaches a file for download to clients.

#### [](#getgamename)GetGameName

    string GetGameName() const

Returns the game name.

#### [](#getgameversionstring)GetGameVersionString

    string GetGameVersionString() const

Returns the game version as a string, e.g. "5.0".

#### [](#getgameversion)GetGameVersion

    uint32 GetGameVersion() const

Returns the game version as a number, e.g. 500: major version, minor version (3.0 becomes 300, 4.0b1 becomes 401, 4.06 becomes 406, 4.5 becomes 450, etc...)