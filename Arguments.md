This class can hold arguments for a function or method call.

Namespace: `Reflection`

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/Arguments.htm).

### [](#constructors)Constructors

<table>

<thead>

<tr>

<th>Constructor</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>Arguments()</td>

<td>Default constructor</td>

</tr>

<tr>

<td>Arguments(const Arguments& in other)</td>

<td>Copy constructor</td>

</tr>

<tr>

<td>Arguments(...)</td>

<td>Constructs a Arguments instance with the given arguments. Supports a [variable number of arguments](/baso88/SC_AngelScript/wiki/Varargs).</td>

</tr>

</tbody>

</table>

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

<td>Arguments& opAssign(const Arguments& in other)</td>

<td>Assignment operator</td>

</tr>

<tr>

<td>size_t GetCount() const</td>

<td>Get number of arguments</td>

</tr>

<tr>

<td>bool HasArguments() const</td>

<td>Returns whether this instance holds any arguments.</td>

</tr>

<tr>

<td>void Clear()</td>

<td>Clears this instance's data.</td>

</tr>

<tr>

<td>bool SetArguments(...)</td>

<td>Sets the arguments this instance contains. Supports a [variable number of arguments](/baso88/SC_AngelScript/wiki/Varargs).</td>

</tr>

</tbody>

</table>