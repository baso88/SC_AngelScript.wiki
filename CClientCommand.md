The CClientCommand class represents a custom client command.

Type: Reference type.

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

<td>CClientCommand@ CClientCommand(const string& in szName, const string& in szHelpInfo, ClientCommandCallback@ pCallback, const ConCommandFlags_t flags = ConCommandFlag::None)</td>

<td>Creates a client command with the given name, help info, callback and flags.</td>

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

<td>void ClientCommandCallback(const [CCommand](/baso88/SC_AngelScript/wiki/CCommand)@ args)</td>

<td>Called when the command is executed.</td>

</tr>

</tbody>

</table>