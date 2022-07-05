```
###########
# General #
###########

# It does not consume server resources, it is only started at server startup, once the server is started this is ignored.
Check-Updates: true

# Do not change this value unless you know what you are doing.
# LOWEST, LOW, NORMAL, HIGH, HIGHEST, MONITOR
BlockBreak-Event-Priority: LOWEST
BlockPlace-Event-Priority: LOWEST

# Whitelist - Enabled worlds for SimpleBlockRegen
Worlds:
  - mine
  - world

# This feature allows you to not depend on any plugins other than SimpleBlockRegen
# It will only depend on the enabled worlds, if you enable this option you must have a dedicated world for mining only.
# The breakable blocks will be the ones in BlockList.yml
Disable-Other-Break: false

# If you want to cancel all the other broken blocks created in the SimpleBlockRegen region
# It is normal to have this function set to true
Disable-Other-Break-Region: true

###########
# Storage #
###########

# If you want to use player data storage for the use of placeholders for statistics.
# Storage: MySQL | SQLite | JSON | NONE
Storage: "NONE"

MySQL:
  Table-prefix: "sbr_"
  Host: ""
  Port: ""
  Database: ""
  Username: ""
  Password: ""

SQLite:
  Database: "database"
  Table-prefix: "sbr_"


#########
# Hooks #
#########

# Will respect WorldGuard protected areas
WorldGuard: true

# Enabling regions created by SimpleBlockRegen. This automatically prevents blocks from being placed in a
# SimpleBlockRegen region. You can omit this with /sbr bypass
Regions: true

# Will respect ProtectionStones protected areas. ProtectionStones is based on WorldGuard, which means that if WorldGuard
# is set to "true" then the ProtectionStones option will "true" always. In case WorldGuard is "false", you can toggle this
# option between "false" and "true".
ProtectionStones: false

# Enable only if MMOItems is used and you use MMOItems tools, otherwise disable it
MMOItems: false

# Allow or disallow regeneration of BlockList blocks in GriefDefender claims.
GriefDefender: true
```