The SayParameters class contains a player's text data when they say something in game chat. It can be used to interpret the text as though it were a command, and its visibility can be controlled.

Type: Reference type.

## [](#properties)Properties

<table>

<thead>

<tr>

<th>Variable</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>bool ShouldHide</td>

<td>Controls whether this text will be hidden or not. This is implemented as a [property accessor and mutator](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_script_class_prop.html). Default false.</td>

</tr>

</tbody>

</table>

## [](#member-functions)Member Functions

<table>

<thead>

<tr>

<th>Function</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>CBasePlayer@ GetPlayer() const</td>

<td>Gets the player that is saying something.</td>

</tr>

<tr>

<td>ClientSayType GetSayType() const</td>

<td>Gets the say type of this text.</td>

</tr>

<tr>

<td>const string& GetCommand() const</td>

<td>Gets the entire command string.</td>

</tr>

<tr>

<td>const [CCommand](/baso88/SC_AngelScript/wiki/CCommand)@ GetArguments() const</td>

<td>Gets the arguments in this command.</td>

</tr>

</tbody>

</table>