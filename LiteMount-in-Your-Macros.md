You can call LiteMount from your own macros with one of these (for each of the 1-4 bindings):

```
/click LM_B1
/click LM_B2
/click LM_B3
/click LM_B4
```

If you want to do different things for right and left click, you can set that up in one macro by calling different keybindings. E.g., this will activate Keybinding 1 on left click and Keybinding 2 on right click.

```
/click [btn:1] LM_B1
/click [btn:2] LM_B2
```
