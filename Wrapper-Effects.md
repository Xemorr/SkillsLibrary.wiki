# Wrapper Effects

Wrapper Effects are a type of effect that can execute other effects. Examples include the AOE effect or Wait effect.

These act like their own skills in many ways, and contain a conditions and effects block.

You use these like any other effect at first by including them within an effects block. Here is an example of a wait effect (which is a type of wrapper effect).
```yaml
an_effect_name:
  type: WAIT
  delay: 1
  conditions:
    type: WEATHER
    mode: SELF
  effects:
    large_jump:
      type: VELOCITY
      velocity: 1.0
      mode: SELF
```

Here, the effect would wait 1 second, then check that it is raining and then apply upwards velocity to the user of the skill. 

Now, let's discuss modes. When using a wrapper effect, it is recommended that you keep the mode on "ALL" or not specify a mode, this allows you to specify the mode on the individual effects and conditions that make up the wrapper effect. If you want to, you can specify a mode on the wrapper effect but in this case, all of the subeffects/conditions shouldn't have a mode specified.