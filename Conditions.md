# Conditions

Conditions are fairly self-explanatory, they allow you to ensure certain criteria has been met before doing an effect. There can be multiple conditions for any single skill.

In order to use conditions, you add a conditions block inside the skill. Here is the most simple condition use case.
```
conditions:
  a_condition_name_of_your_choosing:
    type: WEATHER
    mode: SELF
```
This example would make the skill only happen when it is raining. The mode "SELF" part tells the plugin to check the weather of the world of the person using the Skill. If you had mode set to OTHER or BLOCK, then it would check the weather of the other entity / block being targeted.