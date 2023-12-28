In case of using Vanilla tools you can add only the tool or put followed by ";" any name that will be displayed in the message that shows the user when he needs a tool. In the case of MMOItems it is the same, you must set the tool ID, and you can add a custom name that will be displayed in the messages.

[REQUIRED]: Means that this option is required for it to work.
[OPTIONAL]: Means that it does not matter if any value is not specified in this option, it can be ignored and not set.

```yaml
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
  # [OPTIONAL] The age of the block (growth)
  # Placing: Age at which the block is to be established
  # Breaking: Age at which the block can be broken
  # This only works with crops. (WHEAT, POTATOES, CARROTS, PUMPKIN_STEM, MELON_STEM...)
  # Remember that the names depend on the version of Minecraft you are using.
  # Block ages: https://minecraft.fandom.com/wiki/Block_states
  # If it is set in a block that does not grow, it will be ignored.
  # This function is tricky if used with the random mode, a problem that can happen is that you set a "timeToRemove" of
  # 30 seconds, a "placing" of 0 and a "breaking" of 7, this would always be regenerating in a random location because
  # in 30 seconds the crop does not grow from 0 to 7. There are also other problems that can occur, the optimal and
  # recommended function is to use it with the default mode.
  # Default: 0
  age:
    placing: 0
    breaking: 7
  # [REQUIRED/OPTIONAL] Depending on the mode of use it is required or optional. If you use random regeneration,
  # you need to set a time to remove.
  # The amount of time to wait before regenerating the block back to a random location when it is not mined.
  # Default: 300
  timeToRemove: 300
  # [OPTIONAL] Drops mined items directly into the inventory
  # Default: false
  drop-inventory: true
  # [REQUIRED/OPTIONAL] Drops items as it would naturally
  # Default: false
  drop-naturally: true
  # [OPTIONAL] It works for both naturally and custom dropped items.
  # Default: false
  glow: true
  # [OPTIONAL] Enchantments and levels needed to mine a block. The IDs of the enchantments can be found in the following
  # link, the IDs change to the usual ones, which read carefully before putting any minecraft ID.
  # https://jd.papermc.io/paper/1.16/org/bukkit/enchantments/Enchantment.html
  # Default: Enchantments are not necessary to break blocks
  enchantments:
    - DURABILITY;3
    - LOOT_BONUS_BLOCKS;3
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
  # Custom options
  custom-drop:
    # [OPTIONAL] Item that is dropped when the block is mined. If you do not want to give reward, simply do not set this
    # value or set it to empty.
    # Default: No items will con decimales para una mejor presiciónbe received when the block is broken
    reward: DIAMOND
    # Minimum and maximum amount to be given at random. If there is no reward set, these values will be ignored.
    # Default: 0
    min: 1
    max: 4
    # [OPTIONAL] Probability of the item being dropped (0.00 to 1.00, with decimals for better accuracy)
    # If you want only natural drop, you should set this option to 0 to ignore custom dropping.
    # Default: 1.00
    probability: 0.06
    # [OPTIONAL] Experience the player will receive. The player can receive 2 types of experience, experience as such or experience
    # in levels.
    # Default: No experience will be given
    # Type: exp / lvl
    # Probability: Probability of the exp being dropped (0.00 to 1.00, with decimals for better accuracy)
    # If the probability is not established, it will always be 1.00 = 100%
    exp:
      type: exp
      amount: 7
      probability: 0.74
    # [OPTIONAL] Durability that will subtract from current
    durability: 1
  # [OPTIONAL] Tool for mining | This configuration can be used by the Vanilla or MMOItems tools.
  # Add the ID of the tool either from Vanilla or MMOItems and followed by ";" put a custom name that will be shown in
  # messages to the player, it is not necessary to put a custom name, in case it is not put the ID will be shown to the player.
  # Default: No tool is needed to break a block
  tool-required:
    - STEEL_PICKAXE;Steel Pickaxe
    - STORN_SWORD
    - HAND
  # [OPTIONAL] Execute commands per mined block. If you don't want to use this option, delete it or type [] after ":".
  # You can execute the commands as Console, Player and OP. Using commands as OP can be risky, so it is recommended to
  # use the console or player to a greater extent.
  # Default: No command will be executed
  commands:
    - '[CONSOLE] say Player %player% will be rewarded with 15000$'
    - '[PLAYER] help'
    - '[OP] eco give %player% 15000'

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
    probability: 0.87
    exp:
      type: lvl
      amount: 2
    durability: 3
  tool-required:
    - NETHERITE_PICKAXE;Netherite Pickaxe
    - IRON_PICKAXE
    - HAND
  commands:
    - '[CONSOLE] say Player %player% will be rewarded with 15000$'
    - '[PLAYER] help'
    - '[OP] eco give %player% 15000'

COAL_ORE:
  replace-block: ANDESITE
  drop-naturally: true
  delay: 50
  particle:
    name: TOTEM
  commands:
    - '0.25;[CONSOLE] say Player %player% will be rewarded with 15000$'
    - '0.25;[CONSOLE] eco give %player% 15000'
    - '[CONSOLE] say Block mined!'

WHEAT:
  replace-block: AIR
  drop-naturally: true
  delay: 3
  age:
    placing: 0
    breaking: 7

MELON_STEM:
  replace-block: AIR
  delay: 30
  enchantments:
    - LOOT_BONUS_BLOCKS;1
  custom-drop:
    reward: DIORITE
    min: 4
    max: 8
    probability: 0.67
    durability: 3
  tool-required:
    - DIAMOND_PICKAXE
```


  