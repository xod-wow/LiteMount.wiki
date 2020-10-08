LiteMount does not consider Cat Form to be a mount (it's too slow and it behaves differently to Travel Form).

If you want LiteMount to try to cast Cat Form if you can't mount, go into the settings and set the Unavailable Macro to:

```
/cast Cat Form(Shapeshift)
```

Additionally, if you want LiteMount to cast Cat Form in combat, set the Combat Macro to:

```
/cast [indoors,swimming][outdoors] Travel Form(Shapeshift); [indoors] Cat Form(Shapeshift)
```