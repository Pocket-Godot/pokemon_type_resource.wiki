An elemental type is stored as a Resource. Their type advantages, specifically defensive, are defined as a dictionary:
```
export (Dictionary) var defensive_effectivenesses
```
A dictionary has a key to every value; for the case of the type, the key used is another type, including itself, and the value is the effectiveness multiplayer. For example, for a Bug-type, a Fighting-type attack is not very effective against it. To express this type advantage, "fighting" is keyed in and 0.5 is stored as a value.

Missing keys are presumed neutral effectiveness (x1 multiplier), such as a Normal-type attack against a Poison-type.

The type advantage will be called by ```get_def_eff(key:String)```. The Type Resource should have ```str_key``` to be used to get the value from another type's ```defensive_effectivenesses```.