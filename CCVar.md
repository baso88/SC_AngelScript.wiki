The CCVar class represents a custom server console variable.

## [](#constructors)Constructors

<table>

<thead>

<tr>

<th>Constructor</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>CCVar(const string& in szName, float flValue = 0, const string& in szHelpInfo = "", const ConCommandFlags_t flags = ConCommandFlag::None, CVarCallback@ pCallback = null)</td>

<td>Creates a cvar with the given name, float value, help info, flags and callback.</td>

</tr>

<tr>

<td>CCVar(const string& in szName, const string& in szValue, const string& in szHelpInfo = "", const ConCommandFlags_t flags = ConCommandFlag::None, CVarCallback@ pCallback = null)</td>

<td>Creates a cvar with the given name, string value, help info, flags and callback.</td>

</tr>

</tbody>

</table>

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

<td>const string& GetName() const</td>

<td>Gets the name of this command.</td>

</tr>

<tr>

<td>const string& GetFullyQualifiedName() const</td>

<td>Gets the fully qualified name of this command. This is the name that the command is referred to when called.</td>

</tr>

<tr>

<td>const string& GetHelpInfo() const</td>

<td>Gets the help info describing this command.</td>

</tr>

<tr>

<td>ConCommandKind::Type GetKind() const</td>

<td>Gets the type of this console command.</td>

</tr>

<tr>

<td>const string& GetOwningModuleName() const</td>

<td>Gets the name of the module that owns (created) this command.</td>

</tr>

<tr>

<td>bool HasBeenAdded() const</td>

<td>Whether this command was added to the list of commands. Must be added to be usable from the console.</td>

</tr>

<tr>

<td>const string& GetDefaultValue() const</td>

<td>Gets the default value for this cvar.</td>

</tr>

<tr>

<td>const string& GetString() const</td>

<td>Converts the value to a string.</td>

</tr>

<tr>

<td>float GetFloat() const</td>

<td>Converts the value to a float.</td>

</tr>

<tr>

<td>int GetInt() const</td>

<td>Converts the value to an integer.</td>

</tr>

<tr>

<td>bool GetBool() const</td>

<td>Converts the value to a boolean.</td>

</tr>

<tr>

<td>void SetString(const string& in szValue)</td>

<td>Sets the given string as the value.</td>

</tr>

<tr>

<td>void SetFloat(const float flValue)</td>

<td>Sets the given float as the value.</td>

</tr>

<tr>

<td>void SetInt(const int iValue)</td>

<td>Sets the given integer as the value.</td>

</tr>

<tr>

<td>void SetBool(const bool bValue)</td>

<td>Sets the given boolean as the value.</td>

</tr>

</tbody>

</table>

## [](#funcdefs)Funcdefs

<table>

<thead>

<tr>

<th>Funcdef</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>void CVarCallback(CCVar@ cvar, const string& in szOldValue, float flOldValue)</td>

<td>Called when the command is executed.</td>

</tr>

</tbody>

</table>