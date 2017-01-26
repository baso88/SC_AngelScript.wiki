Represents an object type.

Namespace: `Reflection`

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/ObjectType.htm).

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

<td>uint GetMethodCount() const</td>

<td>Gets the number of methods this object type has.</td>

</tr>

<tr>

<td>Method@ GetMethodByIndex(uint uiIndex) const</td>

<td>Gets the method at the given index.</td>

</tr>

<tr>

<td>Method@ GetMethod(const string& in szFunctionSignature)</td>

<td>Gets a method by declaration.</td>

</tr>

<tr>

<td>bool MethodExists(const string& in szFunctionSignature)</td>

<td>Returns whether this object type has a method with the given signature.</td>

</tr>

<tr>

<td>bool Equals(const ObjectType@ pObjectType) const</td>

<td>Returns whether the given object type is identical to this one.</td>

</tr>

<tr>

<td>bool IsCompatible(const ObjectType@ pObjectType) const</td>

<td>Returns whether the given object type is compatible with this one.</td>

</tr>

<tr>

<td>bool DerivesFrom(const string& in szName) const</td>

<td>Returns whether this object derives from the given type.</td>

</tr>

<tr>

<td>bool DerivesFrom(const ObjectType@ pObjectType) const</td>

<td>Returns whether this object derives from the given type.</td>

</tr>

</tbody>

</table>