To get LiteMount to cast Crusader Aura every time you mount up, you will need to use the [Advanced Options](Advanced-Options).

In the action list for the key binding(s), before the line that says

`CopyTargetsMount`

copy-and-paste this into a new line:

`PreCast Crusader Aura`

optionally you can include spells for other classes:

`PreCast Crusader Aura, Path of Frost, Slow Fall, Water Walking`

If you are running the game in a language other than English, you will have to use the localized names or the spell IDs:

`PreCast 32223, 3714, 130, 546`