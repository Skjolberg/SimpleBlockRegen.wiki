There are 2 types of configurations per block, the configuration is the same but only the tool required when mining changes, below you can see the difference between one use or the other.

It is as simple as for MMOitems you enter the tool TYPE and followed with ";" you write the ID. 

In case of using Vanilla tools you can add only the tool or put followed by ";" any name that will be shown in the message that shows the user when needing a tool.

![MMOItems](https://shibacraft.net/img/SimpleBlockRegen/MMOItems2.png)
![Vanilla](https://shibacraft.net/img/SimpleBlockRegen/Vanilla2.png)

```
NETHER_WART:
  replace-block: AIR
  delay: 50
  custom-drop:
    reward: NETHER_WART
    min: 32
    max: 64
  tool-required:
    default:
      - HAND
```


  