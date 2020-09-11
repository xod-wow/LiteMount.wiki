## Getting Started

![](images/Keybindings.jpg)

1. Open the WoW "Key Bindings" settings.
1. Find the LiteMount key bindings under the "AddOns" category.
1. Bind a key to "LiteMount Key Binding 1" (don't worry about the other three).
1. Push the key to summon a random location-aware mount, or dismount you if you are mounted.

Holding SHIFT while pushing the key will force a non-flying mount.

Pressing the key while moving will summon an instant-cast mount such as Travel Form, Ghost Wolf or Flying Broom – if you know any.

While swimming, jump out of the water and press the key within 1 second to summon a flying/running mount instead of a swimming mount.


## Putting LiteMount on your action bar

If you prefer to activate LiteMount from an action bar button instead of the key binding, you can create
a macro and drop it onto an action bar button.

To create the LiteMount macro and "pick it up" ready to drop onto an action bar, type into the chat box:
```
/litemount macro
```
Once you have created the macro you can edit it if you wish (using the Blizzard macro settings accessed via `/macro`). LiteMount will not change the macro unless you delete it and recreate it.

## Priorities

![](images/Priority.jpg)

LiteMount has four priorities that you can set for each mount:

* 0 - disabled, LiteMount will never summon a mount with priority 0
* 1 - normal
* 2 - more often (about 2 times more likely than priority 1)
* 3 - a lot more often (about 6 times more likely than priority 1)

To set mount priorities:

1. Open the LiteMount settings, either from the WoW Interface Options or by typing `/litemount` into your chat window.
1. Select the __Mounts__ options panel.
1. From the list of mounts, click the left and right arrows in each mount entry to set the priority for that mount.

You can also use the search box and filter menu to limit the mounts displayed, and then click the left and right arrows in the heading bar to adjust the priority for all of the displayed mounts.

## Using Flying Mounts as Ground Mounts

If you want to use some of your flying mounts also as ground mounts:

1. Open the LiteMount settings, either from the WoW Interface Options or by typing `/litemount` into your chat window.
1. Select the  __Mounts__ options panel.
1. Find the mount you want to enable for ground use in the Mounts list.
1. Check the "Run" box in the entry for that mount.


## Profiles

![](images/Profile-Dropdown.jpg)

LiteMount supports profiles – separate configurations that are independent and can be switched between.

Profiles are accessed from the profile drop-down menu, which is at the top-right of most of the LiteMount settings panels. From this menu you can choose the profile for this character, as well as create and delete profiles.

LiteMount remembers which profile each character has selected, and will use that profile each time you log in.

Not all of the settings are saved in the profile. These settings are saved individually for each character:

- Unavailable macro.
- Combat macro.
- Debugging enabled.


## Copying Target's Mount
 
![](images/General.jpg)

If you have a player targeted, LiteMount will try to copy the mount
they are currently using. If you don't like this feature, you can turn it off from LiteMount's __General__ settings panel.


## In-Combat Actions

![](images/Macro-Combat.jpg)

LiteMount cannot mount in combat, due to restrictions Blizzard place on what AddOns can do.

It has a default set of combat actions will dismount you, exit vehicles, or cast Travel Form or Ghost Wolf.

If you know how to write WoW macros, you can change the actions that will be run in combat. To do so:

1. Open the LiteMount options to the __Macro : Combat__ panel.
1. Tick the "Enable" box.
1. Type your new macro into the text box provided.


## Unavailable Macro

![](images/Macro-Unavailable.jpg)

When you activate LiteMount and it can't find a usable mount, by default will display an error message, "You can't mount here."

This might be because you can't mount in the current location, or because you are moving/falling and don't know any instant-cast mounts.

If you know how to write WoW macros, you can instead get LiteMount to run your own actions when nothing else is available. To do so:

1. Open the LiteMount options to the __Macro : Unavailable__ panel.
1. Type your new macro into the text box provided.
