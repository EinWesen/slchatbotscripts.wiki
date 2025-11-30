# $checkcooldown
## Goal
This parameter enables custom cooldownmessages for every command. It also allows Mods to bypass cooldowns.
This parameter needs to be at the beginning of the command. Everything after it will be posted if there is no current cooldown.
## Sample
```
$checkcooldown("1","!mycooldown","600","Wait for $cooldown") $username -> Command was executed
```
## Arguments (in order)
### CooldownType
* 1 = User cooldown
* 2 = Global cooldown
* 3 = User cooldown, but moderators are not affected
* 4 = Global cooldown, but moderators are not affected
### Cooldownname
An internal name to track the cooldown is required. It is recommended to use the name of the command. But you could set two commands on the same cooldown by using the same name.
### Cooldowntime
:)
### Messsage
This message gets posted if the command is on cooldown.

# $cooldown
## Goal
Returns the current time left on this cooldown. Can only be used in the $checkcooldown - message.