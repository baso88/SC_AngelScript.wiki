Represents a group of classes and functions.

Namespace: `Reflection`

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/IReflectionGroup.htm).

### [](#methods)Methods

<table>

<thead>

<tr>

<th>Method</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>Function@ FindGlobalFunction(const string& in szName, bool fSearchByDecl = false)</td>

<td>Finds a global function. Searches by name by default, searches by declaration if fSearchByDecl is set to true.</td>

</tr>

<tr>

<td>uint GetGlobalFunctionCount() const</td>

<td>ets the number of global functions.</td>

</tr>

<tr>

<td>Function@ GetGlobalFunctionByIndex(uint uiIndex)</td>

<td>Gets the global function at the given index.</td>

</tr>

<tr>

<td>ObjectType@ FindObjectType(const string& in szName, bool fSearchByDecl = false)</td>

<td>Finds an object type. Searches by name by default, searches by declaration if fSearchByDecl is set to true.</td>

</tr>

<tr>

<td>uint GetObjectTypeCount() const</td>

<td>Gets the number of object types.</td>

</tr>

<tr>

<td>ObjectType@ GetObjectTypeByIndex(uint uiIndex) const</td>

<td>Gets the object type at the given index.</td>

</tr>

</tbody>

</table>