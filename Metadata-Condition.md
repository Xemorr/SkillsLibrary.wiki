# Metadata Condition

```yaml
MetadataCondition:
  type: METADATA
  mode: SELF
  variable: yourVariableName
  comparison: EQUAL
  value: 1.0
```

This creates a condition that checks whether the metadata value, "yourVariableName" is equal to 1.0 on the entity that caused this effect.

```yaml
MetadataCondition:
  type: METADATA
  mode: OTHER
  variable: yourOtherVariable
  comparison: >
  value: -0.5
```

This creates a condiiton that checks whether the metadata value, "yourOtherVariable" is greater than -0.5 on the other entity.