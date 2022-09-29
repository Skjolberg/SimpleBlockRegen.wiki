There are 2 types of configurations per block, the configuration is the same but only the tool required when mining changes, below you can see the difference between one use or the other.

It is as simple as for MMOitems you enter the tool TYPE and followed with ";" you write the ID. 

In case of using Vanilla tools you can add only the tool or put followed by ";" any name that will be shown in the message that shows the user when needing a tool.

For both MMOItems and Vanilla tools it is the same configuration, only the path changes, which is tool-required.mmoitems or tool-required.default

[REQUIRED]: Means that this option is required for it to work.
[OPTIONAL]: Means that it does not matter if any value is not specified in this option, it can be ignored and not set.

```yaml
##############
## MMOItems ##
##############

# Mined block
DIAMOND_ORE:
  # [OPTIONAL] Temporary replacement. If not specified, it will always be "STONE"
  # Default: STONE
  replace-block: STONE
  # [OPTIONAL] Permission required
  permission: sbr.user
  # [OPTIONAL]
  # Random o default regeneration
  # Whether the mined block will be regenerated in a random location in the region or in the same location.
  # Default: DEFAULT
  # Mode: RANDOM / DEFAULT
  mode: RANDOM
  # [REQUIRED] Time to wait until the mined block is replenished again (seconds).
  # This value will always be 200 if not specified or set to 0.
  # Default: 200
  delay: 200
  # [REQUIRED/OPTIONAL] Depending on the mode of use it is required or optional. If you use random regeneration,
  # you need to set a time to remove.
  # The amount of time to wait before regenerating the block back to a random location when it is not mined.
  # Default: 300
  timeToRemove: 300
  # [OPTIONAL] Drops mined items directly into the inventory
  # Default: false
  drop-inventory: true
  # [REQUIRED/OPTIONAL] Drops items as it would naturally, the option to set custom rewards would not work with this feature enabled of
  # course.
  # Default: false
  drop-naturally: true
  # [OPTIONAL] Enchantments and levels needed to mine a block. The IDs of the enchantments can be found in the following
  # link, the IDs change to the usual ones, which read carefully before putting any minecraft ID.
  # https://jd.papermc.io/paper/1.16/org/bukkit/enchantments/Enchantment.html
  # Default: Enchantments are not necessary to break blocks
  enchantments:
    - unbreaking;3
    - fortune;3
  # [OPTIONAL] Particles depend on each version, there are versions like 1.8 that do not have certain particles that
  # 1.13+ versions have.
  # Particles: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Particle.html
  # The amount if not specified will always be 500.
  # The speed if not specified will always be 1.
  # v1.13+ Colour (RGB) is only supported for colourable particles such as redstone
  # Default: No particles shall be released
  particle:
    name: REDSTONE
    amount: 1000
    speed: 1
    color:
      red: 224
      green: 128
      blue: 64
  # [OPTIONAL] The sound that can be used are listed on the following website.
  # https://jd.papermc.io/paper/1.16/org/bukkit/Sound.html
  # The volume if not specified will always be 1.0. Range: 0.0 -> 1.0
  # Default: There will be no sound when breaking a block
  sound:
    name: ITEM_BOTTLE_FILL
    volume: 1.0
  # [OPTIONAL]
  # Default: Vanilla display name to be used (material name)
  display-name: "&a&lRocky"
  # [OPTIONAL]
  # Default: Vanilla lore to be used (empty)
  lore:
    - "&cThis is a"
    - "&aDescription"
  # These options will only work if drop-naturally is false.
  custom-drop:
    # [OPTIONAL] Item that is dropped when the block is mined. If you do not want to give reward, simply do not set this
    # value or set it to empty.
    # Default: No items will be received when the block is broken
    reward: DIAMOND
    # Minimum and maximum amount to be given at random. If there is no reward set, these values will be ignored.
    # Defaul: 0
    min: 1
    max: 4
    # [OPTIONAL] Experience the player will receive. The player can receive 2 types of experience, experience as such or experience
    # in levels.
    # Default: No experience will be given
    # Type: exp / lvl
    exp:
      type: exp
      amount: 7
    # [OPTIONAL] Durability that will subtract from current
    durability: 1
  # [OPTIONAL] Tool for mining | This configuration can be used by the Vanilla or MMOItems tools. (See Vanilla example below)
  # In case of using MMOItems, you must specify the "TYPE" first and then the "ID" as shown in this example
  # In case of using Vanilla tools, you can put the name of the tool only or put another value as in the example which
  # would be the name to rename. It can also be broken by hand with "HAND"
  # Defaul: No tool is needed to break a block
  tool-required:
    mmoitems:
      - TOOL;STEEL_PICKAXE
      - SWORD;STORN_SWORD
      - HAND
  # [OPTIONAL] Execute commands per mined block. If you don't want to use this option, delete it or type [] after ":".
  # You can execute the commands as Console, Player and OP. Using commands as OP can be risky, so it is recommended to
  # use the console or player to a greater extent.
  # Default: No command will be executed
  commands:
    - '[CONSOLE] eco give %player% 15000'
    - '[PLAYER] help'
    - '[OP] eco give %player% 15000'

##############
## Vanilla ###
##############

GOLD_ORE:
  replace-block: BRICKS
  mode: RANDOM
  drop-inventory: false
  drop-naturally: true
  delay: 100
  timeToRemove: 500
  display-name: ""
  lore: []
  particle:
    name: CRIMSON_SPORE
    amount: 750
  custom-drop:
    reward: ""
    min: 1
    max: 4
    exp:
      type: lvl
      amount: 2
    durability: 3
  tool-required:
    default:
      - NETHERITE_PICKAXE;Netherite Pickaxe
      - IRON_PICKAXE
      - HAND
  commands:
    - '[CONSOLE] eco give %player% 15000'
    - '[PLAYER] help'
    - '[OP] eco give %player% 15000'

COAL_ORE:
  replace-block: DIORITE
  drop-naturally: true
  delay: 50
  particle:
    name: TOTEM
  tool-required:
    default:
      - HAND

NETHER_WART:
  replace-block: AIR
  permission: sbr.nether_wart
  delay: 50
  enchantments:
    - mending;1
  sound:
    name: ENTITY_ZOMBIFIED_PIGLIN_DEATH
  custom-drop:
    reward: NETHER_WART
    min: 32
    max: 64
    durability: 3
  tool-required:
    default:
      - HAND
```


  