To prioritize particular mounts per spec, choose one of the options below.

See also: http://wowwiki.wikia.com/wiki/SpecializationID

## Option A:

1. In the "Advanced Options" panel, create a flag for the mounts (call it whatever you want).
1. In the "Mounts" panel, flag the mounts you want.
1. In the "Advanced Options" panel, add a line to the action list for the appropriate key binding like below.  
   `SmartMount [spec:N] YOURFLAG`  
   where N is either the index of the spec you want (1/2/3) which will apply to any class, or a SpecializationID
   that is specific to a particular class.

## Option B:

1. In the "Advanced Options" panel, create one or more flags SPEC_NNN where NNN is a class SpecializationID.
1. In the "Mounts" panel, flag the appropriate mounts with that flag.
1. In the "Advanced Options" panel, add the following single line to the action list for the appropriate key binding:  
   `SmartMount SPEC_{SPECID}`

   Be sure to put it exactly like that. Don't replace anything with a number.

