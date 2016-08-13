# Plugin Prototype




<table width="100%">
<tr>
	<th colspan="2" align="left">Functions</th>
</tr>
<tr>
	<td><a href="#isbossmodule-">IsBossModule ()</a></td>
	<td>Module type check.</td>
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
</table>


# Functions

### IsBossModule ()

Module type check.
 A module is either from BossPrototype or PluginPrototype.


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

 -  unit name with the server appended if appropriate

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


Last Updated 2016-08-12 21:31:12
