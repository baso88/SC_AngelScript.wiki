CCommand is a container class that stores command arguments, typically those from console commands or game chat.

Type: Reference type.

## [](#member-functions)Member functions

<table>

<thead>

<tr>

<th>Function</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>int ArgC() const</td>

<td>Gets the number of arguments.</td>

</tr>

<tr>

<td>string GetCommandString() const</td>

<td>Gets the entire command as a string.</td>

</tr>

<tr>

<td>string GetArgumentsString() const</td>

<td>Gets all arguments as a single string.</td>

</tr>

<tr>

<td>string Arg(const int iIndex) const</td>

<td>Gets the argument by index.</td>

</tr>

<tr>

<td>string [opIndex](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_script_class_ops.html#doc_script_class_index_op)(const int iIndex) const</td>

<td>Gets the argument by index.</td>

</tr>

<tr>

<td>string FindArg(const string& in szArgument) const</td>

<td>Find a value for a given argument. If the argument does not exist or has no value, an empty string is returned. Otherwise, returns the value.</td>

</tr>

<tr>

<td>int FindIntArg(const string& in szArgument, const int iDefault = 0) const</td>

<td>Find an int value for a given argument. Returns iDefault if no such argument exists, or no value exists for it. Otherwise, returns the value, converted to an int.</td>

</tr>

</tbody>

</table>