Here I will show how to make 2 configurations thanks to WorldGuard.

***

If you want to make a zone in any world (for example your main world supposedly called "world") you can do the following:

```
###########
# General #
###########

# Whitelist - Enabled worlds for SimpleBlockRegen
Worlds:
  - world

# This feature allows you to not depend on any plugins other than SimpleBlockRegen
# It will only depend on the enabled worlds, if you enable this option you must have a dedicated world for mining only.
# The breakable blocks will be the ones in BlockList.yml
Disable-Other-Break: false

# If you want to cancel all the other broken blocks created in the SimpleBlockRegen region
# It is normal to have this function set to true
Disable-Other-Break-Region: false

#########
# Hooks #
#########

# Will respect WorldGuard protected areas
# If true, blocks in BlockList.yml can be mined in WorldGuard regions (This has nothing to do with SBR regions)
WorldGuard: false

# Enabling regions created by SimpleBlockRegen. This automatically prevents blocks from being placed in a
# SimpleBlockRegen region. You can omit this with /sbr bypass
Regions: false

# Will respect ProtectionStones protected areas. ProtectionStones is based on WorldGuard, which means that if WorldGuard
# is set to "true" then the ProtectionStones option will "true" always. In case WorldGuard is "false", you can toggle this
# option between "false" and "true".
ProtectionStones: false
```


This has a problem and that is that it allows to break in any WorldGuard zone the blocks of BlockList.yml

So the solution to this is to enable the regions in the config and tolerate WorldGuard, this would allow to only mine the blocks of BlockList.yml in the regions created by SimpleBlockRegen.


```
###########
# General #
###########

# Whitelist - Enabled worlds for SimpleBlockRegen
Worlds:
  - world

# This feature allows you to not depend on any plugins other than SimpleBlockRegen
# It will only depend on the enabled worlds, if you enable this option you must have a dedicated world for mining only.
# The breakable blocks will be the ones in BlockList.yml
Disable-Other-Break: false

# If you want to cancel all the other broken blocks created in the SimpleBlockRegen region
# It is normal to have this function set to true
Disable-Other-Break-Region: true

#########
# Hooks #
#########

# Will respect WorldGuard protected areas
# If true, blocks in BlockList.yml can be mined in WorldGuard regions (This has nothing to do with SBR regions)
WorldGuard: false

# Enabling regions created by SimpleBlockRegen. This automatically prevents blocks from being placed in a
# SimpleBlockRegen region. You can omit this with /sbr bypass
Regions: true

# Will respect ProtectionStones protected areas. ProtectionStones is based on WorldGuard, which means that if WorldGuard
# is set to "true" then the ProtectionStones option will "true" always. In case WorldGuard is "false", you can toggle this
# option between "false" and "true".
ProtectionStones: false
```


This configuration is the most optimal for a better gaming experience or making your own world dedicated to mining is another very good option.
