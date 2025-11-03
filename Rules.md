Rules allow you to customize what mounts are chosen based on the current situation.

Each LiteMount key binding (1-4) has a separate list of rules, which are checked
when that key is pressed. Rules are managed from the __Rules__ options panel.

Each rule has up to three conditions, and one action. The rules are checked in order
and for each rule if all its conditions match and the mounts are usable now, its
action is applied.

![](images/Rules.jpg)

## If no rules match

If no (mounting) rules match, the default actions are:

1. If RIGHT SHIFT is held, cast the spell to toggle flight style (Skyriding or Steady Flight).
1. If LEFT SHIFT is held exclude flying mounts (if not swimming) or aquatic mounts (if swimming).
1. Summon a random mount of the best kind for the current situation, with priority.
1. If you are falling, try to use a variety of spells or toys to save yourself.

## Managing rules

The __Rules__ panel shows the current list of rules for each key binding. To view the rules for a different key binding, use the drop-down menu above the rules list.

The list of rules shows the rules (if any) in the order they are checked. To change the order of rules, simply drag-and-drop them into a new position.

Each rule shows the conditions (up to three) on the left side, and the action on the right side. Conditions that must match are shown in green. Conditions that must not match are shown in red. An explanation of each condition is at the end of this page.

Clicking on a rule will select it. The __Edit__ button will edit the selected rule, the __Delete__ button will delete the selected rule, and the __Add__ button will add a new rule above the currently selected rule (or at the top if no rule is selected).

The __Add__ or __Edit__ options will bring up the Edit Rule window.

![](images/Rules-Edit.jpg)

Use the drop-down menus to select the condition type and argument for up to three conditions, and the action and argument. If all three conditions are NONE the action is always applied. If the check box showing a red cross is ticked for a condition, that condition must not match (be false), otherwise the condition must match (be true).

An explanation of the possible conditions and actions is below.

Once you are happy with your rule, click the __Okay__ button to confirm it. Otherwise click __Cancel__ to discard it.

## Rule Conditions

| Condition                   | Description                                          |
| ---                         | ---                                                  |
| Character name              | Player name matches                                  |
| Class                       | Player class                                         |
| Covenant                    | Player Shadowlands covenant                          |
| Difficulty                  | Difficulty of the current instance                   |
| D.R.I.V.E. area             | D.R.I.V.E. avaialble in Undermine                    |
| Equipped                    | Item with specified item ID is equipped              |
| Extra Action Button 1       | Extra action button has a specific spell             |
| Faction                     | Player faction                                       |
| Falling                     | Falling for more than 1 second                       |
| Flight style                | Skyriding or Steady Flight                           |
| Flying area                 | Current area and skill allows flying                 |
| Friend in group             | Specified battle.net friend is in party or raid      |
| Gathered recently           | Gathered a herb/ore in the last 30 seconds           |
| Holiday                     | Blizzard holiday event is currently active           |
| In a Party or Raid Group    |                                                      |
| Instance                    | Current instance. LiteMount learns instances as you enter them  |
| Level                       | At maximum level for expansion                       |
| Map                         | In-game location based on what the current map is    |
| Modifier key                | Modifier key is being held down                      |
| Mounted                     |                                                      |
| Mouse button clicked        | Only works if LiteMount is activated by its macro from an action bar  |
| Mythic Keystone             | Active Mythic Plus keystone level                    |
| Profession                  | Player knows profession                              |
| PvP                         | PvP flagged or in a PvP zone                         |
| Race                        | Player race                                          |
| Resting                     | In a rest area (e.g., a town)                        |
| Season                      | Current season of the year (Northern Hemisphere)     |
| Sex                         | Female / Male  (sorry WoW has no other options currently)  |
| Specialization              | Current class talent specialization                  |
| Spell known                 |                                                      |
| Swimming                    | Swimming on or under the water                       |
| Timerunning                 | E.g., Legion Remix or Mop Remix                      |
| Title                       |                                                      |
| Tracking                    | Minimap tracking enabled                             |
| Transmog                    | Transmog outfit or set active                        |
| __Advanced__                | A manually entered condition from the [Advanced Options](Advanced-Options#conditions) possibilities  |


## Rule Actions

| Action                  | Description                            |
| ---                     | ---                                    |
| Smart Priority Mount    | Randomly summon a mount of the best type for the current situation, with priority.  |
| Priority Mount          | Randomly summon a mount, with priority (but ignoring situation). |
| Random Mount            | Randomly summon a mount, ignoring priority and situation. |
| Limit Mounts            | Limit the mounts chosen by all later rules and the default actions.  |
| Include Mounts          | Add mounts to those available to all later rules.  |
| Exclude Mounts          | Remove mounts from those available to all later rules.  |
| Cast Spell              | Cast a spell specified by name or ID.  |
| Use Item                | Use an item specified by name, ID or equipment slot number.  |
| Set Up Pre-cast Spell   | Set a spell to cast before summoning journal mounts. Skipped if the spell is not castable.  |
| Set Up Pre-use Item     | Set an item to use before summoning journal mounts. No checks are done for usability.  |


### Mount Actions Argument

The rule action argument allows you to specify which mounts you want to apply the action to:

| Action argument         | Description  |
| ---                     | ---  |
| Mount                   | A single mount chosen from a list of all mounts  |
| Group                   | All mounts in a group defined in the [Groups](Groups) settings  |
| Flag                    | All mounts matching one of the primary flags SWIM, FLY, RUN  |
| NONE                    | Match nothing, only useful for Limit  |


### Cast Actions Argument

Specify a spell by name or spell ID number. Only one spell can be specified.


### Use Actions Argument

Specify an item to use, by item name, item ID number or equipment slot ID number. Only one item can be specified.