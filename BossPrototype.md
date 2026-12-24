# Boss Prototype
 The API of a module created from `BigWigs:NewBoss`.



### BigWigs:NewBoss (moduleName, instanceId[, journalId])

**Parameters:**
  - `moduleName`:  [string] a unique module name, usually the boss name
  - `instanceId`:  [number] the instance id for the zone the boss is located in. Negative ids are used to represent map ids using the map API (usually for world bosses)
  - `journalId`:  [number] the journal id for the boss, used to translate the boss name (_optional_)

**Returns:**
  - boss module
  - [common locale](https://github.com/BigWigsMods/BigWigs/blob/master/Core/Locales/common.enUS.lua) table which holds common locale strings



### Usage:
```lua
local mod, CL = BigWigs:NewBoss("Argus the Unmaker", 1712, 2031)

```


<table width="100%">
<tr>
	<th colspan="2" align="left">Core module functionality</th>
</tr>
<tr>
	<td><a href="#registerenablemob-">RegisterEnableMob (...)</a></td>
	<td>Register the module to enable on mob id.</td>
</tr>
<tr>
	<td><a href="#isenablemob-mobid">IsEnableMob (mobId)</a></td>
	<td>Check if a specific mob id would enable this module.</td>
</tr>
<tr>
	<td><a href="#settrashmodule-istrashmodule">SetTrashModule (isTrashModule)</a></td>
	<td>Mark this module as being a module for trash mobs</td>
</tr>
<tr>
	<td><a href="#istrashmodule-">IsTrashModule ()</a></td>
	<td>Check if this is a module for trash mobs</td>
</tr>
<tr>
	<td><a href="#setenabledoninstanceentry-shouldenable">SetEnabledOnInstanceEntry (shouldEnable)</a></td>
	<td>Mark this module as being a module that enables when entering the instance</td>
</tr>
<tr>
	<td><a href="#isenabledoninstanceentry-">IsEnabledOnInstanceEntry ()</a></td>
	<td>Check if this module should be enabled when entering the instance</td>
</tr>
<tr>
	<td><a href="#setworldmodule-isworldmodule">SetWorldModule (isWorldModule)</a></td>
	<td>Mark this module as being a module for world bosses</td>
</tr>
<tr>
	<td><a href="#isworldmodule-">IsWorldModule ()</a></td>
	<td>Check if this is a module for world bosses</td>
</tr>
<tr>
	<td><a href="#setusesrangechecks-isusingrangechecks">SetUsesRangeChecks (isUsingRangeChecks)</a></td>
	<td>Mark this module as using range checking API.</td>
</tr>
<tr>
	<td><a href="#isusingrangechecks-">IsUsingRangeChecks ()</a></td>
	<td>Check if this is module is marked as using range checking API.</td>
</tr>
<tr>
	<td><a href="#usecustomtimers-usecustomtimers-noafterbosserror">UseCustomTimers (useCustomTimers, noAfterBossError)</a></td>
	<td>Set this module to have custom timers and stop listening to Blizzard's timeline timers.</td>
</tr>
<tr>
	<td><a href="#shouldshowbars-">ShouldShowBars ()</a></td>
	<td>Check if this module should show custom timer bars.</td>
</tr>
<tr>
	<td><a href="#setprivateaurasounds-spellidtable">SetPrivateAuraSounds (spellIDTable)</a></td>
	<td>Set private aura spell IDs.</td>
</tr>
<tr>
	<td><a href="#hasprivateaurasounds-">HasPrivateAuraSounds ()</a></td>
	<td>Check if a module has private aura sounds.</td>
</tr>
<tr>
	<td><a href="#getoption-key">GetOption (key)</a></td>
	<td>Check if a module option is enabled.</td>
</tr>
<tr>
	<td><a href="#isenabled-">IsEnabled ()</a></td>
	<td>Module enabled check.</td>
</tr>
<tr>
	<td><a href="#isengaged-">IsEngaged ()</a></td>
	<td>Module engaged check.</td>
</tr>
<tr>
	<td><a href="#getstage-">GetStage ()</a></td>
	<td>Check what stage of the encounter the module is set to.</td>
</tr>
<tr>
	<td><a href="#setstage-stage">SetStage (stage)</a></td>
	<td>Set a module to a specific stage of the encounter</td>
</tr>
<tr>
	<td><a href="#setsortorder-order">SetSortOrder (order)</a></td>
	<td>Set this module's sort order in the encounter list.</td>
</tr>
<tr>
	<td><a href="#getsortorder-">GetSortOrder ()</a></td>
	<td>Get this module's sort order.</td>
</tr>
<tr>
	<td><a href="#getmenuicon-menuicon">GetMenuIcon (menuIcon)</a></td>
	<td>Fetch the path to a specific menu icon</td>
</tr>
<tr>
	<td><a href="#debug-">Debug (...)</a></td>
	<td>Create a log entry in the Transcriptor addon if it is running</td>
</tr>
<tr>
	<td><a href="#error-message-chatonly">Error (message, chatOnly)</a></td>
	<td>Show an error after the encounter has ended</td>
</tr>
<tr>
	<td><a href="#errorfortimelineevent-eventinfo">ErrorForTimelineEvent (eventInfo)</a></td>
	<td>Print an error message with event information after the encounter has ended</td>
</tr>
<tr>
	<td><a href="#getversion-">GetVersion ()</a></td>
	<td>Returns the version of the addon owning this module
 e.g.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Enable triggers</th>
</tr>
<tr>
	<td><a href="#setencounterid-encounterid">SetEncounterID (encounterId)</a></td>
	<td>Set the encounter id for this module.</td>
</tr>
<tr>
	<td><a href="#getencounterid-">GetEncounterID ()</a></td>
	<td>Get the encounter id used for this module.</td>
</tr>
<tr>
	<td><a href="#isencounterid-encounterid">IsEncounterID (encounterId)</a></td>
	<td>Check if a specific encounter ID is registered this module.</td>
</tr>
<tr>
	<td><a href="#getzoneid-">GetZoneID ()</a></td>
	<td>Get the zone ID used for this module.</td>
</tr>
<tr>
	<td><a href="#iszoneid-zoneid">IsZoneID (zoneId)</a></td>
	<td>Check if a specific zone ID is registered for this module.</td>
</tr>
<tr>
	<td><a href="#setjournalid-journalid">SetJournalID (journalId)</a></td>
	<td>Set the journal id used for this module.</td>
</tr>
<tr>
	<td><a href="#getjournalid-">GetJournalID ()</a></td>
	<td>Get the journal id used for this module.</td>
</tr>
<tr>
	<td><a href="#setrespawntime-seconds">SetRespawnTime (seconds)</a></td>
	<td>Set the time in seconds before the boss respawns after a wipe.</td>
</tr>
<tr>
	<td><a href="#getrespawntime-">GetRespawnTime ()</a></td>
	<td>Get the time in seconds before the boss respawns after a wipe.</td>
</tr>
<tr>
	<td><a href="#othermenu">otherMenu</a></td>
	<td>The map id the boss should be listed under in the configuration menu, generally used for world bosses.</td>
</tr>
<tr>
	<td><a href="#setallowwin-bool">SetAllowWin (bool)</a></td>
	<td>Allow a module to activate the "win" functionality of BigWigs.</td>
</tr>
<tr>
	<td><a href="#getallowwin-">GetAllowWin ()</a></td>
	<td>Check if a module has a "win" condition.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Localization</th>
</tr>
<tr>
	<td><a href="#getlocale-">GetLocale ()</a></td>
	<td>Get the current localization strings.</td>
</tr>
<tr>
	<td><a href="#setdefaultlocale-localetable">SetDefaultLocale (localeTable)</a></td>
	<td>Set the default locale table.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Custom boss options</th>
</tr>
<tr>
	<td><a href="#addmarkeroption-state-marktype-icon-id-">AddMarkerOption (state, markType, icon, id, ...)</a></td>
	<td>Create a custom marking option</td>
</tr>
<tr>
	<td><a href="#addautotalkoption-state-talktype-name">AddAutoTalkOption (state[, talkType[, name]])</a></td>
	<td>Create a custom auto talk option</td>
</tr>
<tr>
	<td><a href="#addautoplayerchoiceoption-state-choicetype-name">AddAutoPlayerChoiceOption (state[, choiceType[, name]])</a></td>
	<td>Create a custom auto player choice option</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Renames</th>
</tr>
<tr>
	<td><a href="#getrename-key-position">GetRename (key, position)</a></td>
	<td>Get the current rename for this key and position.</td>
</tr>
<tr>
	<td><a href="#getrenamedefault-key-position">GetRenameDefault (key, position)</a></td>
	<td>Get the default rename for this key and position.</td>
</tr>
<tr>
	<td><a href="#isrenamedefault-key-position">IsRenameDefault (key, position)</a></td>
	<td>Check if the rename for this key and position is currently set to default.</td>
</tr>
<tr>
	<td><a href="#getrenamenote-key-position">GetRenameNote (key, position)</a></td>
	<td>Get the note associated with this rename using its key and position.</td>
</tr>
<tr>
	<td><a href="#getrenamecount-key">GetRenameCount (key)</a></td>
	<td>Get the amount of renames for this key.</td>
</tr>
<tr>
	<td><a href="#getrenameoriginal-key-position">GetRenameOriginal (key, position)</a></td>
	<td>Get the original name associated with this rename using its key</td>
</tr>
<tr>
	<td><a href="#isrenameoriginal-key-position">IsRenameOriginal (key, position)</a></td>
	<td>Check if the rename for this key and position is currently set to the original.</td>
</tr>
<tr>
	<td><a href="#isrenameavailable-key">IsRenameAvailable (key)</a></td>
	<td>Check if this module has a rename set for this key</td>
</tr>
<tr>
	<td><a href="#hasrenames-">HasRenames ()</a></td>
	<td>Check if this module has a list of spell renames</td>
</tr>
<tr>
	<td><a href="#setrenames-renamestable">SetRenames (renamesTable)</a></td>
	<td>Assign a list of spell renames.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Auras</th>
</tr>
<tr>
	<td><a href="#getauraappliedsound-spellid">GetAuraAppliedSound (spellID)</a></td>
	<td>Get the current aura applied sound.</td>
</tr>
<tr>
	<td><a href="#getauraapplieddosesound-spellid">GetAuraAppliedDoseSound (spellID)</a></td>
	<td>Get the current aura applied dose sound.</td>
</tr>
<tr>
	<td><a href="#getauraremovedsound-spellid">GetAuraRemovedSound (spellID)</a></td>
	<td>Get the current aura removed sound.</td>
</tr>
<tr>
	<td><a href="#getauraappliedsounddefault-spellid">GetAuraAppliedSoundDefault (spellID)</a></td>
	<td>Get the default aura applied sound.</td>
</tr>
<tr>
	<td><a href="#getauraapplieddosesounddefault-spellid">GetAuraAppliedDoseSoundDefault (spellID)</a></td>
	<td>Get the default aura applied dose sound.</td>
</tr>
<tr>
	<td><a href="#getauraremovedsounddefault-spellid">GetAuraRemovedSoundDefault (spellID)</a></td>
	<td>Get the default aura removed sound.</td>
</tr>
<tr>
	<td><a href="#getaurasoundthrottle-spellid">GetAuraSoundThrottle (spellID)</a></td>
	<td>Get the aura sound throttle in seconds, which controls how often the sounds for this aura can play.</td>
</tr>
<tr>
	<td><a href="#getauradispeltype-spellid">GetAuraDispelType (spellID)</a></td>
	<td>Get the aura type.</td>
</tr>
<tr>
	<td><a href="#getauramechanic-spellid">GetAuraMechanic (spellID)</a></td>
	<td>Get the aura mechanic.</td>
</tr>
<tr>
	<td><a href="#getauranote-spellid">GetAuraNote (spellID)</a></td>
	<td>Get the aura note.</td>
</tr>
<tr>
	<td><a href="#getauratip-spellid">GetAuraTip (spellID)</a></td>
	<td>Get the aura tip.</td>
</tr>
<tr>
	<td><a href="#getauraheader-spellid">GetAuraHeader (spellID)</a></td>
	<td>Get the aura header.</td>
</tr>
<tr>
	<td><a href="#getauradifficulty-spellid">GetAuraDifficulty (spellID)</a></td>
	<td>Get the aura difficulty.</td>
</tr>
<tr>
	<td><a href="#isauraplayersource-spellid">IsAuraPlayerSource (spellID)</a></td>
	<td>Check if the aura is applied with the player as the source unit.</td>
</tr>
<tr>
	<td><a href="#getauracount-">GetAuraCount ()</a></td>
	<td>Get the total number of auras for this module.</td>
</tr>
<tr>
	<td><a href="#getauraprimaryspellidbyindex-index">GetAuraPrimarySpellIDByIndex (index)</a></td>
	<td>Get the primary spell ID of an aura via its index in the aura list.</td>
</tr>
<tr>
	<td><a href="#getauraprimaryspellidbyspellid-spellid">GetAuraPrimarySpellIDBySpellID (spellID)</a></td>
	<td>Get the primary spell ID of an aura via any/secondary spell ID.</td>
</tr>
<tr>
	<td><a href="#getaurasecondaryspellidbyspellid-spellid">GetAuraSecondarySpellIDBySpellID (spellID)</a></td>
	<td>Get all secondary spell IDs of an aura via any/secondary spell ID.</td>
</tr>
<tr>
	<td><a href="#getauraspellidtoindexlist-">GetAuraSpellIDToIndexList ()</a></td>
	<td>Get the list of all spell IDs using the aura system for this module.</td>
</tr>
<tr>
	<td><a href="#isauradataavailable-spellid">IsAuraDataAvailable (spellID)</a></td>
	<td>Check if this module has aura data set for this spellID.</td>
</tr>
<tr>
	<td><a href="#hasauradata-">HasAuraData ()</a></td>
	<td>Check if this module has any aura data.</td>
</tr>
<tr>
	<td><a href="#setauradata-auradatatable">SetAuraData (auraDataTable)</a></td>
	<td>Assign aura data to this module.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Combat log functions</th>
</tr>
<tr>
	<td><a href="#emote-func-">Emote (func, ...)</a></td>
	<td>[DEPRECATED] Register a callback for CHAT_MSG_RAID_BOSS_EMOTE that matches text.</td>
</tr>
<tr>
	<td><a href="#bossyell-func-">BossYell (func, ...)</a></td>
	<td>[DEPRECATED] Register a callback for CHAT_MSG_MONSTER_YELL that matches text.</td>
</tr>
<tr>
	<td><a href="#log-event-func-">Log (event, func, ...)</a></td>
	<td>Register a callback for COMBAT_LOG_EVENT.</td>
</tr>
<tr>
	<td><a href="#removelog-event-">RemoveLog (event, ...)</a></td>
	<td>Remove a callback for COMBAT_LOG_EVENT.</td>
</tr>
<tr>
	<td><a href="#death-func-">Death (func, ...)</a></td>
	<td>Register a callback for UNIT_DIED.</td>
</tr>
<tr>
	<td><a href="#registerengagemob-func-">RegisterEngageMob (func, ...)</a></td>
	<td>Register a callback for a unit nameplate entering combat.</td>
</tr>
<tr>
	<td><a href="#ismobengaged-guid">IsMobEngaged (guid)</a></td>
	<td>Checks if a mob is engaged.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Unit-specific event update management</th>
</tr>
<tr>
	<td><a href="#registerunitevent-event-func-">RegisterUnitEvent (event, func, ...)</a></td>
	<td>Register a callback for a UNIT_* event for the specified units.</td>
</tr>
<tr>
	<td><a href="#unregisterunitevent-event-">UnregisterUnitEvent (event, ...)</a></td>
	<td>Unregister a callback for unit bound events.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Widget-specific event update management</th>
</tr>
<tr>
	<td><a href="#getwidgetinfo-widgettype-id">GetWidgetInfo (widgetType, id)</a></td>
	<td>Get a widget info table by widget type</td>
</tr>
<tr>
	<td><a href="#registerwidgetevent-id-func-allupdates">RegisterWidgetEvent (id, func[, allUpdates])</a></td>
	<td>Register a callback for a widget event for the specified widget id.</td>
</tr>
<tr>
	<td><a href="#unregisterwidgetevent-id">UnregisterWidgetEvent (id)</a></td>
	<td>Unregister a callback for widget events.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Engage/wipe checking and unit scanning</th>
</tr>
<tr>
	<td><a href="#isanyencounterinprogress-">IsAnyEncounterInProgress ()</a></td>
	<td>Return the result of Blizzard's IsEncounterInProgress() function</td>
</tr>
<tr>
	<td><a href="#registerbossevent-bossid-func">RegisterBossEvent (bossID, func)</a></td>
	<td>Register a callback for the INSTANCE_ENCOUNTER_ENGAGE_UNIT event for the specified boss ID.</td>
</tr>
<tr>
	<td><a href="#unregisterbossevent-bossid">UnregisterBossEvent (bossID)</a></td>
	<td>Unregister a callback for the INSTANCE_ENCOUNTER_ENGAGE_UNIT event.</td>
</tr>
<tr>
	<td><a href="#unittokenfromguid-guid">UnitTokenFromGUID (guid)</a></td>
	<td>Fetches a unit id by scanning available targets.</td>
</tr>
<tr>
	<td><a href="#getunitidbyguid-id">GetUnitIdByGUID (id)</a></td>
	<td>Fetches a unit id by scanning available targets.</td>
</tr>
<tr>
	<td><a href="#getbossid-id">GetBossId (id)</a></td>
	<td>Fetches a unit id by scanning boss units 1 to 5 only.</td>
</tr>
<tr>
	<td><a href="#getunittarget-func-tankcheckexpiry-guid">GetUnitTarget (func, tankCheckExpiry, guid)</a></td>
	<td>Register a callback to get the first non-tank target of a mob.</td>
</tr>
<tr>
	<td><a href="#checkforengage-">CheckForEngage ()</a></td>
	<td>Start a repeating timer checking if your group is in combat with a boss.</td>
</tr>
<tr>
	<td><a href="#checkforwipe-">CheckForWipe ()</a></td>
	<td>Start a repeating timer checking if your group has left combat with a boss.</td>
</tr>
<tr>
	<td><a href="#getnextbosstarget-func-guid-timetowait">GetNextBossTarget (func, guid[, timeToWait])</a></td>
	<td>Register a callback to get the next target a boss swaps to (boss1 - boss5).</td>
</tr>
<tr>
	<td><a href="#registertargetevents-func">RegisterTargetEvents (func)</a></td>
	<td>Register a set of events commonly used for raid marking functionality and pass the unit to a designated function.</td>
</tr>
<tr>
	<td><a href="#unregistertargetevents-">UnregisterTargetEvents ()</a></td>
	<td>Unregister the events registered by `RegisterTargetEvents`.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Misc utility functions</th>
</tr>
<tr>
	<td><a href="#newtargetlist-">NewTargetList ()</a></td>
	<td>Get a table that colors player names based on class.</td>
</tr>
<tr>
	<td><a href="#colorname-player-overwrite-disablebarcolors">ColorName (player[, overwrite[, disableBarColors]])</a></td>
	<td>Color a player name based on class.</td>
</tr>
<tr>
	<td><a href="#roundnumber-numbertoround-numdigits">RoundNumber (numberToRound, numDigits)</a></td>
	<td>Round a number to specific digits</td>
</tr>
<tr>
	<td><a href="#deletefromtable-table-item">DeleteFromTable (table, item)</a></td>
	<td>Delete a specific item from a table.</td>
</tr>
<tr>
	<td><a href="#tabletostring-table-entries">TableToString (table, entries)</a></td>
	<td>Concatenate all the entries from a table into a string separated with commas.</td>
</tr>
<tr>
	<td><a href="#getmaxplayers-">GetMaxPlayers ()</a></td>
	<td>Get the max player count of the current instance.</td>
</tr>
<tr>
	<td><a href="#difficulty-">Difficulty ()</a></td>
	<td>Get the current instance difficulty.</td>
</tr>
<tr>
	<td><a href="#difficultyname-">DifficultyName ()</a></td>
	<td>Get the current instance difficulty name in English.</td>
</tr>
<tr>
	<td><a href="#lfr-">LFR ()</a></td>
	<td>Check if in a Looking for Raid instance.</td>
</tr>
<tr>
	<td><a href="#story-">Story ()</a></td>
	<td>Check if in a Follower, Quest, or Story instance.</td>
</tr>
<tr>
	<td><a href="#normal-">Normal ()</a></td>
	<td>Check if in a Normal difficulty instance.</td>
</tr>
<tr>
	<td><a href="#easy-">Easy ()</a></td>
	<td>Check if in a Looking for Raid or Normal difficulty instance.</td>
</tr>
<tr>
	<td><a href="#heroic-">Heroic ()</a></td>
	<td>Check if in a Heroic difficulty instance.</td>
</tr>
<tr>
	<td><a href="#mythic-">Mythic ()</a></td>
	<td>Check if in a Mythic or Mythic+ difficulty instance.</td>
</tr>
<tr>
	<td><a href="#mythicplus-">MythicPlus ()</a></td>
	<td>Check if in a Mythic+ difficulty instance.</td>
</tr>
<tr>
	<td><a href="#retail-">Retail ()</a></td>
	<td>Check if the current game type is Retail.</td>
</tr>
<tr>
	<td><a href="#classic-">Classic ()</a></td>
	<td>Check if the current game type is any form of Classic.</td>
</tr>
<tr>
	<td><a href="#vanilla-">Vanilla ()</a></td>
	<td>Check if the current game type is Vanilla.</td>
</tr>
<tr>
	<td><a href="#tbc-">TBC ()</a></td>
	<td>Check if the current game type is Burning Crusade.</td>
</tr>
<tr>
	<td><a href="#wrath-">Wrath ()</a></td>
	<td>Check if the current game type is Wrath of the Lich King.</td>
</tr>
<tr>
	<td><a href="#cataclysm-">Cataclysm ()</a></td>
	<td>Check if the current game type is Cataclysm.</td>
</tr>
<tr>
	<td><a href="#mistsofpandaria-">MistsOfPandaria ()</a></td>
	<td>Check if the current game type is Mists of Pandaria.</td>
</tr>
<tr>
	<td><a href="#getseason-">GetSeason ()</a></td>
	<td>Get the current season.</td>
</tr>
<tr>
	<td><a href="#timerunning-">Timerunning ()</a></td>
	<td>Check if the player is Timerunning.</td>
</tr>
<tr>
	<td><a href="#mobid-guid">MobId (GUID)</a></td>
	<td>Extract a creature ID from a GUID.</td>
</tr>
<tr>
	<td><a href="#spellname-spellidorsectionid">SpellName (spellIdOrSectionId)</a></td>
	<td>Get a localized spell name from an id.</td>
</tr>
<tr>
	<td><a href="#spelltexture-spellidorsectionid">SpellTexture (spellIdOrSectionId)</a></td>
	<td>Get a spell texture from an id.</td>
</tr>
<tr>
	<td><a href="#bossname-journalencounterid">BossName (journalEncounterId)</a></td>
	<td>Get a localized boss name from a journal-based encounter id.</td>
</tr>
<tr>
	<td><a href="#achievementname-achievementid">AchievementName (achievementId)</a></td>
	<td>Get a localized achievement name from an id.</td>
</tr>
<tr>
	<td><a href="#me-guid">Me (guid)</a></td>
	<td>Check if a GUID is you.</td>
</tr>
<tr>
	<td><a href="#ambiguate-name-context">Ambiguate (name, context)</a></td>
	<td>Returns a version of a character-realm string suitable for use in a given context.</td>
</tr>
<tr>
	<td><a href="#unitisdeadorghost-unit">UnitIsDeadOrGhost (unit)</a></td>
	<td>Returns true if the unit is dead or in ghost form.</td>
</tr>
<tr>
	<td><a href="#unitisplayer-unit">UnitIsPlayer (unit)</a></td>
	<td>Returns true if the unit is a player.</td>
</tr>
<tr>
	<td><a href="#unitname-unit">UnitName (unit)</a></td>
	<td>Get the full name of a unit.</td>
</tr>
<tr>
	<td><a href="#unitsex-unit">UnitSex (unit)</a></td>
	<td>Get the sex of a unit.</td>
</tr>
<tr>
	<td><a href="#unitlevel-unit">UnitLevel (unit)</a></td>
	<td>Returns the level of a unit or -1 for boss units or hostile units 10 levels above the player (Level ??).</td>
</tr>
<tr>
	<td><a href="#unitguid-unit">UnitGUID (unit)</a></td>
	<td>Get the Globally Unique Identifier of a unit.</td>
</tr>
<tr>
	<td><a href="#unitcastbarid-unit">UnitCastBarID (unit)</a></td>
	<td>Get the castBarID of a unit's current spell cast.</td>
</tr>
<tr>
	<td><a href="#unitchannelbarid-unit">UnitChannelBarID (unit)</a></td>
	<td>Get the castBarID of a unit's current channeled spell.</td>
</tr>
<tr>
	<td><a href="#getunitminmaxrange-unit">GetUnitMinMaxRange (unit)</a></td>
	<td>Get the minimum and maximum range of a unit</td>
</tr>
<tr>
	<td><a href="#unitwithinrange-unit-range">UnitWithinRange (unit, range)</a></td>
	<td>Check whether a hostile unit is within a specific range, check is performed based on specific item ranges.</td>
</tr>
<tr>
	<td><a href="#unitisinteractable-unit">UnitIsInteractable (unit)</a></td>
	<td>Check if a unit is interactable</td>
</tr>
<tr>
	<td><a href="#gethealth-unit">GetHealth (unit)</a></td>
	<td>Get the health percentage of a unit.</td>
</tr>
<tr>
	<td><a href="#getplayeraura-spellid-unit">GetPlayerAura (spellId[, unit])</a></td>
	<td>Get the aura info of the player using a spell ID.</td>
</tr>
<tr>
	<td><a href="#getunitaura-unit-spellid">GetUnitAura (unit, spellId)</a></td>
	<td>Get the aura info of a specific unit using a spell ID.</td>
</tr>
<tr>
	<td><a href="#unitbuff-unit-spell">UnitBuff (unit, spell)</a></td>
	<td>Get the buff info of a unit.</td>
</tr>
<tr>
	<td><a href="#unitdebuff-unit-spell">UnitDebuff (unit, spell)</a></td>
	<td>Get the debuff info of a unit.</td>
</tr>
<tr>
	<td><a href="#solo-">Solo ()</a></td>
	<td>Check if you're the only person inside an instance, despite being in a group or not.</td>
</tr>
<tr>
	<td><a href="#registerwhisperemotecomms-func">RegisterWhisperEmoteComms (func)</a></td>
	<td>Register a wrapper around the CHAT_MSG_ADDON event that listens to Transcriptor comms sent by the core on every RAID_BOSS_WHISPER.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Gossip API</th>
</tr>
<tr>
	<td><a href="#getgossipoptions-">GetGossipOptions ()</a></td>
	<td>Request the gossip options of the selected NPC</td>
</tr>
<tr>
	<td><a href="#selectgossipoption-optionnumber-skipconfirmdialogbox">SelectGossipOption (optionNumber[, skipConfirmDialogBox])</a></td>
	<td>Select a specific NPC gossip option</td>
</tr>
<tr>
	<td><a href="#getgossipid-id">GetGossipID (id)</a></td>
	<td>Request the gossip options of a specific gossip ID</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Player Choice API</th>
</tr>
<tr>
	<td><a href="#selectplayerchoicebutton-choiceinfo-choicenumber-buttonnumber">SelectPlayerChoiceButton (choiceInfo, choiceNumber, buttonNumber)</a></td>
	<td>Select a specific player choice button</td>
</tr>
<tr>
	<td><a href="#getplayerchoicespellid-choiceinfo-choicenumber">GetPlayerChoiceSpellID (choiceInfo, choiceNumber)</a></td>
	<td>Get the spell ID of a specific choice</td>
</tr>
<tr>
	<td><a href="#getplayerchoicecount-choiceinfo">GetPlayerChoiceCount (choiceInfo)</a></td>
	<td>Get the current count of player choices</td>
</tr>
<tr>
	<td><a href="#getplayerchoicebuttoncount-choiceinfo-choicenumber">GetPlayerChoiceButtonCount (choiceInfo, choiceNumber)</a></td>
	<td>Get the current amount of buttons a specific choice has available</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Group checking</th>
</tr>
<tr>
	<td><a href="#iterategroup-noinstancefilter">IterateGroup ([noInstanceFilter])</a></td>
	<td>Iterate over your group.</td>
</tr>
<tr>
	<td><a href="#gettargetlist-">GetTargetList ()</a></td>
	<td>Get a list of targetable unit tokens and the active count to scan.</td>
</tr>
<tr>
	<td><a href="#getgrouptargetlist-">GetGroupTargetList ()</a></td>
	<td>Get a list of group member target unit tokens and the active count to scan.</td>
</tr>
<tr>
	<td><a href="#getgroupunittarget-unit">GetGroupUnitTarget (unit)</a></td>
	<td>Get the target unit token for a group member unit token (raid1-raid40, party1-party4).</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Role checking</th>
</tr>
<tr>
	<td><a href="#updaterolepositions-">UpdateRolePositions ()</a></td>
	<td>Ask LibSpecialization to update the role positions of everyone in your group.</td>
</tr>
<tr>
	<td><a href="#melee-playernameplayername">Melee ([playerName="playerName"])</a></td>
	<td>Check if your talent tree role is MELEE.</td>
</tr>
<tr>
	<td><a href="#ranged-playernameplayername">Ranged ([playerName="playerName"])</a></td>
	<td>Check if your talent tree role is RANGED.</td>
</tr>
<tr>
	<td><a href="#tanking-targetunit-sourceunitplayer">Tanking (targetUnit[, sourceUnit="player"])</a></td>
	<td>Check if you are tanking a specific NPC unit.</td>
</tr>
<tr>
	<td><a href="#topthreat-targetunit-sourceunitplayer">TopThreat (targetUnit[, sourceUnit="player"])</a></td>
	<td>Check if you have the highest threat on a specific NPC unit.</td>
</tr>
<tr>
	<td><a href="#threattarget-sourceunit-targetunit">ThreatTarget (sourceUnit[, targetUnit])</a></td>
	<td>Check if a player is the current threat target of a specific NPC, or any available NPC.</td>
</tr>
<tr>
	<td><a href="#tank-playername-unittoken">Tank ([playerName[, unitToken]])</a></td>
	<td>Check if your talent tree role is TANK.</td>
</tr>
<tr>
	<td><a href="#healer-playername-unittoken">Healer ([playerName[, unitToken]])</a></td>
	<td>Check if your talent tree role is HEALER.</td>
</tr>
<tr>
	<td><a href="#damager-playername-unittoken">Damager ([playerName[, unitToken]])</a></td>
	<td>Check if your talent tree role is DAMAGER.</td>
</tr>
<tr>
	<td><a href="#dispeller-dispeltype-isoffensive-key">Dispeller (dispelType[, isOffensive[, key]])</a></td>
	<td>Check if you can dispel.</td>
</tr>
<tr>
	<td><a href="#interrupter-guid">Interrupter ([guid])</a></td>
	<td>Check if you can interrupt.</td>
</tr>
<tr>
	<td><a href="#hostile-flags">Hostile (flags)</a></td>
	<td>Check if the unit is hostile.</td>
</tr>
<tr>
	<td><a href="#friendly-flags">Friendly (flags)</a></td>
	<td>Check if the unit is friendly.</td>
</tr>
<tr>
	<td><a href="#player-flags">Player (flags)</a></td>
	<td>Check if the unit is a player.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Option flag check</th>
</tr>
<tr>
	<td><a href="#checkoption-key-flag">CheckOption (key, flag)</a></td>
	<td>Check if an option has a flag set.</td>
</tr>
<tr>
	<td><a href="#canpassrolerestrictions-key">CanPassRoleRestrictions (key)</a></td>
	<td>Check if the player passes the role restrictions for this option key.</td>
</tr>
<tr>
	<td><a href="#checkflag-key-flag">CheckFlag (key, flag)</a></td>
	<td>Check if an option key has a specific flag set.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">AltPower</th>
</tr>
<tr>
	<td><a href="#openaltpower-key-title-sorting-sync">OpenAltPower (key, title[, sorting[, sync]])</a></td>
	<td>Open the "Alternate Power" display.</td>
</tr>
<tr>
	<td><a href="#closealtpower-key">CloseAltPower ([key])</a></td>
	<td>Close the "Alternate Power" display.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">InfoBox</th>
</tr>
<tr>
	<td><a href="#setinfo-key-line-text-r-g-b">SetInfo (key, line, text[, r[, g[, b]]])</a></td>
	<td>Update a specific line on the "Info Box" display.</td>
</tr>
<tr>
	<td><a href="#setinfobytable-key-tbl-tableentries-linestart-reverseorder">SetInfoByTable (key, tbl[, tableEntries[, lineStart[, reverseOrder]]])</a></td>
	<td>Set the "Info Box" display to show a list of players and their assigned values in ascending order.</td>
</tr>
<tr>
	<td><a href="#setinfobarsbytable-key-tbl-reverseorder">SetInfoBarsByTable (key, tbl, reverseOrder)</a></td>
	<td>Set the "Info Box" display to show a list of players and their assigned values in ascending order with bars counting down a specified duration.</td>
</tr>
<tr>
	<td><a href="#setinfotitle-key-title">SetInfoTitle (key, title)</a></td>
	<td>Update the title of an already open "Info Box".</td>
</tr>
<tr>
	<td><a href="#setinfobar-key-line-percentage-r-g-b-a">SetInfoBar (key, line, percentage[, r[, g[, b[, a]]]])</a></td>
	<td>Show a background bar in an already open "Info Box".</td>
</tr>
<tr>
	<td><a href="#setinfotimerbar-key-line-textline-starttime-duration-r-g-b-a">SetInfoTimerBar (key, line[, textLine], startTime, duration[, r[, g[, b[, a]]]])</a></td>
	<td>Start a timer bar in an already open "Info Box".</td>
</tr>
<tr>
	<td><a href="#openinfo-key-title-lines">OpenInfo (key, title[, lines])</a></td>
	<td>Open the "Info Box" display.</td>
</tr>
<tr>
	<td><a href="#closeinfo-key">CloseInfo (key)</a></td>
	<td>Close the "Info Box" display.</td>
</tr>
<tr>
	<td><a href="#startinfoupdater-key-interval-func">StartInfoUpdater (key, interval, func)</a></td>
	<td>Repeatedly invoke a callback while the "Info Box" is open.</td>
</tr>
<tr>
	<td><a href="#stopinfoupdater-">StopInfoUpdater ()</a></td>
	<td>Stop the currently running "Info Box" updater, if any.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Proximity</th>
</tr>
<tr>
	<td><a href="#openproximity-key-range-player-isreverse">OpenProximity (key, range[, player[, isReverse]])</a></td>
	<td>Open the proximity display.</td>
</tr>
<tr>
	<td><a href="#closeproximity-key">CloseProximity ([key])</a></td>
	<td>Close the proximity display.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Messages</th>
</tr>
<tr>
	<td><a href="#canceldelayedmessage-text">CancelDelayedMessage (text)</a></td>
	<td>Cancel a delayed message.</td>
</tr>
<tr>
	<td><a href="#delayedmessage-key-delay-color-text-icon-sound">DelayedMessage (key, delay, color[, text[, icon[, sound]]])</a></td>
	<td>Schedule a delayed message.</td>
</tr>
<tr>
	<td><a href="#messageold-key-color-sound-text-icon">MessageOld (key, color[, sound[, text[, icon]]])</a></td>
	<td>Display a colored message.</td>
</tr>
<tr>
	<td><a href="#message-key-color-text-icon-disableemphasize-customdisplaytime">Message (key, color[, text[, icon[, disableEmphasize[, customDisplayTime]]]])</a></td>
	<td>Display a colored message.</td>
</tr>
<tr>
	<td><a href="#personalmessage-key-localestring-text-icon">PersonalMessage (key[, localeString[, text[, icon]]])</a></td>
	<td>Display a personal message in blue.</td>
</tr>
<tr>
	<td><a href="#stackmessageold-key-player-stack-color-sound-text-icon">StackMessageOld (key, player, stack, color[, sound[, text[, icon]]])</a></td>
	<td>Display a buff/debuff stack warning message.</td>
</tr>
<tr>
	<td><a href="#stackmessage-key-color-player-stack-noemphuntil-text-icon">StackMessage (key, color, player, stack, noEmphUntil[, text[, icon]])</a></td>
	<td>Display a buff/debuff stack warning message.</td>
</tr>
<tr>
	<td><a href="#targetmessageold-key-player-color-sound-text-icon-alwaysplaysound">TargetMessageOld (key, player, color[, sound[, text[, icon[, alwaysPlaySound]]]])</a></td>
	<td>Display a target message.</td>
</tr>
<tr>
	<td><a href="#targetsmessageold-key-color-playertable-playercount-text-icon-customtime-markers">TargetsMessageOld (key, color, playerTable, playerCount[, text[, icon[, customTime[, markers]]]])</a></td>
	<td>Display a target message of multiple players using a table.</td>
</tr>
<tr>
	<td><a href="#targetsmessage-key-color-playertable-playercount-text-icon-customtime">TargetsMessage (key, color, playerTable, playerCount[, text[, icon[, customTime]]])</a></td>
	<td>Display a target message of multiple players using a table.</td>
</tr>
<tr>
	<td><a href="#targetmessage-key-color-player-text-icon">TargetMessage (key, color, player[, text[, icon]])</a></td>
	<td>Display a target message of a single player.</td>
</tr>
<tr>
	<td><a href="#stopblizzmessages-duration">StopBlizzMessages (duration)</a></td>
	<td>Temporarily prevent any Blizzard boss messages from showing for the specified duration</td>
</tr>
<tr>
	<td><a href="#targetmessagefromblizzmessage-key-duration-color-text-icon">TargetMessageFromBlizzMessage (key, duration, color[, text[, icon]])</a></td>
	<td>Temporarily replace the next Blizzard boss message with a TargetMessage</td>
</tr>
<tr>
	<td><a href="#secrettargetmessage-key-color-info-text-icon">SecretTargetMessage (key, color, info[, text[, icon]])</a></td>
	<td>Similar to TargetMessage but expects the player name to be a secret</td>
</tr>
<tr>
	<td><a href="#personalmessagefromblizzmessage-key-duration-localestring-text-icon-mustdefinetarget-callbackifonme">PersonalMessageFromBlizzMessage (key, duration[, localeString[, text[, icon[, mustDefineTarget[, callbackIfOnMe]]]]])</a></td>
	<td>Temporarily replace the next Blizzard boss message with a personal message in blue</td>
</tr>
<tr>
	<td><a href="#secretmessage-key-color-spellid-unit">SecretMessage (key, color, spellId[, unit])</a></td>
	<td>Show a message for a secret spellId.</td>
</tr>
<tr>
	<td><a href="#blockbossemotes-">BlockBossEmotes ()</a></td>
	<td>Prevent any middle-screen boss emotes from showing.</td>
</tr>
<tr>
	<td><a href="#allowbossemotes-">AllowBossEmotes ()</a></td>
	<td>Allow middle-screen boss emotes to show, use after blocking them.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Bars</th>
</tr>
<tr>
	<td><a href="#bar-key-length-text-icon-eventid">Bar (key, length[, text[, icon[, eventId]]])</a></td>
	<td>Display a bar.</td>
</tr>
<tr>
	<td><a href="#cdbar-key-length-text-icon-eventid">CDBar (key, length[, text[, icon[, eventId]]])</a></td>
	<td>Display a cooldown bar.</td>
</tr>
<tr>
	<td><a href="#targetbar-key-length-player-text-icon">TargetBar (key, length, player[, text[, icon]])</a></td>
	<td>Display a target bar.</td>
</tr>
<tr>
	<td><a href="#castbar-key-length-text-icon-eventid">CastBar (key, length[, text[, icon[, eventId]]])</a></td>
	<td>Display a cast bar.</td>
</tr>
<tr>
	<td><a href="#stopbar-text-player">StopBar (text[, player])</a></td>
	<td>Stop a bar.</td>
</tr>
<tr>
	<td><a href="#stopcastbar-textorkey-renameposition">StopCastBar (textOrKey[, renamePosition])</a></td>
	<td>Stop a cast bar.</td>
</tr>
<tr>
	<td><a href="#pausebar-key-text">PauseBar (key[, text])</a></td>
	<td>Pause a bar.</td>
</tr>
<tr>
	<td><a href="#resumebar-key-text">ResumeBar (key[, text])</a></td>
	<td>Resume a paused bar.</td>
</tr>
<tr>
	<td><a href="#bartimeleft-text">BarTimeLeft (text)</a></td>
	<td>Get the time left for a running bar.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Nameplates</th>
</tr>
<tr>
	<td><a href="#nameplate-key-seconds-guid-customiconortext">Nameplate (key, seconds, guid[, customIconOrText])</a></td>
	<td>Start showing a nameplate icon.</td>
</tr>
<tr>
	<td><a href="#stopnameplate-key-guid-text">StopNameplate (key, guid[, text])</a></td>
	<td>Stop showing a nameplate icon.</td>
</tr>
<tr>
	<td><a href="#clearnameplate-guid">ClearNameplate (guid)</a></td>
	<td>Clear everything on a nameplate.</td>
</tr>
<tr>
	<td><a href="#showplates-">ShowPlates ()</a></td>
	<td>[DEPRECATED] Toggle showing hostile nameplates to the enabled state.</td>
</tr>
<tr>
	<td><a href="#hideplates-">HidePlates ()</a></td>
	<td>[DEPRECATED] Toggle showing hostile nameplates to the disabled state.</td>
</tr>
<tr>
	<td><a href="#addplateicon-spellid-guid-duration-desaturate">AddPlateIcon (spellId, guid[, duration[, desaturate]])</a></td>
	<td>[DEPRECATED] Add icon to hostile nameplate.</td>
</tr>
<tr>
	<td><a href="#removeplateicon-spellid-guid">RemovePlateIcon (spellId, guid)</a></td>
	<td>[DEPRECATED] Remove icon from hostile nameplate.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Icons</th>
</tr>
<tr>
	<td><a href="#primaryicon-key-player">PrimaryIcon (key[, player])</a></td>
	<td>Set the primary (skull by default) raid target icon.</td>
</tr>
<tr>
	<td><a href="#secondaryicon-key-player">SecondaryIcon (key[, player])</a></td>
	<td>Set the secondary (cross by default) raid target icon.</td>
</tr>
<tr>
	<td><a href="#customicon-key-unit-icon">CustomIcon (key, unit[, icon])</a></td>
	<td>Directly set any raid target icon on a unit based on a custom option key.</td>
</tr>
<tr>
	<td><a href="#geticon-unitorflags">GetIcon (unitOrFlags)</a></td>
	<td>Get the raid target icon currently set on a unit based on a unit token (string) or combat log flags (number).</td>
</tr>
<tr>
	<td><a href="#geticontexture-position">GetIconTexture (position)</a></td>
	<td>Get the raid target icon texture from a number ranging from 1-8</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Chat</th>
</tr>
<tr>
	<td><a href="#say-key-msg-directprint-englishtext">Say (key, msg[, directPrint[, englishText]])</a></td>
	<td>Send a message in SAY.</td>
</tr>
<tr>
	<td><a href="#yell-key-msg-directprint-englishtext">Yell (key, msg[, directPrint[, englishText]])</a></td>
	<td>Send a message in YELL.</td>
</tr>
<tr>
	<td><a href="#cancelsaycountdown-key">CancelSayCountdown (key)</a></td>
	<td>Cancel a countdown using say messages.</td>
</tr>
<tr>
	<td><a href="#cancelyellcountdown-key">CancelYellCountdown (key)</a></td>
	<td>Cancel a countdown using yell messages.</td>
</tr>
<tr>
	<td><a href="#saycountdown-key-seconds-textoricon-startat-englishtext">SayCountdown (key, seconds[, textOrIcon[, startAt[, englishText]]])</a></td>
	<td>Start a countdown using say messages.</td>
</tr>
<tr>
	<td><a href="#yellcountdown-key-seconds-textoricon-startat-englishtext">YellCountdown (key, seconds[, textOrIcon[, startAt[, englishText]]])</a></td>
	<td>Start a countdown using yell messages.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Misc</th>
</tr>
<tr>
	<td><a href="#issecret-value">IsSecret (value)</a></td>
	<td>Check if a value is flagged as being a secret</td>
</tr>
<tr>
	<td><a href="#simpletimer-func-delay">SimpleTimer (func, delay)</a></td>
	<td>Trigger a function after a specific delay</td>
</tr>
<tr>
	<td><a href="#schedulecallback-key-delay-func">ScheduleCallback (key, delay, func)</a></td>
	<td>Schedule or replace a keyed callback after a delay.</td>
</tr>
<tr>
	<td><a href="#schedulecallbackat-key-timestamp-func">ScheduleCallbackAt (key, timestamp, func)</a></td>
	<td>Schedule or replace a keyed callback at a specific GetTime() timestamp.</td>
</tr>
<tr>
	<td><a href="#cancelcallback-key">CancelCallback (key)</a></td>
	<td>Cancel a callback scheduled with ScheduleCallback or ScheduleCallbackAt.</td>
</tr>
<tr>
	<td><a href="#hascallback-key">HasCallback (key)</a></td>
	<td>Check whether a keyed callback is currently scheduled.</td>
</tr>
<tr>
	<td><a href="#getcallbackremainingtime-key">GetCallbackRemainingTime (key)</a></td>
	<td>Get the remaining time for a scheduled keyed callback.</td>
</tr>
<tr>
	<td><a href="#flash-key-icon">Flash (key[, icon])</a></td>
	<td>Flash the screen edges.</td>
</tr>
<tr>
	<td><a href="#playsound-key-sound-voice-player">PlaySound (key, sound[, voice[, player]])</a></td>
	<td>Play a sound.</td>
</tr>
<tr>
	<td><a href="#playvictorysound-">PlayVictorySound ()</a></td>
	<td>Request to play the victory sound.</td>
</tr>
<tr>
	<td><a href="#playsoundfile-sound-channel">PlaySoundFile (sound[, channel])</a></td>
	<td>Play a sound file.</td>
</tr>
<tr>
	<td><a href="#sync-msg-extra-noresend">Sync (msg[, extra[, noResend]])</a></td>
	<td>Send an addon sync to other players.</td>
</tr>
<tr>
	<td><a href="#abbreviatenumber-amount">AbbreviateNumber (amount)</a></td>
	<td>Return a string as a formatted abbreviated number.</td>
</tr>
<tr>
	<td><a href="#isunitblockedfromwipehealthcheck-creatureid">IsUnitBlockedFromWipeHealthCheck (creatureID)</a></td>
	<td>Check if this unit should not be shown in the wipe health check.</td>
</tr>
<tr>
	<td><a href="#setblockedunitsforwipehealthcheck-listofunits">SetBlockedUnitsForWipeHealthCheck (listOfUnits)</a></td>
	<td>Assign a list of units that should never show in the wipe health check.</td>
</tr>
<tr>
	<td><a href="#berserk-seconds-nomessages-customboss-customberserk-customfinalmessage-custombartext">Berserk (seconds[, noMessages[, customBoss[, customBerserk[, customFinalMessage[, customBarText]]]]])</a></td>
	<td>Start a "berserk" bar, and optionally also show an engage message, and multiple reminder messages.</td>
</tr>
<tr>
	<td><a href="#stopberserk-bartext-customboss-customfinalmessage">StopBerserk (barText[, customBoss[, customFinalMessage]])</a></td>
	<td>Stop a "berserk" bar, and any related messages.</td>
</tr>
</table>


# Core module functionality

### RegisterEnableMob (...)

Register the module to enable on mob id.

**Parameters:**

 - `...`: [number]  Any number of mob ids

---

### IsEnableMob (mobId)

Check if a specific mob id would enable this module.

**Parameters:**

 - `mobId`: [number]  A singular specific mob id

**Returns:**

 -  true or nil

---

### SetTrashModule (isTrashModule)

Mark this module as being a module for trash mobs

**Parameters:**

 - `isTrashModule`: [bool]  If true, this module is marked as a trash module and the display name is changed to &quot;Trash&quot;

---

### IsTrashModule ()

Check if this is a module for trash mobs


**Returns:**

 -  boolean

---

### SetEnabledOnInstanceEntry (shouldEnable)

Mark this module as being a module that enables when entering the instance

**Parameters:**

 - `shouldEnable`: [bool]

---

### IsEnabledOnInstanceEntry ()

Check if this module should be enabled when entering the instance


**Returns:**

 -  boolean

---

### SetWorldModule (isWorldModule)

Mark this module as being a module for world bosses

**Parameters:**

 - `isWorldModule`: [bool]  If true, this module is marked as a world module

---

### IsWorldModule ()

Check if this is a module for world bosses


**Returns:**

 -  boolean

---

### SetUsesRangeChecks (isUsingRangeChecks)

Mark this module as using range checking API.

**Parameters:**

 - `isUsingRangeChecks`: [bool]  If true, this module is marked as using range checking API

---

### IsUsingRangeChecks ()

Check if this is module is marked as using range checking API.


**Returns:**

 -  boolean

---

### UseCustomTimers (useCustomTimers, noAfterBossError)

Set this module to have custom timers and stop listening to Blizzard&apos;s timeline timers.

**Parameters:**

 - `useCustomTimers`: [bool]  When true, disables listening to Blizz timeline timers
 - `noAfterBossError`: [bool]  When true, no error will be shown to the user at the end of the boss encounter if :ErrorForTimelineEvent was triggered

---

### ShouldShowBars ()

Check if this module should show custom timer bars.


**Returns:**

 -  true or nil

---

### SetPrivateAuraSounds (spellIDTable)

Set private aura spell IDs.  [DEPRECATED]

**Parameters:**

 - `spellIDTable`:  the options table

---

### HasPrivateAuraSounds ()

Check if a module has private aura sounds.  [DEPRECATED]


**Returns:**

 -  boolean

---

### GetOption (key)

Check if a module option is enabled.
 This is a wrapper around the self.db.profile[key] table.

**Parameters:**

 - `key`

**Returns:**

 -  boolean or number, depending on option type

---

### IsEnabled ()

Module enabled check.
 A module is either enabled or disabled.


**Returns:**

 -  true or nil

---

### IsEngaged ()

Module engaged check.
 A module is either engaged in combat or not.


**Returns:**

 -  true or nil

---

### GetStage ()

Check what stage of the encounter the module is set to.


**Returns:**

 -  number

---

### SetStage (stage)

Set a module to a specific stage of the encounter

**Parameters:**

 - `stage`: [number]  the stage to set the module to

---

### SetSortOrder (order)

Set this module&apos;s sort order in the encounter list.
 The list is sorted by value, lower first; the default is 0 and equal values keep registration order.

**Parameters:**

 - `order`: [number]  Sort value

---

### GetSortOrder ()

Get this module&apos;s sort order.


**Returns:**

 -  number Sort order, or 0 if none is set

---

### GetMenuIcon (menuIcon)

Fetch the path to a specific menu icon

**Parameters:**

 - `menuIcon`: [string]  the specific menu icon to fetch the path for

**Returns:**

 -  string

---

### Debug (...)

Create a log entry in the Transcriptor addon if it is running

**Parameters:**

 - `...`:  any number of values to concatenate into the log entry

---

### Error (message, chatOnly)

Show an error after the encounter has ended

**Parameters:**

 - `message`: [string]  the message to show to the user
 - `chatOnly`: [bool]  if the message should only be shown in chat, and not sent to the error handler

---

### ErrorForTimelineEvent (eventInfo)

Print an error message with event information after the encounter has ended

**Parameters:**

 - `eventInfo`:  The event information table from the ENCOUNTER_TIMELINE_EVENT_ADDED events

---

### GetVersion ()

Returns the version of the addon owning this module
 e.g.  &quot;422#abc1234&quot; or &quot;v12.1.0&quot;


---

# Enable triggers

### SetEncounterID (encounterId)

Set the encounter id for this module.  (As used by events ENCOUNTER_START, ENCOUNTER_END &amp; BOSS_KILL)
 If this is set, no engage or wipe checking is required. The module will use this id and all engage/wipe checking will be handled automatically.

**Parameters:**

 - `encounterId`: [number]  The encounter id

---

### GetEncounterID ()

Get the encounter id used for this module.  (As used by events ENCOUNTER_START, ENCOUNTER_END &amp; BOSS_KILL)


**Returns:**

 -  number

---

### IsEncounterID (encounterId)

Check if a specific encounter ID is registered this module.

**Parameters:**

 - `encounterId`: [number]  A singular specific encounter ID

**Returns:**

 -  boolean

---

### GetZoneID ()

Get the zone ID used for this module.


**Returns:**

 -  number

---

### IsZoneID (zoneId)

Check if a specific zone ID is registered for this module.

**Parameters:**

 - `zoneId`: [number]  A singular specific zone ID

**Returns:**

 -  boolean

---

### SetJournalID (journalId)

Set the journal id used for this module.  (As used by the dungeon journal)
 Usually not set directly, but via the :NewBoss API

**Parameters:**

 - `journalId`: [number]  The journal id

---

### GetJournalID ()

Get the journal id used for this module.  (As used by the dungeon journal)


**Returns:**

 -  number

---

### SetRespawnTime (seconds)

Set the time in seconds before the boss respawns after a wipe.
 Used by the `Respawn` plugin to show a bar for the respawn time.

**Parameters:**

 - `seconds`: [number]  The respawn time

---

### GetRespawnTime ()

Get the time in seconds before the boss respawns after a wipe.


**Returns:**

 -  number

---

### otherMenu

The map id the boss should be listed under in the configuration menu, generally used for world bosses.


---

### SetAllowWin (bool)

Allow a module to activate the &quot;win&quot; functionality of BigWigs.
 When a boss is defeated, this boolean will allow a module to &quot;win&quot; even if it doesn&apos;t have a valid journal ID.

**Parameters:**

 - `bool`

---

### GetAllowWin ()

Check if a module has a &quot;win&quot; condition.


**Returns:**

 -  boolean

---

# Localization

### GetLocale ()

Get the current localization strings.


**Returns:**

 -  keyed table of localized strings

---

### SetDefaultLocale (localeTable)

Set the default locale table.

**Parameters:**

 - `localeTable`:  the default locale table

---

# Custom boss options

### AddMarkerOption (state, markType, icon, id, ...)

Create a custom marking option

**Parameters:**

 - `state`: [bool]  Boolean value to represent default state
 - `markType`: [string]  The type of string to return (player, npc, npc_aura)
 - `icon`: [number]  An icon id to be used for the option texture
 - `id`:  The spell id or journal id to be translated into a name, or a string to represent an entry in the boss module locale table. &quot;test&quot; would look up CL.test
 - `...`: [number]  a series of raid icons being used by the marker function e.g. (1, 2, 3)

**Returns:**

 -  an option string to be used in conjunction with :GetOption

---

### AddAutoTalkOption (state[, talkType[, name]])

Create a custom auto talk option

**Parameters:**

 - `state`: [bool]  Boolean value to represent default state
 - `talkType`: [string]  The type of description to use (&quot;boss&quot; or nil for generic) (_optional_)
 - `name`: [string]  A unique name the option should have if you want to create multiple options in one module (_optional_)

**Returns:**

 -  an option string to be used in conjunction with :GetOption

---

### AddAutoPlayerChoiceOption (state[, choiceType[, name]])

Create a custom auto player choice option

**Parameters:**

 - `state`: [bool]  Boolean value to represent default state
 - `choiceType`: [string]  The type of description to use (e.g. &quot;delve_power&quot;) (_optional_)
 - `name`: [string]  A unique name the option should have if you want to create multiple options in one module (_optional_)

**Returns:**

 -  an option string to be used in conjunction with :GetOption

---

# Renames

### GetRename (key, position)

Get the current rename for this key and position.

**Parameters:**

 - `key`
 - `position`

**Returns:**

 -  string

---

### GetRenameDefault (key, position)

Get the default rename for this key and position.

**Parameters:**

 - `key`
 - `position`

**Returns:**

 -  string or number (spell ID)

---

### IsRenameDefault (key, position)

Check if the rename for this key and position is currently set to default.

**Parameters:**

 - `key`
 - `position`

**Returns:**

 -  boolean

---

### GetRenameNote (key, position)

Get the note associated with this rename using its key and position.

**Parameters:**

 - `key`
 - `position`

**Returns:**

 -  string (note) if one exists, or nil

---

### GetRenameCount (key)

Get the amount of renames for this key.

**Parameters:**

 - `key`

**Returns:**

 -  number

---

### GetRenameOriginal (key, position)

Get the original name associated with this rename using its key

**Parameters:**

 - `key`
 - `position`

**Returns:**

 -  string or number (spell ID)

---

### IsRenameOriginal (key, position)

Check if the rename for this key and position is currently set to the original.

**Parameters:**

 - `key`
 - `position`

**Returns:**

 -  boolean

---

### IsRenameAvailable (key)

Check if this module has a rename set for this key

**Parameters:**

 - `key`

**Returns:**

 -  boolean

---

### HasRenames ()

Check if this module has a list of spell renames


**Returns:**

 -  boolean

---

### SetRenames (renamesTable)

Assign a list of spell renames.

**Parameters:**

 - `renamesTable`:  the table storing the renames

---

# Auras

### GetAuraAppliedSound (spellID)

Get the current aura applied sound.

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraAppliedDoseSound (spellID)

Get the current aura applied dose sound.

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraRemovedSound (spellID)

Get the current aura removed sound.

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraAppliedSoundDefault (spellID)

Get the default aura applied sound.

**Parameters:**

 - `spellID`

**Returns:**

 -  string

---

### GetAuraAppliedDoseSoundDefault (spellID)

Get the default aura applied dose sound.

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraRemovedSoundDefault (spellID)

Get the default aura removed sound.

**Parameters:**

 - `spellID`

**Returns:**

 -  string

---

### GetAuraSoundThrottle (spellID)

Get the aura sound throttle in seconds, which controls how often the sounds for this aura can play.

**Parameters:**

 - `spellID`

**Returns:**

 -  number or nil

---

### GetAuraDispelType (spellID)

Get the aura type.  (Magic/Poison/Etc)

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraMechanic (spellID)

Get the aura mechanic.  (Snare/Stun/Etc)

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraNote (spellID)

Get the aura note.

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraTip (spellID)

Get the aura tip.

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraHeader (spellID)

Get the aura header.

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### GetAuraDifficulty (spellID)

Get the aura difficulty.

**Parameters:**

 - `spellID`

**Returns:**

 -  string or nil

---

### IsAuraPlayerSource (spellID)

Check if the aura is applied with the player as the source unit.

**Parameters:**

 - `spellID`

**Returns:**

 -  boolean

---

### GetAuraCount ()

Get the total number of auras for this module.


**Returns:**

 -  number

---

### GetAuraPrimarySpellIDByIndex (index)

Get the primary spell ID of an aura via its index in the aura list.

**Parameters:**

 - `index`

**Returns:**

 -  number or nil

---

### GetAuraPrimarySpellIDBySpellID (spellID)

Get the primary spell ID of an aura via any/secondary spell ID.

**Parameters:**

 - `spellID`

**Returns:**

 -  number or nil

---

### GetAuraSecondarySpellIDBySpellID (spellID)

Get all secondary spell IDs of an aura via any/secondary spell ID.

**Parameters:**

 - `spellID`

**Returns:**

 -  table or nil

---

### GetAuraSpellIDToIndexList ()

Get the list of all spell IDs using the aura system for this module.


**Returns:**

 -  table

---

### IsAuraDataAvailable (spellID)

Check if this module has aura data set for this spellID.

**Parameters:**

 - `spellID`

**Returns:**

 -  boolean

---

### HasAuraData ()

Check if this module has any aura data.


**Returns:**

 -  boolean

---

### SetAuraData (auraDataTable)

Assign aura data to this module.

**Parameters:**

 - `auraDataTable`:  the table storing the aura data

---

# Combat log functions

### Emote (func, ...)

[DEPRECATED] Register a callback for CHAT_MSG_RAID_BOSS_EMOTE that matches text.

**Parameters:**

 - `func`:  callback function, passed (module, message, sender, language, channel, target, [standard CHAT_MSG args]...)
 - `...`:  any number of strings to match

---

### BossYell (func, ...)

[DEPRECATED] Register a callback for CHAT_MSG_MONSTER_YELL that matches text.

**Parameters:**

 - `func`:  callback function, passed (module, message, sender, language, channel, target, [standard CHAT_MSG args]...)
 - `...`:  any number of strings to match

---

### Log (event, func, ...)

Register a callback for COMBAT_LOG_EVENT.

**Parameters:**

 - `event`: [string]  COMBAT_LOG_EVENT to fire for e.g. SPELL_CAST_START
 - `func`:  callback function, passed a keyed table (sourceGUID, sourceName, sourceFlags, sourceRaidFlags, destGUID, destName, destFlags, destRaidFlags, spellId, spellName, extraSpellId, extraSpellName, amount)
 - `...`: [number]  any number of spell ids

---

### RemoveLog (event, ...)

Remove a callback for COMBAT_LOG_EVENT.

**Parameters:**

 - `event`: [string]  COMBAT_LOG_EVENT to register for
 - `...`: [number]  any number of spell ids

---

### Death (func, ...)

Register a callback for UNIT_DIED.

**Parameters:**

 - `func`:  callback function, passed a keyed table (mobId, destGUID, destName, destFlags, destRaidFlags)
 - `...`: [number]  any number of mob ids

---

### RegisterEngageMob (func, ...)

Register a callback for a unit nameplate entering combat.

**Parameters:**

 - `func`:  callback function, passed (guid, mobId)
 - `...`: [number]  any number of mob ids

---

### IsMobEngaged (guid)

Checks if a mob is engaged.

**Parameters:**

 - `guid`:  a mob to check

**Returns:**

 -  boolean

---

# Unit-specific event update management

### RegisterUnitEvent (event, func, ...)

Register a callback for a UNIT_* event for the specified units.

**Parameters:**

 - `event`: [string]  the event to register for
 - `func`:  callback function, passed (unit, eventargs...)
 - `...`: [string]  Any number of unit tokens

---

### UnregisterUnitEvent (event, ...)

Unregister a callback for unit bound events.

**Parameters:**

 - `event`: [string]  the event register for
 - `...`: [string]  Any number of unit tokens

---

# Widget-specific event update management

### GetWidgetInfo (widgetType, id)

Get a widget info table by widget type

**Parameters:**

 - `widgetType`: [string]  Choices are &quot;bar&quot;, &quot;text&quot; or &quot;delve&quot;
 - `id`: [number]  The id of the widget

**Returns:**

 -  table The widget info table

---

### RegisterWidgetEvent (id, func[, allUpdates])

Register a callback for a widget event for the specified widget id.

**Parameters:**

 - `id`: [number]  the id of the widget to listen to
 - `func`:  callback function, passed (widgetId, widgetValue, widgetInfoTable)
 - `allUpdates`: [bool]  If widget update events should always trigger the callback - even if the widget is hidden. (_optional_)

---

### UnregisterWidgetEvent (id)

Unregister a callback for widget events.

**Parameters:**

 - `id`: [number]  the widget id to stop listening to

---

# Engage/wipe checking and unit scanning

### IsAnyEncounterInProgress ()

Return the result of Blizzard&apos;s IsEncounterInProgress() function


---

### RegisterBossEvent (bossID, func)

Register a callback for the INSTANCE_ENCOUNTER_ENGAGE_UNIT event for the specified boss ID.  If the bossID is found to be a boss unit, the callback will be dispatched.

**Parameters:**

 - `bossID`: [number]  the ID of a boss to scan the boss units for
 - `func`:  callback function, passed (bossGUID, bossUnit, bossID)

---

### UnregisterBossEvent (bossID)

Unregister a callback for the INSTANCE_ENCOUNTER_ENGAGE_UNIT event.

**Parameters:**

 - `bossID`: [number]  the ID of a boss unit to stop listening to

---

### UnitTokenFromGUID (guid)

Fetches a unit id by scanning available targets.

**Parameters:**

 - `guid`: [string]  The GUID of the unit to find

**Returns:**

 -  unit id if found, nil otherwise

---

### GetUnitIdByGUID (id)

Fetches a unit id by scanning available targets.
 Scans through available targets such as bosses, nameplates and player targets
 in an attempt to find a valid unit id to return.

**Parameters:**

 - `id`:  GUID or mob/npc id

**Returns:**

 -  unit id if found, nil otherwise

---

### GetBossId (id)

Fetches a unit id by scanning boss units 1 to 5 only.

**Parameters:**

 - `id`:  Either the GUID or the mob/npc id of the boss unit to find

**Returns:**

 -  unit id if found, nil otherwise

 -  guid if found, nil otherwise

---

### GetUnitTarget (func, tankCheckExpiry, guid)

Register a callback to get the first non-tank target of a mob.
 Looks for the unit as defined by the GUID and then returns the target of that unit.
 If the target is a tank, it will keep looking until the designated time has elapsed.

**Parameters:**

 - `func`:  callback function, passed (module, playerName, playerGUID, elapsed)
 - `tankCheckExpiry`: [number]  seconds to wait, if a tank is still the target after this time, it will return the tank as the target (max 0.8)
 - `guid`: [string]  GUID of the mob to get the target of

---

### CheckForEngage ()

Start a repeating timer checking if your group is in combat with a boss.


---

### CheckForWipe ()

Start a repeating timer checking if your group has left combat with a boss.


---

### GetNextBossTarget (func, guid[, timeToWait])

Register a callback to get the next target a boss swaps to (boss1 - boss5).
 Looks for the boss as defined by the GUID and then returns the next target selected by that boss.
 Unlike the :GetBossTarget functionality, :GetNextBossTarget doesn&apos;t care what the target is, it will just fire the callback with whatever unit the boss targets next

**Parameters:**

 - `func`:  callback function, passed (module, playerName, playerGUID)
 - `guid`: [string]  GUID of the mob to get the target of
 - `timeToWait`: [number]  seconds to wait for the boss to change target until giving up, if nil the default time of 0.3s is used (_optional_)

---

### RegisterTargetEvents (func)

Register a set of events commonly used for raid marking functionality and pass the unit to a designated function.
 UPDATE_MOUSEOVER_UNIT, UNIT_TARGET, NAME_PLATE_UNIT_ADDED

**Parameters:**

 - `func`:  callback function, passed (event, unit)

---

### UnregisterTargetEvents ()

Unregister the events registered by `RegisterTargetEvents`.


---

# Misc utility functions

### NewTargetList ()

Get a table that colors player names based on class.  [DEPRECATED]


**Returns:**

 -  an empty table

---

### ColorName (player[, overwrite[, disableBarColors]])

Color a player name based on class.

**Parameters:**

 - `player`:  The player name, or a table containing a list of names
 - `overwrite`: [bool]  Ignore whatever the &quot;class color message&quot; feature is set to (_optional_)
 - `disableBarColors`: [bool]  Not for current use (_optional_)

**Returns:**

 -  colored player name, or table containing colored names

---

### RoundNumber (numberToRound, numDigits)

Round a number to specific digits

**Parameters:**

 - `numberToRound`: [number]  the original number you want to round
 - `numDigits`: [number]  How many digits you want to round the number to

**Returns:**

 -  rounded number

---

### DeleteFromTable (table, item)

Delete a specific item from a table.

**Parameters:**

 - `table`: [table]  The table to remove the item from
 - `item`:  The item to remove from the table

---

### TableToString (table, entries)

Concatenate all the entries from a table into a string separated with commas.

**Parameters:**

 - `table`: [table]  The table to concatenate
 - `entries`: [number]  The amount of entries in the table to concatenate

**Returns:**

 -  string

---

### GetMaxPlayers ()

Get the max player count of the current instance.


**Returns:**

 -  number

---

### Difficulty ()

Get the current instance difficulty.


**Returns:**

 -  difficulty id

---

### DifficultyName ()

Get the current instance difficulty name in English.


**Returns:**

 -  difficulty id

---

### LFR ()

Check if in a Looking for Raid instance.


**Returns:**

 -  boolean

---

### Story ()

Check if in a Follower, Quest, or Story instance.


**Returns:**

 -  boolean

---

### Normal ()

Check if in a Normal difficulty instance.


**Returns:**

 -  boolean

---

### Easy ()

Check if in a Looking for Raid or Normal difficulty instance.


**Returns:**

 -  boolean

---

### Heroic ()

Check if in a Heroic difficulty instance.


**Returns:**

 -  boolean

---

### Mythic ()

Check if in a Mythic or Mythic+ difficulty instance.


**Returns:**

 -  boolean

---

### MythicPlus ()

Check if in a Mythic+ difficulty instance.


**Returns:**

 -  boolean

---

### Retail ()

Check if the current game type is Retail.


**Returns:**

 -  boolean

---

### Classic ()

Check if the current game type is any form of Classic.


**Returns:**

 -  boolean

---

### Vanilla ()

Check if the current game type is Vanilla.


**Returns:**

 -  boolean

---

### TBC ()

Check if the current game type is Burning Crusade.


**Returns:**

 -  boolean

---

### Wrath ()

Check if the current game type is Wrath of the Lich King.


**Returns:**

 -  boolean

---

### Cataclysm ()

Check if the current game type is Cataclysm.


**Returns:**

 -  boolean

---

### MistsOfPandaria ()

Check if the current game type is Mists of Pandaria.


**Returns:**

 -  boolean

---

### GetSeason ()

Get the current season.


**Returns:**

 -  number

---

### Timerunning ()

Check if the player is Timerunning.


**Returns:**

 -  boolean

---

### MobId (GUID)

Extract a creature ID from a GUID.

**Parameters:**

 - `GUID`: [string]  The globally unique identifier of the creature

**Returns:**

 -  creature ID

---

### SpellName (spellIdOrSectionId)

Get a localized spell name from an id.  Positive ids for spells (C_Spell.GetSpellName) and negative ids for journal-based section entries (C_EncounterJournal.GetSectionInfo).

**Parameters:**

 - `spellIdOrSectionId`: [number]  The spell id or the journal-based section id (as a negative number)

**Returns:**

 -  spell name

---

### SpellTexture (spellIdOrSectionId)

Get a spell texture from an id.  Positive ids for spells (C_Spell.GetSpellTexture) and negative ids for journal-based section entries (C_EncounterJournal.GetSectionInfo).

**Parameters:**

 - `spellIdOrSectionId`: [number]  The spell id or the journal-based section id (as a negative number)

**Returns:**

 -  spell texture

---

### BossName (journalEncounterId)

Get a localized boss name from a journal-based encounter id.  (EJ_GetEncounterInfo)

**Parameters:**

 - `journalEncounterId`: [number]  The journal-based encounter id

**Returns:**

 -  localized boss name

---

### AchievementName (achievementId)

Get a localized achievement name from an id.

**Parameters:**

 - `achievementId`: [number]  The achievement id

**Returns:**

 -  localized achievement name

---

### Me (guid)

Check if a GUID is you.

**Parameters:**

 - `guid`: [string]  player GUID

**Returns:**

 -  boolean

---

### Ambiguate (name, context)

Returns a version of a character-realm string suitable for use in a given context.

**Parameters:**

 - `name`: [string]  character-realm for a character
 - `context`: [string]  the context the name will be used in, one of: &quot;all&quot;, &quot;guild&quot;, &quot;mail&quot;, &quot;none&quot;, or &quot;short&quot;

**Returns:**

 -  newName the character name with the server appended if appropriate

---

### UnitIsDeadOrGhost (unit)

Returns true if the unit is dead or in ghost form.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  boolean

---

### UnitIsPlayer (unit)

Returns true if the unit is a player.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  boolean

---

### UnitName (unit)

Get the full name of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  name name with the server appended if appropriate

---

### UnitSex (unit)

Get the sex of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  sex the sex of the unit

---

### UnitLevel (unit)

Returns the level of a unit or -1 for boss units or hostile units 10 levels above the player (Level ??).

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  level the level of the unit

---

### UnitGUID (unit)

Get the Globally Unique Identifier of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  guid guid of the unit

---

### UnitCastBarID (unit)

Get the castBarID of a unit&apos;s current spell cast.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  castBarID the castBarID of the unit&apos;s current cast, or nil

---

### UnitChannelBarID (unit)

Get the castBarID of a unit&apos;s current channeled spell.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  castBarID the castBarID of the unit&apos;s current channel, or nil

---

### GetUnitMinMaxRange (unit)

Get the minimum and maximum range of a unit

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  minRange the minimum range at which the unit is detected

 -  maxRange the maximum range at which the unit is detected

---

### UnitWithinRange (unit, range)

Check whether a hostile unit is within a specific range, check is performed based on specific item ranges.
 Available Ranges: 5, 10, 15, 20, 25, 30, 35, 40, 45, 50 (WoD+), 55 (Mists+), 60 (TBC+)
 Available Ranges: 70 (WotlK+), 75 (Shadowlands+), 80 (TBC+), 90 (Legion+), 100

**Parameters:**

 - `unit`: [string]  unit token or name
 - `range`: [number]  the range to check

**Returns:**

 -  boolean

---

### UnitIsInteractable (unit)

Check if a unit is interactable

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  boolean

---

### GetHealth (unit)

Get the health percentage of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name

**Returns:**

 -  hp health of the unit as a percentage between 0 and 100

---

### GetPlayerAura (spellId[, unit])

Get the aura info of the player using a spell ID.

**Parameters:**

 - `spellId`: [number]  the spell ID of the aura
 - `unit`: [string]  unit token or name, if nil checks the player (_optional_)

**Returns:**

 -  table the table full of aura info, or nil if not found

---

### GetUnitAura (unit, spellId)

Get the aura info of a specific unit using a spell ID.

**Parameters:**

 - `unit`: [string]  unit token or name
 - `spellId`: [number]  the spell ID of the aura

**Returns:**

 -  table the table full of aura info, or nil if not found

---

### UnitBuff (unit, spell)

Get the buff info of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name
 - `spell`: [number]  the spell ID of the buff to scan for

**Returns:**

 -  args

---

### UnitDebuff (unit, spell)

Get the debuff info of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name
 - `spell`: [number]  the spell ID of the debuff to scan for

**Returns:**

 -  args

---

### Solo ()

Check if you&apos;re the only person inside an instance, despite being in a group or not.


**Returns:**

 -  boolean

---

### RegisterWhisperEmoteComms (func)

Register a wrapper around the CHAT_MSG_ADDON event that listens to Transcriptor comms sent by the core on every RAID_BOSS_WHISPER.

**Parameters:**

 - `func`:  callback function, passed (msg, player)

---

# Gossip API

### GetGossipOptions ()

Request the gossip options of the selected NPC


**Returns:**

 -  table A table with all the same data as would be returned by C_GossipInfo.GetOptions()

---

### SelectGossipOption (optionNumber[, skipConfirmDialogBox])

Select a specific NPC gossip option

**Parameters:**

 - `optionNumber`: [number]  The number of the specific option to be selected
 - `skipConfirmDialogBox`: [bool]  If the pop up confirmation dialog box should be skipped (_optional_)

---

### GetGossipID (id)

Request the gossip options of a specific gossip ID

**Parameters:**

 - `id`

**Returns:**

 -  table A table result for the specific gossip ID, or nil if not found

---

# Player Choice API

### SelectPlayerChoiceButton (choiceInfo, choiceNumber, buttonNumber)

Select a specific player choice button

**Parameters:**

 - `choiceInfo`:  The table provided by :GetPlayerChoiceOptions()
 - `choiceNumber`: [number]  The number of the specific choice you want
 - `buttonNumber`: [number]  Which specific button (within the choice you want) should be selected

---

### GetPlayerChoiceSpellID (choiceInfo, choiceNumber)

Get the spell ID of a specific choice

**Parameters:**

 - `choiceInfo`:  The table provided by :GetPlayerChoiceOptions()
 - `choiceNumber`: [number]  The number of the specific choice you want

**Returns:**

 -  number The spell ID of the choice

---

### GetPlayerChoiceCount (choiceInfo)

Get the current count of player choices

**Parameters:**

 - `choiceInfo`:  The table provided by :GetPlayerChoiceOptions()

**Returns:**

 -  number The amount of choices that are available to the user

---

### GetPlayerChoiceButtonCount (choiceInfo, choiceNumber)

Get the current amount of buttons a specific choice has available

**Parameters:**

 - `choiceInfo`:  The table provided by :GetPlayerChoiceOptions()
 - `choiceNumber`: [number]  The number of the specific choice you want

**Returns:**

 -  number The amount of clickable buttons this specific choice has

---

# Group checking

### IterateGroup ([noInstanceFilter])

Iterate over your group.
 Automatically uses &quot;party&quot; or &quot;raid&quot; tokens depending on your group type.

**Parameters:**

 - `noInstanceFilter`: [bool]  If true then all group units are returned even if they are not in your instance (_optional_)

**Returns:**

 -  iterator

---

### GetTargetList ()

Get a list of targetable unit tokens and the active count to scan.


**Returns:**

 -  indexed table of unit tokens

 -  number count of active tokens in the list

---

### GetGroupTargetList ()

Get a list of group member target unit tokens and the active count to scan.


**Returns:**

 -  indexed table of unit tokens

 -  number count of active tokens in the list

---

### GetGroupUnitTarget (unit)

Get the target unit token for a group member unit token (raid1-raid40, party1-party4).

**Parameters:**

 - `unit`: [string]  group unit token

**Returns:**

 -  string target unit token, or nil if unit is not a group member token

---

# Role checking

### UpdateRolePositions ()

Ask LibSpecialization to update the role positions of everyone in your group.


---

### Melee ([playerName="playerName"])

Check if your talent tree role is MELEE.

**Parameters:**

 - `playerName`: [string]  check if another player is MELEE. (*default*: "playerName")

**Returns:**

 -  boolean

---

### Ranged ([playerName="playerName"])

Check if your talent tree role is RANGED.

**Parameters:**

 - `playerName`: [string]  check if another player is RANGED. (*default*: "playerName")

**Returns:**

 -  boolean

---

### Tanking (targetUnit[, sourceUnit="player"])

Check if you are tanking a specific NPC unit.

**Parameters:**

 - `targetUnit`: [string]  the unit token of the NPC you wish to check
 - `sourceUnit`: [string]  If a player unit is specified, this unit will be checked to see if they are tanking, otherwise use nil to check yourself (*default*: "player")

**Returns:**

 -  boolean

---

### TopThreat (targetUnit[, sourceUnit="player"])

Check if you have the highest threat on a specific NPC unit.

**Parameters:**

 - `targetUnit`: [string]  the unit token of the NPC you wish to check
 - `sourceUnit`: [string]  the specific unit you want to check the threat level of, otherwise use nil to check yourself (*default*: "player")

**Returns:**

 -  boolean

---

### ThreatTarget (sourceUnit[, targetUnit])

Check if a player is the current threat target of a specific NPC, or any available NPC.

**Parameters:**

 - `sourceUnit`: [string]  the unit token of the player you want the threat target status of
 - `targetUnit`: [string]  the unit token of the specific NPC you want to check against, otherwise use nil to check all available NPCs (_optional_)

**Returns:**

 -  boolean

---

### Tank ([playerName[, unitToken]])

Check if your talent tree role is TANK.

**Parameters:**

 - `playerName`: [string]  check if the chosen role of a specific player is set to TANK according to LibSpecialization data (_optional_)
 - `unitToken`: [string]  check if the chosen role of a specific unit token is set to TANK according to Blizz MAINTANK frames or custom role selection (_optional_)

**Returns:**

 -  boolean

---

### Healer ([playerName[, unitToken]])

Check if your talent tree role is HEALER.

**Parameters:**

 - `playerName`: [string]  check if the chosen role of a specific player is set to HEALER according to LibSpecialization data (_optional_)
 - `unitToken`: [string]  check if the chosen role of a specific unit token is set to HEALER according to Blizz custom role selection (_optional_)

**Returns:**

 -  boolean

---

### Damager ([playerName[, unitToken]])

Check if your talent tree role is DAMAGER.

**Parameters:**

 - `playerName`: [string]  check if the chosen role of a specific player is set to DAMAGER according to LibSpecialization data (_optional_)
 - `unitToken`: [string]  check if the chosen role of a specific unit token is set to DAMAGER according to Blizz custom role selection (_optional_)

**Returns:**

 -  boolean

---

### Dispeller (dispelType[, isOffensive[, key]])

Check if you can dispel.

**Parameters:**

 - `dispelType`: [string]  dispel type (magic, enrage, disease, poison, curse, movement)
 - `isOffensive`: [bool]  true if dispelling a buff from an enemy (magic), nil if dispelling a friendly (_optional_)
 - `key`:  module option key to check (_optional_)

**Returns:**

 -  boolean

---

### Interrupter ([guid])

Check if you can interrupt.

**Parameters:**

 - `guid`: [string]  if not nil, will only return true if the GUID matches your target or focus. (_optional_)

**Returns:**

 -  boolean, if the unit can interrupt

 -  boolean, if the interrupt is off cooldown and ready to use

---

### Hostile (flags)

Check if the unit is hostile.

**Parameters:**

 - `flags`: [string]  unit bit flags

**Returns:**

 -  boolean if the unit is hostile

---

### Friendly (flags)

Check if the unit is friendly.

**Parameters:**

 - `flags`: [string]  unit bit flags

**Returns:**

 -  boolean if the unit is friendly

---

### Player (flags)

Check if the unit is a player.

**Parameters:**

 - `flags`: [string]  unit bit flags

**Returns:**

 -  boolean if the unit is a player

---

# Option flag check

### CheckOption (key, flag)

Check if an option has a flag set.

**Parameters:**

 - `key`:  the option key
 - `flag`: [string]  the option flag

**Returns:**

 -  boolean

---

### CanPassRoleRestrictions (key)

Check if the player passes the role restrictions for this option key.

**Parameters:**

 - `key`:  the option key

**Returns:**

 -  boolean

---

### CheckFlag (key, flag)

Check if an option key has a specific flag set.

**Parameters:**

 - `key`:  the option key
 - `flag`: [string]  the option flag to check

**Returns:**

 -  boolean

---

# AltPower

### OpenAltPower (key, title[, sorting[, sync]])

Open the &quot;Alternate Power&quot; display.

**Parameters:**

 - `key`:  the option key to check
 - `title`:  the title of the window, either a spell id or string
 - `sorting`: [string]  &quot;ZA&quot; for descending sort, &quot;AZ&quot; or nil for ascending sort (_optional_)
 - `sync`: [bool]  if true, queries values from other players (for use if phasing prevents reliable updates) (_optional_)

---

### CloseAltPower ([key])

Close the &quot;Alternate Power&quot; display.

**Parameters:**

 - `key`:  the option key to check (&quot;altpower&quot; if nil) (_optional_)

---

# InfoBox

### SetInfo (key, line, text[, r[, g[, b]]])

Update a specific line on the &quot;Info Box&quot; display.

**Parameters:**

 - `key`:  the option key to check
 - `line`: [number]  the line to update
 - `text`: [string]  the new text to show
 - `r`: [number]  red part of rgb, 0-1 (_optional_)
 - `g`: [number]  green part of rgb, 0-1 (_optional_)
 - `b`: [number]  blue part of rgb, 0-1 (_optional_)

---

### SetInfoByTable (key, tbl[, tableEntries[, lineStart[, reverseOrder]]])

Set the &quot;Info Box&quot; display to show a list of players and their assigned values in ascending order.

**Parameters:**

 - `key`:  the option key to check
 - `tbl`: [table]  a table in the format of {player = number}
 - `tableEntries`: [number]  how many table entries should be displayed (_optional_)
 - `lineStart`: [number]  what specific line to start displaying names at (_optional_)
 - `reverseOrder`: [bool]  Set as true to sort in reverse (0 before 1) (_optional_)

---

### SetInfoBarsByTable (key, tbl, reverseOrder)

Set the &quot;Info Box&quot; display to show a list of players and their assigned values in ascending order with bars counting down a specified duration.

**Parameters:**

 - `key`:  the option key to check
 - `tbl`: [table]  a table in the format of {player = {amount, barDuration, startAt}}
 - `reverseOrder`: [bool]  Set as true to sort in reverse (0 before 1, then by lowest time to expire)

---

### SetInfoTitle (key, title)

Update the title of an already open &quot;Info Box&quot;.

**Parameters:**

 - `key`:  the option key to check
 - `title`: [string]  the title of the window

---

### SetInfoBar (key, line, percentage[, r[, g[, b[, a]]]])

Show a background bar in an already open &quot;Info Box&quot;.

**Parameters:**

 - `key`:  the option key to check
 - `line`: [number]  the line to update
 - `percentage`: [number]  width of the bar between 0 and 1
 - `r`: [number]  red part of rgb, 0-1 (_optional_)
 - `g`: [number]  green part of rgb, 0-1 (_optional_)
 - `b`: [number]  blue part of rgb, 0-1 (_optional_)
 - `a`: [number]  alpha, 0-1 (_optional_)

---

### SetInfoTimerBar (key, line[, textLine], startTime, duration[, r[, g[, b[, a]]]])

Start a timer bar in an already open &quot;Info Box&quot;.

**Parameters:**

 - `key`:  the option key to check
 - `line`: [number]  the line to place the bar on
 - `textLine`: [number]  which line the text depicting the time remaining shows on (_optional_)
 - `startTime`: [number]  the time the bar should start e.g. GetTime() if it should start now
 - `duration`: [number]  the duration of the bar
 - `r`: [number]  red part of rgb, 0-1 (_optional_)
 - `g`: [number]  green part of rgb, 0-1 (_optional_)
 - `b`: [number]  blue part of rgb, 0-1 (_optional_)
 - `a`: [number]  alpha, 0-1 (_optional_)

---

### OpenInfo (key, title[, lines])

Open the &quot;Info Box&quot; display.

**Parameters:**

 - `key`:  the option key to check
 - `title`: [string]  the title of the window
 - `lines`: [number]  the number of lines to show (_optional_)

---

### CloseInfo (key)

Close the &quot;Info Box&quot; display.

**Parameters:**

 - `key`:  the option key to check

---

### StartInfoUpdater (key, interval, func)

Repeatedly invoke a callback while the &quot;Info Box&quot; is open.
 Automatically canceled on CloseInfo or module Disable.

**Parameters:**

 - `key`:  the option key to check
 - `interval`: [number]  delay in seconds between updates
 - `func`:  callback function invoked with (self) on each interval

---

### StopInfoUpdater ()

Stop the currently running &quot;Info Box&quot; updater, if any.


---

# Proximity

### OpenProximity (key, range[, player[, isReverse]])

Open the proximity display.

**Parameters:**

 - `key`:  the option key to check
 - `range`: [number]  the distance to check
 - `player`:  the player name for a target proximity or a table containing multiple players (_optional_)
 - `isReverse`: [bool]  if true, reverse the logic to warn if not within range (_optional_)

---

### CloseProximity ([key])

Close the proximity display.

**Parameters:**

 - `key`:  the option key to check (&quot;proximity&quot; if nil) (_optional_)

---

# Messages

### CancelDelayedMessage (text)

Cancel a delayed message.

**Parameters:**

 - `text`: [string]  the text of the message to cancel

---

### DelayedMessage (key, delay, color[, text[, icon[, sound]]])

Schedule a delayed message.
 The messages are keyed by their text, so scheduling the same message will
 overwrite the previous message&apos;s delay.

**Parameters:**

 - `key`:  the option key
 - `delay`: [number]  the delay in seconds
 - `color`: [string]  the message color category
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name) (_optional_)
 - `sound`: [string]  the message sound (_optional_)

---

### MessageOld (key, color[, sound[, text[, icon]]])

Display a colored message.  [DEPRECATED]

**Parameters:**

 - `key`:  the option key
 - `color`: [string]  the message color category
 - `sound`: [string]  the message sound (_optional_)
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name) (_optional_)

---

### Message (key, color[, text[, icon[, disableEmphasize[, customDisplayTime]]]])

Display a colored message.

**Parameters:**

 - `key`:  the option key
 - `color`: [string]  the message color category
 - `text`:  the message text (string) or fetch a spell name from a spellID (number) (if nil, key is assumed to be a spellID and is used instead) (_optional_)
 - `icon`:  the message icon as a texture name (string) or as a spell ID to fetch its texture (number) or use false (bool) to disable the icon (_optional_)
 - `disableEmphasize`: [bool]  if true then this message can never emphasize regardless of user settings (_optional_)
 - `customDisplayTime`: [number]  overwrite the user display time (the time the message stays on screen) with a defined one (_optional_)

---

### PersonalMessage (key[, localeString[, text[, icon]]])

Display a personal message in blue.

**Parameters:**

 - `key`:  the option key
 - `localeString`:  if nil then the &quot;%s on YOU&quot; string will be used, if false then the text field will be printed directly, otherwise the common locale will be referenced via CL[localeString] (_optional_)
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name) (_optional_)

---

### StackMessageOld (key, player, stack, color[, sound[, text[, icon]]])

Display a buff/debuff stack warning message.  [DEPRECATED]

**Parameters:**

 - `key`:  the option key
 - `player`: [string]  the player to display
 - `stack`: [number]  the stack count
 - `color`: [string]  the message color category
 - `sound`: [string]  the message sound (_optional_)
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name) (_optional_)

---

### StackMessage (key, color, player, stack, noEmphUntil[, text[, icon]])

Display a buff/debuff stack warning message.

**Parameters:**

 - `key`:  the option key
 - `color`: [string]  the message color category
 - `player`: [string]  the player to display
 - `stack`: [number]  the stack count
 - `noEmphUntil`: [number]  prevent the emphasize function taking effect until this amount of stacks has been reached
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name) (_optional_)

---

### TargetMessageOld (key, player, color[, sound[, text[, icon[, alwaysPlaySound]]]])

Display a target message.  [DEPRECATED]

**Parameters:**

 - `key`:  the option key
 - `player`: [string]  the player to display
 - `color`: [string]  the message color category
 - `sound`: [string]  the message sound (_optional_)
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name) (_optional_)
 - `alwaysPlaySound`: [bool]  if true, play the sound even if player is not you (_optional_)

---

### TargetsMessageOld (key, color, playerTable, playerCount[, text[, icon[, customTime[, markers]]]])

Display a target message of multiple players using a table.  [DEPRECATED]

**Parameters:**

 - `key`:  the option key
 - `color`: [string]  the message color category
 - `playerTable`:  a table containing the list of players
 - `playerCount`: [number]  the max amount of players you expect to be included, message will instantly print when this max is reached
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name, key is used if nil) (_optional_)
 - `customTime`: [number]  how long to wait to reach the max players in the table. If the max is not reached, it will print after this value (0.3s is used if nil) (_optional_)
 - `markers`:  a table containing the markers that should be attached next to the player names e.g. {1, 2, 3} (_optional_)

---

### TargetsMessage (key, color, playerTable, playerCount[, text[, icon[, customTime]]])

Display a target message of multiple players using a table.

**Parameters:**

 - `key`:  the option key
 - `color`: [string]  the message color category
 - `playerTable`:  a table containing the list of players
 - `playerCount`: [number]  the max amount of players you expect to be included, message will instantly print when this max is reached
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name, key is used if nil) (_optional_)
 - `customTime`: [number]  how long to wait to reach the max players in the table. If the max is not reached, it will print after this value (0.3s is used if nil) (_optional_)

---

### TargetMessage (key, color, player[, text[, icon]])

Display a target message of a single player.

**Parameters:**

 - `key`:  the option key
 - `color`: [string]  the message color category
 - `player`: [string]  the player name
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name, key is used if nil) (_optional_)

---

### StopBlizzMessages (duration)

Temporarily prevent any Blizzard boss messages from showing for the specified duration

**Parameters:**

 - `duration`: [number]  the duration the block should last

---

### TargetMessageFromBlizzMessage (key, duration, color[, text[, icon]])

Temporarily replace the next Blizzard boss message with a TargetMessage

**Parameters:**

 - `key`:  the option key
 - `duration`: [number]  the duration the block should last
 - `color`: [string]  the message color category
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name, key is used if nil) (_optional_)

---

### SecretTargetMessage (key, color, info[, text[, icon]])

Similar to TargetMessage but expects the player name to be a secret

**Parameters:**

 - `key`:  the option key
 - `color`: [string]  the message color category
 - `info`:  this is the table containing the player data, the one provided by the ENCOUNTER_WARNING event, or a unit to fetch its spell target from
 - `text`:  the message text (if nil, key is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name, key is used if nil) (_optional_)

---

### PersonalMessageFromBlizzMessage (key, duration[, localeString[, text[, icon[, mustDefineTarget[, callbackIfOnMe]]]]])

Temporarily replace the next Blizzard boss message with a personal message in blue

**Parameters:**

 - `key`:  the option key
 - `duration`: [number]  the duration the block should last
 - `localeString`:  if nil then the &quot;%s on YOU&quot; string will be used, if false then the text field will be printed directly, otherwise the common locale will be referenced via CL[localeString] (_optional_)
 - `text`:  the message text (if nil, key is used, if true, the raw Blizzard message is used) (_optional_)
 - `icon`:  the message icon (spell id or texture name or true to use the Blizzard provided icon) (_optional_)
 - `mustDefineTarget`: [bool]  if true, a message will only be shown if Blizzard defines a player target in the boss message (_optional_)
 - `callbackIfOnMe`:  an optional function to run (_optional_)

---

### SecretMessage (key, color, spellId[, unit])

Show a message for a secret spellId.

**Parameters:**

 - `key`:  the option key
 - `color`: [string]  the message color category
 - `spellId`: [number]  the secret spellId from which the icon and text are derived
 - `unit`:  the casting unit, used to add its target to the message (_optional_)

---

### BlockBossEmotes ()

Prevent any middle-screen boss emotes from showing.
 Only allowed for trash or world modules, normal modules do this automatically.
 If your module doesn&apos;t disable, you will need to manually allow them again.


---

### AllowBossEmotes ()

Allow middle-screen boss emotes to show, use after blocking them.
 This will be called automatically on module disable, so you don&apos;t need to call this unless your module doesn&apos;t disable itself.


---

# Bars

### Bar (key, length[, text[, icon[, eventId]]])

Display a bar.

**Parameters:**

 - `key`:  the option key
 - `length`:  the bar duration in seconds, or a table containing {remaining duration, max duration, max queue duration}
 - `text`:  the bar text (if nil, key is used) (_optional_)
 - `icon`:  the bar icon (spell id or texture name) (_optional_)
 - `eventId`:  the timeline event ID (Retail only) (_optional_)

---

### CDBar (key, length[, text[, icon[, eventId]]])

Display a cooldown bar.
 Indicates an unreliable duration by prefixing the time with &quot;~&quot;

**Parameters:**

 - `key`:  the option key
 - `length`:  the bar duration in seconds, or a table containing {current duration, max duration, max queue duration}
 - `text`:  the bar text (if nil, key is used) (_optional_)
 - `icon`:  the bar icon (spell id or texture name) (_optional_)
 - `eventId`:  the timeline event ID (Retail only) (_optional_)

---

### TargetBar (key, length, player[, text[, icon]])

Display a target bar.

**Parameters:**

 - `key`:  the option key
 - `length`:  the bar duration in seconds, or a table containing {current duration, max duration}
 - `player`: [string]  the player name to show on the bar
 - `text`:  the bar text (if nil, key is used) (_optional_)
 - `icon`:  the bar icon (spell id or texture name) (_optional_)

---

### CastBar (key, length[, text[, icon[, eventId]]])

Display a cast bar.

**Parameters:**

 - `key`:  the option key
 - `length`:  the bar duration in seconds, or a table containing {current duration, max duration}
 - `text`:  the bar text (if nil, key is used) (_optional_)
 - `icon`:  the bar icon (spell id or texture name) (_optional_)
 - `eventId`:  the timeline event ID (Retail only) (_optional_)

---

### StopBar (text[, player])

Stop a bar.

**Parameters:**

 - `text`:  the bar text, or a spellId which is converted into the spell name and used
 - `player`: [string]  the player name if stopping a target bar (_optional_)

---

### StopCastBar (textOrKey[, renamePosition])

Stop a cast bar.

**Parameters:**

 - `textOrKey`:  the bar text, a spellId which is converted into the spell name, or the option key when using renamePosition
 - `renamePosition`: [number]  the rename position to look up via GetRename (_optional_)

---

### PauseBar (key[, text])

Pause a bar.

**Parameters:**

 - `key`:  the option key
 - `text`:  the bar text (_optional_)

---

### ResumeBar (key[, text])

Resume a paused bar.

**Parameters:**

 - `key`:  the option key
 - `text`:  the bar text (_optional_)

---

### BarTimeLeft (text)

Get the time left for a running bar.

**Parameters:**

 - `text`:  the bar text

**Returns:**

 -  the remaining duration in seconds or 0

---

# Nameplates

### Nameplate (key, seconds, guid[, customIconOrText])

Start showing a nameplate icon.

**Parameters:**

 - `key`:  the option key
 - `seconds`: [number]  the duration in seconds
 - `guid`: [string]  Anchor to a unit&apos;s nameplate by GUID
 - `customIconOrText`:  a custom icon (File ID as a number) or text to show text instead (_optional_)

---

### StopNameplate (key, guid[, text])

Stop showing a nameplate icon.

**Parameters:**

 - `key`:  the option key
 - `guid`: [string]  nameplate unit&apos;s guid
 - `text`: [string]  the specific text to clear, if clearing text instead of an icon (_optional_)

---

### ClearNameplate (guid)

Clear everything on a nameplate.

**Parameters:**

 - `guid`: [string]  nameplate unit&apos;s guid

---

### ShowPlates ()

[DEPRECATED] Toggle showing hostile nameplates to the enabled state.


---

### HidePlates ()

[DEPRECATED] Toggle showing hostile nameplates to the disabled state.


---

### AddPlateIcon (spellId, guid[, duration[, desaturate]])

[DEPRECATED] Add icon to hostile nameplate.

**Parameters:**

 - `spellId`: [number]  the associated spell id
 - `guid`: [string]  the hostile unit guid
 - `duration`: [number]  the duration of the aura (_optional_)
 - `desaturate`: [bool]  true if the texture should be desaturated (_optional_)

---

### RemovePlateIcon (spellId, guid)

[DEPRECATED] Remove icon from hostile nameplate.

**Parameters:**

 - `spellId`: [number]  the associated spell id, passing nil removes all icons
 - `guid`: [string]  the hostile unit guid

---

# Icons

### PrimaryIcon (key[, player])

Set the primary (skull by default) raid target icon.  No icon will be set if the player already has one on them.

**Parameters:**

 - `key`:  the option key
 - `player`: [string]  the player to mark (if nil, the icon is removed) (_optional_)

---

### SecondaryIcon (key[, player])

Set the secondary (cross by default) raid target icon.  No icon will be set if the player already has one on them.

**Parameters:**

 - `key`:  the option key
 - `player`: [string]  the player to mark (if nil, the icon is removed) (_optional_)

---

### CustomIcon (key, unit[, icon])

Directly set any raid target icon on a unit based on a custom option key.

**Parameters:**

 - `key`:  the option key
 - `unit`: [string]  the unit (player/npc) to mark
 - `icon`: [number]  the icon to mark the player with, numbering from 1-8 (if nil, the icon is removed) (_optional_)

---

### GetIcon (unitOrFlags)

Get the raid target icon currently set on a unit based on a unit token (string) or combat log flags (number).

**Parameters:**

 - `unitOrFlags`:  unit token or combat log flags

**Returns:**

 -  number The number based on the icon ranging from 1-8 (nil if no icon is set)

---

### GetIconTexture (position)

Get the raid target icon texture from a number ranging from 1-8

**Parameters:**

 - `position`: [number]  The number from 1-8

**Returns:**

 -  string A texture you can embed into a string

---

# Chat

### Say (key, msg[, directPrint[, englishText]])

Send a message in SAY.  Generally used for abilities where you need to spread out or run away.

**Parameters:**

 - `key`:  the option key
 - `msg`:  the message to say (if nil, key is used)
 - `directPrint`: [bool]  if true, skip formatting the message and print the string directly to chat. (_optional_)
 - `englishText`: [string]  The text string to replace the message with if the user has enabled the option to only print messages in English (_optional_)

---

### Yell (key, msg[, directPrint[, englishText]])

Send a message in YELL.  Generally used for abilities where you need to group up.

**Parameters:**

 - `key`:  the option key
 - `msg`:  the message to yell (if nil, key is used)
 - `directPrint`: [bool]  if true, skip formatting the message and print the string directly to chat. (_optional_)
 - `englishText`: [string]  The text string to replace the message with if the user has enabled the option to only print messages in English (_optional_)

---

### CancelSayCountdown (key)

Cancel a countdown using say messages.

**Parameters:**

 - `key`:  the option key

---

### CancelYellCountdown (key)

Cancel a countdown using yell messages.

**Parameters:**

 - `key`:  the option key

---

### SayCountdown (key, seconds[, textOrIcon[, startAt[, englishText]]])

Start a countdown using say messages.  Generally used for abilities where you need to spread out or run away.

**Parameters:**

 - `key`:  the option key
 - `seconds`: [number]  the amount of time in seconds until the countdown expires
 - `textOrIcon`:  Attach additional text to the countdown if passed a text string, attach a raid icon if passed a number [1-8] (_optional_)
 - `startAt`: [number]  When to start sending messages in say, default value is at 3 seconds remaining (_optional_)
 - `englishText`: [string]  The text string to replace the message with if the user has enabled the option to only print messages in English (_optional_)

---

### YellCountdown (key, seconds[, textOrIcon[, startAt[, englishText]]])

Start a countdown using yell messages.  Generally used for abilities where you need to group up.

**Parameters:**

 - `key`:  the option key
 - `seconds`: [number]  the amount of time in seconds until the countdown expires
 - `textOrIcon`:  Attach additional text to the countdown if passed a text string, attach a raid icon if passed a number [1-8] (_optional_)
 - `startAt`: [number]  When to start sending messages in yell, default value is at 3 seconds remaining (_optional_)
 - `englishText`: [string]  The text string to replace the message with if the user has enabled the option to only print messages in English (_optional_)

---

# Misc

### IsSecret (value)

Check if a value is flagged as being a secret

**Parameters:**

 - `value`:  the value to check

---

### SimpleTimer (func, delay)

Trigger a function after a specific delay

**Parameters:**

 - `func`:  callback function to trigger after the delay
 - `delay`: [number]  how long to wait until triggering the function

---

### ScheduleCallback (key, delay, func)

Schedule or replace a keyed callback after a delay.

**Parameters:**

 - `key`:  numeric ID or string name
 - `delay`: [number]  how long to wait in seconds until triggering the function
 - `func`:  callback function to trigger after the delay

---

### ScheduleCallbackAt (key, timestamp, func)

Schedule or replace a keyed callback at a specific GetTime() timestamp.

**Parameters:**

 - `key`:  numeric ID or string name
 - `timestamp`: [number]  the GetTime() value at which to trigger the function
 - `func`:  callback function to trigger at the timestamp

---

### CancelCallback (key)

Cancel a callback scheduled with ScheduleCallback or ScheduleCallbackAt.

**Parameters:**

 - `key`:  numeric ID or string name

---

### HasCallback (key)

Check whether a keyed callback is currently scheduled.

**Parameters:**

 - `key`:  numeric ID or string name

**Returns:**

 -  boolean

---

### GetCallbackRemainingTime (key)

Get the remaining time for a scheduled keyed callback.

**Parameters:**

 - `key`:  numeric ID or string name

**Returns:**

 -  number

---

### Flash (key[, icon])

Flash the screen edges.

**Parameters:**

 - `key`:  the option key
 - `icon`:  the icon to pulse if PULSE is set (if nil, key is used) (_optional_)

---

### PlaySound (key, sound[, voice[, player]])

Play a sound.

**Parameters:**

 - `key`:  the option key
 - `sound`: [string]  the sound to play
 - `voice`: [string]  command to play when using a voice pack (_optional_)
 - `player`:  either a string or a table of players to prevent playing a sound if ME_ONLY is enabled (_optional_)

---

### PlayVictorySound ()

Request to play the victory sound.


---

### PlaySoundFile (sound[, channel])

Play a sound file.

**Parameters:**

 - `sound`:  Either a FileID (number), or the path to a sound file (string)
 - `channel`: [string]  the channel the sound should play on, defaults to &quot;Master&quot; (_optional_)

---

### Sync (msg[, extra[, noResend]])

Send an addon sync to other players.

**Parameters:**

 - `msg`:  the sync message/prefix
 - `extra`:  other optional value you want to send (_optional_)
 - `noResend`: [bool]  if true, no re-send will be attempted if the message fails to send (_optional_)

**Usage:**

```lua
self:Sync("abilityPrefix", data)

```

```lua
self:Sync("ability")

```

---

### AbbreviateNumber (amount)

Return a string as a formatted abbreviated number.

**Parameters:**

 - `amount`: [number]  the number you wish to abbreviate

**Returns:**

 -  string the formatted string e.g. 10M or 10K

---

### IsUnitBlockedFromWipeHealthCheck (creatureID)

Check if this unit should not be shown in the wipe health check.

**Parameters:**

 - `creatureID`: [number]  the creature ID to check

**Returns:**

 -  boolean

---

### SetBlockedUnitsForWipeHealthCheck (listOfUnits)

Assign a list of units that should never show in the wipe health check.

**Parameters:**

 - `listOfUnits`:  the table storing the list of units via creature IDs e.g. {[12345] = true}

---

### Berserk (seconds[, noMessages[, customBoss[, customBerserk[, customFinalMessage[, customBarText]]]]])

Start a &quot;berserk&quot; bar, and optionally also show an engage message, and multiple reminder messages.

**Parameters:**

 - `seconds`: [number]  the time before the boss enrages/berserks
 - `noMessages`:  if any value, don&apos;t display an engage message. If set to 0, don&apos;t display any messages (_optional_)
 - `customBoss`: [string]  set a custom boss name (_optional_)
 - `customBerserk`: [string]  set a custom berserk name (and icon if a spell id), defaults to &quot;Berserk&quot; (_optional_)
 - `customFinalMessage`: [string]  set a custom message to display when the berserk timer finishes (_optional_)
 - `customBarText`: [string]  set a custom text to display on the Berserk bar (_optional_)

---

### StopBerserk (barText[, customBoss[, customFinalMessage]])

Stop a &quot;berserk&quot; bar, and any related messages.

**Parameters:**

 - `barText`: [string]  The text the bar is using
 - `customBoss`: [string]  the text that was set as a custom boss name (_optional_)
 - `customFinalMessage`: [string]  the text that was set for the final message (_optional_)

---

