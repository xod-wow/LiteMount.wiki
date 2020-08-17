https://www.curseforge.com/wow/addons/litemount

Customizable random mount summoning, since 2011.

LiteMount supports journal mounts, Travel Form, Ghost Wolf, Running
Wild, Tarecgosa, Moonfang, Flying Broom, Vash'jir Seahorse, Telaari
Talbuk/Frostwolf War Wolf and other zone-specific mounts.

LiteMount excludes flying mounts in areas where you can't fly.

![](https://media.forgecdn.net/attachments/308/629/screen-shot-2020-08-17-at-11.png)

## How To Use

Set key binding(s) for LiteMount in the WoW "Key Bindings" options,
under the "AddOns" category

Press key to mount/dismount on a location-appropriate mount.

Hold SHIFT to force a non-flying mount.

Press key while moving to force travel form, ghost wolf or other
instant-cast mounts.

Jump out of water and press key within 1s to fly/float instead of
swimming.

 
## Supporting LiteMount

If you are a rich person and would like to support me, I would love you
to buy me a mount from the Blizzard store. You can see the mounts I am
missing [here](https://simplearmory.com/#/us/nagrand/xodiv/collectable/mounts) (scroll down to Promotion - Blizzard Store),
buy a mount I am missing from the __US region__ shop and send it to me
during checkout to my email address <mib@post.com>.

Otherwise, please continue to enjoy LiteMount for free and just have fun playing WoW.

 
## Localization

LiteMount supports all languages. Please help with translations using
the [CurseForge localization tool](https://www.curseforge.com/wow/addons/litemount/localization).

## Priorities

LiteMount has 4 priorities that you can set for each mount:

* 0 - disabled, LiteMount will never activate a mount with priority 0
* 1 - normal
* 2 - more often (about 2 times more likely than priority 1)
* 3 - a lot more often (about 6 times more likely than priority 1)

## Profiles

LiteMount supports profiles, accessed via the button on the top-right of most of the settings pages.

The following settings are per-profile:

- Extra mount flags (from the Advanced Options panel).
- Changes to mount flags (from the Mounts panel).
- Enabled/disabled setting for each mount.
- Copy Target's Mount.
- Automatically exclude newly added mounts.
- Advanced action lists (for buttons 1-4).

The following settings are global:
- None.

And these settings are per-character and not shared:

- Unavailable macro.
- Combat macro.
- Debugging enabled.

 
## Action Bar Macro

To create a LiteMount macro you can drop onto your action bar, type into
the chat box: `/litemount macro`

Once you have created the macro you can edit it if you wish, LiteMount
will not change it unless you delete it and recreate it.

 
## Copying Target's Mount
 
If you have a player targeted, LiteMount will try to copy the mount
they are currently using. You can turn this awesome feature off in
the settings.

 
## In-Combat Actions

LiteMount cannot mount in combat, due to restrictions Blizzard place
on what AddOns can do. It has a default set of combat actions which can
dismount you, exit vehicles, or cast Travel Form or Ghost Wolf.

 
## Getting Out of Water

Jump out of the water and activate LiteMount within one second to fly,
float or run away.

 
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

 
## If This AddOn Seems Abandoned
 

If more than two weeks go by after a major patch and LiteMount hasn't
been updated, I've probably been hit by a bus. In that case I encourage
anyone with the necessary ability to take over maintenance of the addon.

LiteMount is released under the terms of the GNU General Public License,
which means anyone can take it and do whatever they want with it, as
long as they too release their code under the same terms.
