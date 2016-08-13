# How to register a custom bar styler

For a full working example, look at the [code](https://github.com/BigWigsMods/BigWigs/blob/master/Plugins/Bars.lua#L66-L167) for the "Beauty Case" style.

If you're applying anything custom to a LibCandyBar bar that is not available
as a function directly on the bar (i.e. :SetIcon), you need to reset that in
your BarStopped function manually. If not, other addons using LibCandyBar will
be screwed.

You should not be creating new frames every time a bar is spawned - you should
free up unused frames when a bar is stopped, and reuse those same frames again
on the next bar. Again, the [code](https://github.com/BigWigsMods/BigWigs/blob/master/Plugins/Bars.lua#L86)
for the "Beauty Case" style has an example of how that works.

When reusing a frame it's important to re-parent it to something else
when a bar stops and to clear all points and such. Oh, and :Hide it.

### RegisterBarStyle(identifier, propertyTable)

This is the API call that makes everything work. It part of the "Bars" module,
so you'll need to use `BigWigs:GetPlugin("Bars")` to access it.

- **identifier**: [string] This is the internal name used for the style and
  must be unique. Note: This is not the value that is shown in the config to
  select your style.
- **propertyTable**: [table]
  - **apiVersion**: **1**. Must match the current BigWigs bar style API
    version. A style that tries to register with an older version number will
    be ignored.
  - **version**: [number] The version of the style you're registering. If a
    style with the same identifier has already been registered, your attempt to
    re-register it will be ignored if the given version is less than or the same
    as the one already registered.
  - **GetSpacing**: [function] The function will be invoked every time BigWigs
    positions a bar to see how far apart it should be from other bars.
    (_optional_)
  - **ApplyStyle**: [function] Called every time a bar is created. (_optional_)
  - **BarStopped**: [function] Called every time a bar is stopped. (_optional_)
  - **GetStyleName**: [function] Returns the name you want your bar style to
    have in the user interface.

## Creating your own addon

This is an example for creating an addon named MyBigWigsSkin. Your TOC should
have all of the following fields. The load fields are important!

MyBigWigsSkin.toc:
```toc
## Interface: 70000
## Title: MyBigWigsSkin
## LoadOnDemand: 1
## Dependencies: BigWigs, BigWigs_Core, BigWigs_Plugins
## LoadWith: BigWigs_Plugins

MyBigWigsSkin.lua
```

MyBigWigsSkin.lua:
```lua
BigWigs:GetPlugin("Bars"):RegisterBarStyle("MyBigWigsSkin", {
	apiVersion = 1,
	version = 1,
	GetSpacing = function(bar) return 4 end,
	ApplyStyle = function(bar) end,
	BarStopped = function(bar) end,
	GetStyleName = function() return "My BigWigs Skin" end,
})
```

## Adding code to an existing addon

```lua
local f = CreateFrame("Frame")
local function registerMyStyle()
	if not BigWigs then return end
	local bars = BigWigs:GetPlugin("Bars", true)
	if not bars then return end
	f:UnregisterEvent("ADDON_LOADED")
	f:UnregisterEvent("PLAYER_LOGIN")
	bars:RegisterBarStyle("identifier", {
		apiVersion = 1,
		version = 1,
		GetSpacing = function(bar) return 4 end,
		ApplyStyle = function(bar) end,
		BarStopped = function(bar) end,
		GetStyleName = function() return "My Style Name" end,
	})
end
f:RegisterEvent("ADDON_LOADED")
f:RegisterEvent("PLAYER_LOGIN")

local reason = nil
f:SetScript("OnEvent", function(self, event, msg)
	if event == "ADDON_LOADED" then
		if not reason then reason = (select(6, GetAddOnInfo("BigWigs_Plugins"))) end
		if (reason == "MISSING" and msg == "BigWigs") or msg == "BigWigs_Plugins" then
			registerMyStyle()
		end
	elseif event == "PLAYER_LOGIN" then
		registerMyStyle()
	end
end)
```
