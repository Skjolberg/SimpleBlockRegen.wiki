#### Follow the steps below to create a region:

1. Create the region with a wooden axe by selecting the lowest and highest point for the region. (You may also use /sbr pos1|pos2)
2. Use the following command to create the region: `/sbr region set <region name>`
3. Set the block and its options in BlockList.yml (This block will be the one that can be mined in the region you just created).
4. By default you can break all blocks of BlockList.yml in each region, if you want to be able to break only certain blocks you must execute the following command: `/sbr region mode <mode> <region>` (you can choose whitelist mode and right-click with a wooden shovel on the existing blocks of BlockList.yml that are in the created region, if you select other blocks that are not in BlockList.yml, they will be ignored and will not be added)