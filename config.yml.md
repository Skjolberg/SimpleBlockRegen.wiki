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
BlockBreak-Event-Priority: LOWEST
BlockPlace-Event-Priority: LOWEST
PlayerInteract-Event-Priority:
  # The use of the wood axe is to create regions, this event is registered in case WorldEdit is not on the server,
  # if WorldEdit is on your server, this option is ignored.
  Axe: LOWEST
  # This event is used to add or remove blocks in the region's whitelist.
  Shovel: LOWEST
BlockFade-Event-Priority: LOWEST
EntityChangeBlock-Event-Priority: LOWEST

# Whitelist - Enabled worlds for SimpleBlockRegen
Worlds:
  - mine
  - world

# Maximum blocks to be regenerated per second
MaxBlocksPerTick: 3

# Maximum number of attempts to search for a safe and random location in a region.
# This in very small regions where there are many BlockList blocks, it may happen that it does not find a safe location
# and the server may crash by entering an infinite loop, this should not happen in regions where half of the blocks in
# that region that are BlockList enabled are less than half of the total blocks in that region, The case is that it is
# not very advisable to put an amount of enabled BlockList blocks close to half of the total of a region, because it
# would take more time to search for a safe location and slows down the server, it can also happen to reach the limit
# of maximum attempts to search for a safe location and the regeneration is automatically canceled.
MaximumAttempts: 25

# This allows custom event hooks to always be enabled in case you want to enable such a plugin at any time. Otherwise,
# they will not register unless you set the hook to true at server startup.
# For example, if you use GriefPrevention and the region created is in a GriefPrevention claim, you don't need to enable
# this option, you just set GriefPrevention to true and SBR will not register the Towny event or any other available hook.
# Available: GriefPrevention, Towny.
HooksEventsAlwaysRegistered: true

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

# Set to true if using SBR regions in WG zones
WorldGuard: false

# Set to true if using SBR regions in GriefPrevention claims. GriefPrevention has a custom event, to toggle between
# true or false you need to restart the server with true or have HooksEventsAlwaysRegistered enabled.
# This is to avoid logging events that are not going to be used
# +v1.13
GriefPrevention: false

# Set to true if using SBR regions in GriefDefender claims
GriefDefender: false

# Set to true if using SBR regions in Towny's. Towny has a custom event, to toggle between true or false you need to
# restart the server with true or have HooksEventsAlwaysRegistered enabled.
# This is to avoid logging events that are not going to be used
Towny: false
```