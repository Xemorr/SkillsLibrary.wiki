Welcome to the SkillsLibrary wiki!

SkillsLibrary is a versatile library intended for use in highly modular plugins such as my Superheroes2 and EnchantedBosses.
It achieves this by using a trigger-condition-effect methodology, coined by yours truly.

Triggers are supplied by the implementation, but work similarly to a spigot event, there may be a jump trigger for example.
Conditions are like if statements in traditional programming languages, you might use a metadata condition to check the state of an entity-specific variable.
Effects are like a method that returns nothing, or a procedure, they are what you use to have an effect on the wider world. This might be used to apply additional velocity.

In combination, this allows you to implement an overarching "Skill" that when you jump and have the correct metadata, will make you do larger jumps! The more triggers, conditions and effects are added, the greater the possibilities!