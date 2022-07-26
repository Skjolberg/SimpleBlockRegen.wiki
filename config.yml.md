```yaml
###########
# General #
###########

# Detailed information on each relevant action performed by SBR
Debug: false

# It does not consume server resources, it is only started at server startup, once the server is started this is ignored
Check-Updates: true

# Do not change this value unless you know what you are doing
# LOWEST, LOW, NORMAL, HIGH, HIGHEST, MONITOR
BlockBreak-Event-Priority: HIGHEST
BlockPlace-Event-Priority: HIGHEST
PlayerInteract-Event-Priority: HIGHEST

# Whitelist - Enabled worlds for SimpleBlockRegen
Worlds:
  - mine
  - world

# Maximum blocks to be regenerated per second
MaxBlocksPerTick: 2

# This allows custom event hooks like GriefPrevention, Towny... to always be enabled in case you want to enable such a
# plugin at any time. Otherwise, they will not be registered unless you set the hook to true at server startup.
HooksEventsAlwaysRegistered: false

###########
# Storage #
###########

# If you want to use player data storage for the use of placeholders for statistics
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

###########
# Regions #
###########

# Number of rows each page will contain when listing regions (/sbr region list)
ListRows: 8

# If WorldEdit is not available, the SBR API will be used
# This should only be set to false if you use SBR on a dedicated mining world with Disable-Other-Break set to true
Regions: true

# This feature allows you to not depend on any plugins other than SimpleBlockRegen
# It will only depend on the enabled worlds, if you enable this option you must have a dedicated world for mining only
# The breakable blocks will be the ones in BlockList.yml
Disable-Other-Break: false

# If you want to cancel all the other broken blocks created in the SimpleBlockRegen region
# It is normal to have this function set to true
Disable-Other-Break-Region: true

#########
# Hooks #
#########

# true: blocks in BlockList.yml can be mined in WorldGuard regions (This has nothing to do with SBR regions)
WorldGuard: false

# Will respect ProtectionStones protected areas. ProtectionStones is based on WorldGuard, which means that if WorldGuard
# is set to "false" then the ProtectionStones option will "false" always. In case WorldGuard is "true", you can toggle this
# option between "false" and "true"
ProtectionStones: false

# Enable only if MMOItems is used and you use MMOItems tools, otherwise disable it
MMOItems: false

# Only enable it if you use the SBR regions in GriefPrevention claims, this gives priority to the regions
# To enable it you need to restart the server. GriefPrevention uses its own events and they are not logged unless this
# option is set to true before starting the server, this is to avoid logging events that are not going to be used
GriefPrevention: false

# Only enable it if you use the SBR regions in GriefDefender claims, this gives priority to the regions
GriefDefender: false

# Enable this if you use SBR regions in Towny's. Towny has a custom event, you need to restart the server to enable it.
# This is to avoid logging events that are not going to be used
Towny: false
```