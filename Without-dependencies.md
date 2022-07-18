If you don't have WorldEdit on your server, no problem, SBR creates regions on its own. In case you want an SBR-only world without regions, you can do the following:

This way does not require dependencies like WorldGuard or any other protection plugin, but it does require a dedicated world for SimpleBlockRegen.

Let's say the world is called "mine" and you want to create an automatic mine in this world and only SimpleBlockRegen works in it.

With the following configuration you will be able to do that, only the blocks you specify in BlockList.yml can be broken.

```
###########
# General #
###########

# Whitelist - Enabled worlds for SimpleBlockRegen
Worlds:
  - mine

# This feature allows you to not depend on any plugins other than SimpleBlockRegen
# It will only depend on the enabled worlds, if you enable this option you must have a dedicated world for mining only.
# The breakable blocks will be the ones in BlockList.yml
Disable-Other-Break: true

# If you want to cancel all the other broken blocks created in the SimpleBlockRegen region
# It is normal to have this function set to true
Disable-Other-Break-Region: false

#########
# Hooks #
#########

# Will respect WorldGuard protected areas
WorldGuard: false

# Enabling regions created by SimpleBlockRegen. This automatically prevents blocks from being placed in a
# SimpleBlockRegen region. You can omit this with /sbr bypass
Regions: false

# Will respect ProtectionStones protected areas. ProtectionStones is based on WorldGuard, which means that if WorldGuard
# is set to "true" then the ProtectionStones option will "true" always. In case WorldGuard is "false", you can toggle this
# option between "false" and "true".
ProtectionStones: false
```