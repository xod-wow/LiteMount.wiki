To prioritize particular mounts per spec, choose one of the options below.

See also: http://wowwiki.wikia.com/wiki/SpecializationID

## Option A:

1. In the "Advanced Options" panel, create a flag for the mounts (call it whatever you want).
1. In the "Mounts" panel, flag the mounts you want.
1. In the "Advanced Options" panel, add a line to the action list for the appropriate key binding like below.

   `SmartMount [spec:NNN] YOURFLAG`

   where NNN is either the class SpecializationID that is specific to a particular class. Or in the unlikely scenario that you
   want to summon the mount for every spec 1/2/3/4 on every class, you can just use the 1/2/3/4 spec numbers.

## Option B:

1. In the "Advanced Options" panel, create one or more flags SPEC_NNN where NNN is a class SpecializationID.
1. In the "Mounts" panel, flag the appropriate mounts with that flag.
1. In the "Advanced Options" panel, add the following single line to the action list for the appropriate key binding:

   `SmartMount SPEC_{SPECID}`

   Be sure to put it exactly like that. Don't replace the `{SPECID}` with a number.

## Ignoring Mount Flags

The SmartMount action will choose a mount based on the current location and the mount flags RUN/WALK/FLY/SWIM. If you want to ignore the flags and always summon from that group, use `Mount` instead of `SmartMount`.