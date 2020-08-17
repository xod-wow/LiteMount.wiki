To prioritize particular mounts per class:

1. In the "Advanced Options" panel, create a flag named for your class.
1. In the "Mounts" panel, flag the mounts you want.
1. In the "Advanced" tab add a line to the action list for the binding you want to modify.

The flag should be named one of these class names (in upper case English):

- DEATHKNIGHT
- DEMONHUNTER
- DRUID
- HUNTER
- MAGE
- MONK
- PALADIN
- PRIEST
- ROGUE
- SHAMAN
- WARLOCK
- WARRIOR

The action list line should look like this, and should go above the SmartMount line second from the bottom.

`SmartMount {CLASS}`

This will cause a class mount to always be chosen if one is flagged. You may wish to only do this some of the time by using a random condition. E.g.,

`SmartMount [random:50] {CLASS}`

will cause the class mount to be chosen 50% of the time.
