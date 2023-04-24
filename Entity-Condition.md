# Entity Condition

This is a condition used for blacklisting/whitelisting entities.

Example:
```yaml
entityCondition:
  type: ENTITY
  mode: OTHER
  whitelist: false
  entities:
    - CREEPER
```

This creates a blacklist for creepers, ie it prevents the effects from happening if the other entity is a creeper