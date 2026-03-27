# Plugin Prototype




<table width="100%">
<tr>
	<th colspan="2" align="left">Functions</th>
</tr>
<tr>
	<td><a href="#isenabled-">IsEnabled ()</a></td>
	<td>Module enabled check.</td>
</tr>
<tr>
	<td><a href="#unitname-unit-trimserver">UnitName (unit[, trimServer])</a></td>
	<td>Get the full name of a unit.</td>
</tr>
<tr>
	<td><a href="#unitguid-unit">UnitGUID (unit)</a></td>
	<td>Get the Globally Unique Identifier of a unit.</td>
</tr>
<tr>
	<td><a href="#iterategroup-noinstancefilter">IterateGroup ([noInstanceFilter])</a></td>
	<td>Iterate over your group.</td>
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
	<td><a href="#playsoundfile-sound-channel">PlaySoundFile (sound[, channel])</a></td>
	<td>Play a sound file.</td>
</tr>
<tr>
	<td><a href="#simpletimer-func-delay">SimpleTimer (func, delay)</a></td>
	<td>Trigger a function after a specific delay</td>
</tr>
<tr>
	<td><a href="#updategui-">UpdateGUI ()</a></td>
	<td>Force the options panel to update.</td>
</tr>
<tr>
	<td><a href="#getcolorednametable-">GetColoredNameTable ()</a></td>
	<td>Get a table that colors player names based on class.</td>
</tr>
<tr>
	<td><a href="#sync-msg-extra-noresend">Sync (msg[, extra[, noResend]])</a></td>
	<td>Send an addon sync to other players.</td>
</tr>
<tr>
	<td><a href="#debug-">Debug (...)</a></td>
	<td>Create a log entry in the Transcriptor addon if it is running</td>
</tr>
<tr>
	<td><a href="#print-msg">Print (msg)</a></td>
	<td>Print a message to the chat frame with the BigWigs prefix</td>
</tr>
</table>


# Functions

### IsEnabled ()

Module enabled check.
 A module is either enabled or disabled.


**Returns:**

 -  true or nil

---

### UnitName (unit[, trimServer])

Get the full name of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name
 - `trimServer`: [bool]  append * instead of the server name (_optional_)

**Returns:**

 -  unit name with the server appended if appropriate

---

### UnitGUID (unit)

Get the Globally Unique Identifier of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  guid guid of the unit

---

### IterateGroup ([noInstanceFilter])

Iterate over your group.
 Automatically uses &quot;party&quot; or &quot;raid&quot; tokens depending on your group type.

**Parameters:**

 - `noInstanceFilter`: [bool]  If true then all group units are returned even if they are not in your instance (_optional_)

**Returns:**

 -  iterator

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

### PlaySoundFile (sound[, channel])

Play a sound file.

**Parameters:**

 - `sound`:  Either a FileID (number), or the path to a sound file (string)
 - `channel`: [string]  the channel the sound should play on, defaults to &quot;Master&quot; (_optional_)

---

### SimpleTimer (func, delay)

Trigger a function after a specific delay

**Parameters:**

 - `func`:  callback function to trigger after the delay
 - `delay`: [number]  how long to wait until triggering the function

---

### UpdateGUI ()

Force the options panel to update.


---

### GetColoredNameTable ()

Get a table that colors player names based on class.


**Returns:**

 -  list of names colored by class with server names trimmed

---

### Sync (msg[, extra[, noResend]])

Send an addon sync to other players.

**Parameters:**

 - `msg`:  the sync message/prefix
 - `extra`:  other optional value you want to send (_optional_)
 - `noResend`: [bool]  if true, no re-send will be attempted if the message fails to send (_optional_)

**Usage:**

```lua
self:Sync("pluginName", data)

```

---

### Debug (...)

Create a log entry in the Transcriptor addon if it is running

**Parameters:**

 - `...`:  any number of values to concatenate into the log entry

---

### Print (msg)

Print a message to the chat frame with the BigWigs prefix

**Parameters:**

 - `msg`: [string]  the message to print to the chat frame

---

