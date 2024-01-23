##

### RegisterEnableMob (...)

Register the module to enable on mob id.

### IsEnableMob (mobId)

Check if a specific mob id would enable this module.

### GetOption (key)

Check if a module option is enabled.
 This is a wrapper around the self.db.profile[key] table.

### IsEnabled ()

Module enabled check.
 A module is either enabled or disabled.

### IsEngaged ()

Module engaged check.
 A module is either engaged in combat or not.

### GetStage ()

Check what stage of the encounter the module is set to.

### SetStage (stage)

Set a module to a specific stage of the encounter

### Debug (...)

Create a log entry in the Transcriptor addon if it is running

### Error (message)

Show an error after the encounter has ended

### SetEncounterID (encounterId)

Set the encounter id for this module.  (As used by events ENCOUNTER_START, ENCOUNTER_END & BOSS_KILL)
 If this is set, no engage or wipe checking is required. The module will use this id and all engage/wipe checking will be handled automatically.

### GetEncounterID ()

Get the encounter id used for this module.  (As used by events ENCOUNTER_START, ENCOUNTER_END & BOSS_KILL)

### GetJournalID ()

Get the journal id used for this module.  (As used by the dungeon journal)

### SetRespawnTime (seconds)

Set the time in seconds before the boss respawns after a wipe.
 Used by the `Respawn` plugin to show a bar for the respawn time.

### GetRespawnTime ()

Get the time in seconds before the boss respawns after a wipe.

### worldBoss

The NPC/mob id of the world boss.
 Used to specify that a module is for a world boss, not an instance boss.

### otherMenu

The map id the boss should be listed under in the configuration menu, generally used for world bosses.

### SetAllowWin (bool)

Allow a module to activate the "win" functionality of BigWigs.
 When a boss is defeated, this boolean will allow a module to "win" even if it doesn't have a valid journal ID.

##

### GetLocale ()

Get the current localization strings.

### AddMarkerOption (state, markType, icon, id, ...)

Create a custom marking option

##

### Emote (func, ...)

[DEPRECATED] Register a callback for CHAT_MSG_RAID_BOSS_EMOTE that matches text.

### BossYell (func, ...)

[DEPRECATED] Register a callback for CHAT_MSG_MONSTER_YELL that matches text.

### Log (event, func, ...)

Register a callback for COMBAT_LOG_EVENT.

### RemoveLog (event, ...)

Remove a callback for COMBAT_LOG_EVENT.

### Death (func, ...)

Register a callback for UNIT_DIED.

##

### RegisterUnitEvent (event, func, ...)

Register a callback for a UNIT_* event for the specified units.

### UnregisterUnitEvent (event, ...)

Unregister a callback for unit bound events.

##

### RegisterWidgetEvent (id, func[, allUpdates])

Register a callback for a widget event for the specified widget id.

### UnregisterWidgetEvent (id)

Unregister a callback for widget events.

##

### UnitTokenFromGUID (guid)

Fetches a unit id by scanning available targets.

### GetUnitIdByGUID (id)

Fetches a unit id by scanning available targets.
 Scans through available targets such as bosses, nameplates and player targets
 in an attempt to find a valid unit id to return.

### GetBossId (id)

Fetches a unit id by scanning boss units 1 to 5 only.

### GetUnitTarget (func, tankCheckExpiry, guid)

Register a callback to get the first non-tank target of a mob.
 Looks for the unit as defined by the GUID and then returns the target of that unit.
 If the target is a tank, it will keep looking until the designated time has elapsed.

### CheckForEngage ()

Start a repeating timer checking if your group is in combat with a boss.

### CheckForWipe ([first])

Start a repeating timer checking if your group has left combat with a boss.

### GetBossTarget (func, tankCheckExpiry, guid)

Register a callback to get the first non-tank target of a boss (boss1 - boss5).
 Looks for the boss as defined by the GUID and then returns the target of that boss.
 If the target is a tank, it will keep looking until the designated time has elapsed.

### GetNextBossTarget (func, guid[, timeToWait])

Register a callback to get the next target a boss swaps to (boss1 - boss5).
 Looks for the boss as defined by the GUID and then returns the next target selected by that boss.
 Unlike the :GetBossTarget functionality, :GetNextBossTarget doesn't care what the target is, it will just fire the callback with whatever unit the boss targets next

### RegisterTargetEvents (func)

Register a set of events commonly used for raid marking functionality and pass the unit to a designated function.
 UPDATE_MOUSEOVER_UNIT, UNIT_TARGET, NAME_PLATE_UNIT_ADDED, FORBIDDEN_NAME_PLATE_UNIT_ADDED.

### UnregisterTargetEvents ()

Unregister the events registered by `RegisterTargetEvents`.

##

### DeleteFromTable (table, item)

Delete a specific item from a table.

### Difficulty ()

Get the current instance difficulty.

### LFR ()

Check if in a Looking for Raid instance.

### Normal ()

Check if in a Normal difficulty instance.

### Easy ()

Check if in a Looking for Raid or Normal difficulty instance.

### Heroic ()

Check if in a Heroic difficulty instance.

### Mythic ()

Check if in a Mythic or Mythic+ difficulty instance.

### MythicPlus ()

Check if in a Mythic+ difficulty instance.

### Retail ()

Check if on a retail server.

### Classic ()

Check if on a classic server.

### MobId (guid)

Get the mob/npc id from a GUID.

### SpellName (spellIdOrSectionId)

Get a localized name from an id.  Positive ids for spells (GetSpellInfo) and negative ids for journal-based section entries (C_EncounterJournal.GetSectionInfo).

### BossName (journalEncounterId)

Get a localized boss name from a journal-based encounter id.  (EJ_GetEncounterInfo)

### Me (guid)

Check if a GUID is you.

### UnitName (unit)

Get the full name of a unit.

### UnitGUID (unit)

Get the Globally Unique Identifier of a unit.

### UnitWithinRange (unit, range)

Check whether a hostile unit is within a specific range, check is performed based on specific item ranges.
 Available Ranges: 10, 20, 30, 35, (TBC+: 40, 45, 60), (WotlK+: 100)

### GetHealth (unit)

Get the health percentage of a unit.

### UnitBuff (unit, spell)

Get the buff info of a unit.

### UnitDebuff (unit, spell)

Get the debuff info of a unit.

### Solo ()

Check if you're the only person inside an instance, despite being in a group or not.

### RegisterWhisperEmoteComms (func)

Register a wrapper around the CHAT_MSG_ADDON event that listens to Transcriptor comms sent by the core on every RAID_BOSS_WHISPER.

##

### GetGossipOptions ()

Request the gossip options of the selected NPC

### GetGossipID (id)

Request the gossip options of a specific gossip ID

### SelectGossipID (id[, skipConfirmDialogBox])

Select a specific NPC gossip entry by ID

##

### IterateGroup ([noInstanceFilter])

Iterate over your group.
 Automatically uses "party" or "raid" tokens depending on your group type.

##

### UpdateRolePositions ([channel="channel"])

Ask LibSpecialization to update the role positions of everyone in your group.

### Melee ([playerName="playerName"])

Check if your talent tree role is MELEE.

### Ranged ([playerName="playerName"])

Check if your talent tree role is RANGED.

### Tank ([unit="player"])

Check if your talent tree role is TANK.

### Tanking (targetUnit[, sourceUnit="player"])

Check if you are tanking a specific NPC unit.

### TopThreat (targetUnit[, sourceUnit="player"])

Check if you have the highest threat on a specific NPC unit.

### Healer ([unit="player"])

Check if your talent tree role is HEALER.

### Damager ([unit="player"])

Check if your talent tree role is DAMAGER.

### Dispeller (dispelType[, isOffensive[, key]])

Check if you can dispel.

### Interrupter ([guid])

Check if you can interrupt.

### Hostile (flags)

Check if the unit is hostile.

### Friendly (flags)

Check if the unit is friendly.

### Player (flags)

Check if the unit is a player.

##

### CheckOption (key, flag)

Check if an option has a flag set.

##

### OpenAltPower (key, title[, sorting[, sync]])

Open the "Alternate Power" display.

### CloseAltPower ([key])

Close the "Alternate Power" display.

##

### SetInfo (key, line, text)

Update a specific line on the "Info Box" display.

### SetInfoByTable (key, tbl, reverseOrder)

Set the "Info Box" display to show a list of players and their assigned values in ascending order.

### SetInfoBarsByTable (key, tbl, reverseOrder)

Set the "Info Box" display to show a list of players and their assigned values in ascending order with bars counting down a specified duration.

### SetInfoTitle (key, title)

Update the title of an already open "Info Box".

### SetInfoBar (key, line, percentage[, r[, g[, b[, a]]]])

Show a background bar in an already open "Info Box".

### OpenInfo (key, title[, TEMP])

Open the "Info Box" display.

### CloseInfo (key)

Close the "Info Box" display.

##

### OpenProximity (key, range[, player[, isReverse]])

Open the proximity display.

### CloseProximity ([key])

Close the proximity display.

##

### ShowPlates ()

Toggle showing hostile nameplates to the enabled state.

### HidePlates ()

Toggle showing hostile nameplates to the disabled state.

### AddPlateIcon (spellId, guid[, duration[, desaturate]])

Add icon to hostile nameplate.

### RemovePlateIcon (spellId, guid)

Remove icon from hostile nameplate.

##

### CancelDelayedMessage (text)

Cancel a delayed message.

### DelayedMessage (key, delay, color[, text[, icon[, sound]]])

Schedule a delayed message.
 The messages are keyed by their text, so scheduling the same message will
 overwrite the previous message's delay.

### MessageOld (key, color[, sound[, text[, icon]]])

Display a colored message.  [DEPRECATED]

### PersonalMessage (key[, localeString[, text[, icon]]])

Display a personal message in blue.

### NewTargetList ()

Get a table that colors player names based on class.

### ColorName (player[, overwrite])

Color a player name based on class.

### StackMessageOld (key, player, stack, color[, sound[, text[, icon]]])

Display a buff/debuff stack warning message.  [DEPRECATED]

### StackMessage (key, color, player, stack, noEmphUntil[, text[, icon]])

Display a buff/debuff stack warning message.

### TargetMessageOld (key, player, color[, sound[, text[, icon[, alwaysPlaySound]]]])

Display a target message.  [DEPRECATED]

### TargetsMessageOld (key, color, playerTable, playerCount[, text[, icon[, customTime[, markers]]]])

Display a target message of multiple players using a table.  [DEPRECATED]

### TargetsMessage (key, color, playerTable, playerCount[, text[, icon[, customTime]]])

Display a target message of multiple players using a table.

### TargetMessage (key, color, player[, text[, icon]])

Display a target message of a single player.

##

### Bar (key, length[, text[, icon]])

Display a bar.

### CDBar (key, length[, text[, icon]])

Display a cooldown bar.
 Indicates an unreliable duration by prefixing the time with "~"

### TargetBar (key, length, player[, text[, icon]])

Display a target bar.

### CastBar (key, length[, text[, icon]])

Display a cast bar.

### NameplateBar (key, length, guid[, text[, icon]])

Display a nameplate bar.

### NameplateCDBar (key, length, guid[, text[, icon]])

Display a nameplate cooldown bar.
 Indicates an unreliable duration by prefixing the time with "~"

### StopNameplateBar (text, guid)

Stop a nameplate bar.

### StopBar (text[, player])

Stop a bar.

### PauseBar (key[, text])

Pause a bar.

### ResumeBar (key[, text])

Resume a paused bar.

### BarTimeLeft (text)

Get the time left for a running bar.

##

### PrimaryIcon (key[, player])

Set the primary (skull by default) raid target icon.  No icon will be set if the player already has one on them.

### SecondaryIcon (key[, player])

Set the secondary (cross by default) raid target icon.  No icon will be set if the player already has one on them.

### CustomIcon (key, unit[, icon])

Directly set any raid target icon on a unit based on a custom option key.

### GetIcon (flags)

Get the raid target icon currently set on a unit based on its combat log flags.

### GetIconTexture (position)

Get the raid target icon texture from a number ranging from 1-8

##

### Say (key, msg[, directPrint[, englishText]])

Send a message in SAY.  Generally used for abilities where you need to spread out or run away.

### Yell (key, msg[, directPrint[, englishText]])

Send a message in YELL.  Generally used for abilities where you need to group up.

### CancelSayCountdown (key)

Cancel a countdown using say messages.

### CancelYellCountdown (key)

Cancel a countdown using yell messages.

### SayCountdown (key, seconds[, textOrIcon[, startAt[, englishText]]])

Start a countdown using say messages.  Generally used for abilities where you need to spread out or run away.

### YellCountdown (key, seconds[, textOrIcon[, startAt[, englishText]]])

Start a countdown using yell messages.  Generally used for abilities where you need to group up.

##

### SimpleTimer (func, delay)

Trigger a function after a specific delay

### Flash (key[, icon])

Flash the screen edges.

### PlaySound (key, sound[, voice[, player]])

Play a sound.

### PlayVictorySound ()

Request to play the victory sound.

### PlaySoundFile (sound[, channel])

Play a sound file.

### SetPrivateAuraSound (key[, spellId[, soundCategory]])

Register a sound to be played when a Private Aura is applied to you.

### Sync (msg[, extra])

Send an addon sync to other players.

### AbbreviateNumber (amount)

Return a string as a formatted abbreviated number.

### Berserk (seconds[, noMessages[, customBoss[, customBerserk[, customFinalMessage[, customBarText]]]]])

Start a "berserk" bar and show an engage message.

