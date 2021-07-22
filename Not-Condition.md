# NOT Condition

The not condition is similar to a wrapper effect, but it's for conditions. It allows you to invert the output of a condition, making a true condition turn false, and a false condition turn true!

```
conditions
  a_condition_name_of_your_choice:
    type: NOT
    condition:
      type: <the_condition_you_want_to_invert>
      ...
```