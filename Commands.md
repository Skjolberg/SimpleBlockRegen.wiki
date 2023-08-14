Commands available for use with SimpleBlockRegen.

Arguments are required or optional, depending on the character:
- Optional: []
- Required: <>
- There are several options that can be used in this argument: /


## Commands:

`- sbr bypass`
<p>Allows you to break and place blocks in a region. (If a block is regenerating and is removed, it is deleted from the regeneration.</p>

***

`- sbr dump`
<p>Run a dump with plugin and server information to analyze errors (this is to facilitate support if required).</p>

***

`- sbr region list <page>`
<p>Displays existing regions</p>

***

`- sbr region mode <mode> <region>`
<p>Sets the mode of the region</p>
<p>* DEFAULT: All blocks in BlockList.yml will be mined in the region</p>
<p>* WHITELIST: Only added blocks can be mined</p>
<p>* BLACKLIST: Blocks on this list may not be mined</p>
To add or remove blocks you can use a wooden shovel to hit the blocks in the region.

***

`- sbr region set/remove <region>`
<p>Establish a region</p>

***

`- sbr region pos1/pos2`
<p>Sets the selection of the region to be created</p>

***

`- sbr reload`
<p>Reload the plugin</p>

***

`- sbr stats total`
<p>Gets the total number of mined blocks in regions where SBR operates.</p>

***

`- sbr purge blocks`
<p>Delete old blocks from storage that are no longer in BlockList.yml</p>

***

`- sbr purge players <days>`
<p>Delete the data of players who have not logged in for (x) days.</p>

***

`- sbr terminate`
<p>Complete the current block regeneration.</p>

