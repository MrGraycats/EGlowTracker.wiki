* User commands
 * /eglow
 * /eglow help
 * /eglow list
 * /eglow toggle
 * /eglow visibility (visibility)
 * /eglow (color)
 * /eglow blink (color) (speed)
 * /eglow (effect)
* Admin commands
 * /eglow set (player/NPC) (color)
 * /eglow set (player/NPC) blink (color) (speed)
 * /eglow set (player/NPC) (effect)
 * /eglow unset (player/NPC)
 * /eglow debug (player)
 * /eglow reload
* Additional permissions

## User commands
### /eglow
* **Permission:** `eglow.command.gui`/`eglow.user.*`
* **Description:** Opens the eGlow GUI.
### /eglow help
* **Permission:** `eglow.command.help`/`eglow.user.*`
* **Description:** Gives a list of all commands.
### /eglow list
* **Permission:** `eglow.command.list`/`eglow.user.*`
* **Description:** Gives a list of all available commands.
### /eglow toggle
* **Permission:** `eglow.command.toggle`/`eglow.user.*`
* **Description:** Toggles the glow on/off.
### /eglow visibility (visibility)
* **Permission:** `eglow.command.visibility`/`eglow.user.*`
* **Description:** Set a custom glow visibility.
### Visibilities
* all: Enabled the glowing of all players including your own.
* other: Enable the glowing of all other players excluding your own.
* own: Disable the glowing of all other players excluding your own.
* none: Disable the glowing of all other players including your own.
### Note
* This only applied to player glows.
### /eglow (color)
* **Permission:** `eglow.color.<color>`/`eglow.color.*`
* **Description:** Enabled the specified solid glow.
### Colors
* `red` `darkred` `gold` `yellow` `green` `darkgreen` `aqua` `darkaqua`
* `blue` `darkblue` `purple` `pink` `white` `gray` `darkgray` `black`
### Note
* Using `none`, `off` or `disable` will turn off the glow.