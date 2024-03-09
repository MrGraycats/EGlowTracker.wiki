## Content
* [Why can I only glow in one color?](https://github.com/MrGraycats/EGlowTracker/wiki/FAQ#why-can-i-only-glow-in-one-color)
* [How can I prevent the player nametag having the glow color?](https://github.com/MrGraycats/EGlowTracker/wiki/FAQ#how-can-i-prevent-the-player-nametag-having-the-glow-color)
* [Does eGlow support Geyser?](https://github.com/MrGraycats/EGlowTracker/wiki/FAQ#does-eglow-support-geyser)
  
## Why can I only glow in one color?
Currently there are currently multiple possible causes:
* Outdated TAB (by NEZNAMY) version, update it. (Only if you use it)
* TAB (by NEZNAMY) is installed on bungee, install the eGlow addon (TAB Proxy) (To be reuploaded) on bungee.
* TabList plugin (by Toldi), configure it properly as explained [here] to be replaced
* Some Shaders may not render the correct glowcolor (if the shader even supports glows at all)

## How can I prevent the player nametag having the glow color?
This is default vanilla behavior, I've already made a [suggestion](https://feedback.minecraft.net/hc/en-us/community/posts/360075673311) so they hopefully change this.
Currently there's only one way to bypass this 'issue':

* Have TAB (by NEZNAMY) installed.
* Enable smart-TAB-nametag-handler in eGlow's config. You might need to restart the server in order for it to properly apply.

## Does eGlow support Geyser?
Technically yes however the bedrock version doesn't have a glowing effect so they won't be able to see the glows.
Java users will see the glows properly for both java users and bedrock users.