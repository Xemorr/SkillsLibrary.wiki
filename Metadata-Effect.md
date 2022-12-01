# Metadata Effect

The metadata effect is a type of (ModifyEffect)[https://github.com/Xemorr/SkillsLibrary/wiki/Modify-Effects]. This means it inherits all of the parameters of a modify effect, it also has a parameter called "variable" which is the unique variable name.

```yaml
MetadataEffect:
  type: METADATA
  mode: SELF
  variable: yourVariableName
  operation: SET
  value: 1.0
```

The above example sets the metadata value "yourVariableName" equal to 1.0. This metadata is stored on the entity that had the effect called on them. 

```yaml
MetadataEffectTwo:
  type: METADATA
  mode: OTHER
  variable: yourOtherVariable
  operation: SUBTRACT
  value: 1.0
```

This example subtracts 1 from the metadata value "yourOtherVariable". This metadata modifies the target of the trigger. 