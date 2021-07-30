There are three triggers that are used when projectiles are involved:
* DAMAGEDBYPROJECTILE
* DAMAGEDENTITYWITHPROJECTILE
* PROJECTILECOMBAT (both of them together)

This image should give you an idea of who the entity using the effects is in each case. (The entity using the effect has special particles on them)
!
[image showing how each trigger works](https://media.discordapp.net/attachments/869913441605922876/870751326378815498/unknown.png?width=731&height=329)

All of these triggers have an extra parameter in common called onlyProjectiles. This is on by default and means that the trigger is only activated when a projectile is used, you can set this to false for it to also work with melee combat.