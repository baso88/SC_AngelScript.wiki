KeyValueBuffer is a class that contains key value pairs. The game uses 2 types of keyvalue buffers: an info string and physics string.

The info string buffer contains settings sent from the client to the server, such as their current player model, name and more.

The physics string buffer contains settings that the physics code accesses. It contains settings such as whether the long jump module is available.

You should not maintain a handle to KeyValueBuffer instances. When you are done using it, make sure no references exist remain.

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/KeyValueBuffer.htm).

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

<td>edict_t@ GetClient() const</td>

<td>Gets the client that this buffer belongs to.</td>

</tr>

<tr>

<td>string GetValue(const string& in szKey) const</td>

<td>Gets a key value.</td>

</tr>

<tr>

<td>void SetValue(const string& in szKey, const string& in szValue) const</td>

<td>Sets a key value.</td>

</tr>

<tr>

<td>void RemoveValue(const string& in szKey)</td>

<td>Removes a key value. If this is a physics key buffer, this will set the key to an empty string instead.</td>

</tr>

</tbody>

</table>