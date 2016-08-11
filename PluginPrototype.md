
# Plugin Prototype

<table width="100%">
<thead>
	<tr>
		<th colspan="2" align="left">Functions</th>
	</tr>
</thead>
<tbody>
	<tr>
		<td><a href="#isbossmodule-">IsBossModule ()</a></td>
		<td>Returns nil</td>
	</tr>
	<tr>
		<td><a href="#unitname-unit-trimserver">UnitName (unit[, trimServer])</a></td>
		<td>Get the full name of a unit.</td>
	</tr>
	<tr>
		<td><a href="#getraidlist-">GetRaidList ()</a></td>
		<td>Get raid group unit tokens.</td>
	</tr>
	<tr>
		<td><a href="#getpartylist-">GetPartyList ()</a></td>
		<td>Get party unit tokens.</td>
	</tr>
	<tr>
		<td><a href="#updategui-">UpdateGUI ()</a></td>
		<td>Force the options panel to update.</td>
	</tr>
</tbody>
</table>

# Functions

### IsBossModule ()

Returns nil


**Returns:**

 -  nil

---

### UnitName (unit[, trimServer])

Get the full name of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name
 - `trimServer`: [bool]  append * instead of the server name
(_optional_)

**Returns:**

 -  unit name with the server appended

---

### GetRaidList ()

Get raid group unit tokens.


**Returns:**

 -  indexed table of raid unit tokens

---

### GetPartyList ()

Get party unit tokens.


**Returns:**

 -  indexed table of party unit tokens

---

### UpdateGUI ()

Force the options panel to update.


---


Last Updated 2016-04-05 22:53:34
