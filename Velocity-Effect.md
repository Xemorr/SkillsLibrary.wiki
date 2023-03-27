# Velocity Effect

The velocity effect is a type of [ModifyEffect](https://github.com/Xemorr/SkillsLibrary/wiki/Modify-Effects), that effects the velocity of the subject. However, as velocity is a vector, it has a component field that used in a manner similar to [swizzling](https://en.wikipedia.org/wiki/Swizzling_(computer_graphics)). 

```yaml
friction:
  type: VELOCITY
  mode: OTHER
  component: XZ
  value: 0.9
  operation: MULTIPLY
```

In this example, the velocity of the X and Z components are multiplied by 0.9. The y component is left as is. 