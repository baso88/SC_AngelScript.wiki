Represents an object that can be called.

Namespace: `Reflection`

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/Callable.htm).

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

<td>string GetNamespace() const</td>

<td>Gets this instance's namespace</td>

</tr>

<tr>

<td>string GetName() const</td>

<td>Gets this instance's name</td>

</tr>

<tr>

<td>bool Equals(const Callable@ pCallable) const</td>

<td>Returns whether the given callable type is identical to this one.</td>

</tr>

<tr>

<td>bool IsCompatible(const Callable@ pCallable) const</td>

<td>Returns whether the given object type is compatible with this one.</td>

</tr>

<tr>

<td>Function@ opCast()</td>

<td>Explicitly casts to sub type.</td>

</tr>

<tr>

<td>Method@ opCast()</td>

<td>Explicitly casts to sub type.</td>

</tr>

</tbody>

</table>