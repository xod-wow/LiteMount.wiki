# How To Use

## Getting Started

1. Open the WoW "Key Bindings" settings.
1. Find the LiteMount key bindings under the "AddOns" category.
1. Bind a key to "LiteMount key binding 1" (don't worry about the other three).
1. Push the key to summon a random location-aware mount, or dismount you if you are mounted.

Holding SHIFT while pushing the key will force a non-flying mount.

Pressing the key while moving will summon an instant-cast mount such as Travel Form, Ghost Wolf or Flying Broom – if you know any.

While swimming, jump out of the water and press the key within 1 second to summon a flying/running mount instead of a swimming mount.


## Putting LiteMount on your action bar

If you prefer to activate LiteMount from an action bar button instead of the key binding, instead of binding a key you can create
a macro and drag it into an action bar button.

To create the LiteMount macro and "pick it up" ready to drop onto an action bar, type into the chat box:
```
/litemount macro
```
Once you have created the macro you can edit it if you wish, LiteMount will not change it unless you delete it and recreate it.


## Priorities

LiteMount has four priorities that you can set for each mount:

* 0 - disabled, LiteMount will never summon a mount with priority 0
* 1 - normal
* 2 - more often (about 2 times more likely than priority 1)
* 3 - a lot more often (about 6 times more likely than priority 1)

To set mount priorities:

1. Open the LiteMount settings, either from the WoW Interface Options or by typing `/litemount` into your chat window.
1. Select the __Mounts__ settings panel.
1. From the list of mounts, click the left and right arrows next to the mount name to set the priority for that mount.

You can also use the search box and filter menu to limit the mounts displayed, and then click the left and right arrows in the heading bar to adjust the priority for all of the displayed mounts.


## Profiles

LiteMount supports profiles – separate configurations that are independent and can be switched between.

Profiles are accessed from the profile drop-down menu, which is at the top-right of most of the LiteMount settings panels. From this menu you can choose the profile for this character, as well as create and delete profiles.

LiteMount remembers which profile each character has selected, and will use that profile each time you log in.

Not all of the settings are saved in the profile. These settings are saved individually for each character:

- Unavailable macro.
- Combat macro.
- Debugging enabled.


## Copying Target's Mount
 
If you have a player targeted, LiteMount will try to copy the mount
they are currently using. If you don't like this feature, you can turn it off from LiteMount's __General__ settings panel.


## In-Combat Actions

LiteMount cannot mount in combat, due to restrictions Blizzard place on what AddOns can do.

It has a default set of combat actions will dismount you, exit vehicles, or cast Travel Form or Ghost Wolf.

If you know how to write WoW macros, you can change the actions that will be run in combat. To do so:

1. Open the LiteMount options to the __Combat Macro__ panel.
1. Tick the "Enable" box.
1. Type your new macro into the text box provided.


## Unavailable Macro

When you activate LiteMount and it can't find a usable mount, by default will display an error message, "You can't mount here."

This might be because you can't mount in the current location, or because you are moving/falling and don't know any instant-cast mounts.

If you know how to write WoW macros, you can instead get LiteMount to run your own actions when nothing else is available. To do so:

1. Open the LiteMount options to the __Unavailable Macro__ panel.
1. Type your new macro into the text box provided.


 


 
## Getting Out of Water

Jump out of the water and activate LiteMount within one second to fly or run away.

 
## For Druids

Activate LiteMount while moving or jumping to activate Travel Form.

Go into the settings and set the unavailable macro to:
```
/cast Cat Form(Shapeshift)`
```
and the combat macro to
```
/cast [indoors,swimming][outdoors] Travel Form(Shapeshift); [indoors] Cat Form(Shapeshift)
```

## For Shamans

Activate LiteMount while moving or jumping to activate Ghost Wolf.

Go into the settings and set the unavailable macro to
```
/cast Ghost Wolf
```

## Reporting Issues

To report issues please use the 
[CurseForge issue tracker](https://www.curseforge.com/wow/addons/litemount/issues)


## Mount Selection

For information on how LiteMount chooses mounts, see:
[Mount Selection Order](Mount-Selection-Order)

 
## Settings
 
For information about customizing LiteMount using the settings interface, see:
[LiteMount Settings](Settings)

 
## Advanced Options

For information about doing really clever things using the Advanced
Options settings, see:

- [Advanced Options](Advanced-Options)
- [FAQ: Map-specific Mounts](Map-Specific-Mounts)
- [FAQ: Class-specific Mounts](Class-Specific-Mounts)
- [FAQ: Spec-specific Mounts](Spec-Specific-Mounts)
- [FAQ: Single-type Action List](Single-Type-Action-List)

 
## Slash Commands

For information about the LiteMount slash commands, see:
[Slash Commands](Slash-Commands)


##  Using LiteMount in Your Macros

For information on writing your own macros that incorporate LiteMount
as well as other actions, see
[LiteMount in Your Macros](LiteMount-in-Your-Macros)
