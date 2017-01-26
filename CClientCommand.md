The CClientCommand class represents a custom client command.

Type: Reference type.

## [](#constructors)Constructors

| Constructor | Description |
| --- | --- | --- |
| CClientCommand@ CClientCommand(const string& in szName, const string& in szHelpInfo, ClientCommandCallback@ pCallback, const ConCommandFlags_t flags = ConCommandFlag::None) | Creates a client command with the given name, help info, callback and flags. |

## [](#member-functions)Member functions

| Function | Description |
| --- | --- | --- |
| const string& GetName() const | Gets the name of this command. |
| const string& GetFullyQualifiedName() const | Gets the fully qualified name of this command. This is the name that the command is referred to when called. |
| const string& GetHelpInfo() const | Gets the help info describing this command. |
| ConCommandKind::Type GetKind() const | Gets the type of this console command. |
| const string& GetOwningModuleName() const | Gets the name of the module that owns (created) this command. |
| bool HasBeenAdded() const | Whether this command was added to the list of commands. Must be added to be usable from the console. |

## [](#funcdefs)Funcdefs

| Funcdef | Description |
| --- | --- | --- |
| void ClientCommandCallback(const [CCommand](/baso88/SC_AngelScript/wiki/CCommand)@ args) | Called when the command is executed. |
</tbody>

</table>