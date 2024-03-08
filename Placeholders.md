## Content
* [Usage](https://github.com/MrGraycats/EGlowTracker/wiki/Placeholders#usage)
* [List of placeholders](https://github.com/MrGraycats/EGlowTracker/wiki/Placeholders#list-placeholders)
### Usage
PlaceholderAPI: %placeholder%
### List placeholders
| Placeholder | Description | Example |
| --- | --- | --- |
| eglow_client_version | Returns the client version of the player | 1.18.2 |
| eglow_glowcolor | Returns the invisible color code of the active glow | §c (invisible in MC) |
| eglow_colorchar | Returns the char of the active glow color | c |
| eglow_activeglow | Returns colored/detailed name of the active glow | &cRed or configured name |
| eglow_activeglow_raw | Returns uncolored/non caps name of the active glow without slow/fast | red |
| eglow_lastglow | Returns the colored/detailed name of the active/last used glow | &cRed or configured name |
| eglow_lastglow_raw | Returns the uncolored/non caps name of the active/last used glow without slow/fast | red |
| eglow_glow_speed | Returns the colored/detailed speed name of the active glow | &cSlow or configured name |
| eglow_glow_speed_raw | Returns the uncolored/non caps name of the active glow | slow |
| eglow_glowstatus | Returns the glowstatus (value of misc-yes/no) | &aYes/&cNo |
| eglow_glowstatus_raw | Returns the glowstatus | true/false |
| eglow_glowstatus_join | Returns the onjoin glowstatus (value of misc-yes/no) | &aYes/&cNo |
| eglow_glowstatus_join_raw | Returns the onjoin glowstatus | true/false |
| eglow_glow_visibility | Returns the current glowvisibility of the player (value configured in message/yml) | All |
| eglow_has_permission_<glow>  | Returns the colored yes/no message based on whether the user has permission for the mentioned glow | &aYes or configured value |
| eglow_has_permission_<glow>_raw  | Returns the uncolored yes/no message based on whether the user has permission for the mentioned glow | yes |