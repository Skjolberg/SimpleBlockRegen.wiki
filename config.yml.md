<table role="table">
<thead>
<tr>
<th>Function</th>
<th>Description</th>
<th>Default Value</th>
</tr>
</thead>
<tbody>
<tr>
<td>Check-Updates</td>
<td>It does not consume server resources, it is only started at server startup, once the server is started this is ignored.</td>
<td>TRUE</td>
</tr>
<tr>
<td>Worlds</td>
<td>Whitelist - Enabled worlds for SimpleBlockRegen</td>
<td>
<p>- mine</p>
<p>- world</p>
</td>
</tr>
<tr>
<td>Disable-Other-Break</td>
<td>This feature allows you to not depend on any plugins other than SimpleBlockRegen. It will only depend on the enabled worlds, if you enable this option you must have a dedicated world for mining only. The breakable blocks will be the ones in BlockList.yml</td>
<td>FALSE</td>
</tr>
<tr>
<td>Disable-Other-Break-Region</td>
<td>If you want to cancel all the other broken blocks created in the SimpleBlockRegen region. It is normal to have this function set to true</td>
<td>TRUE</td>
</tr>
<tr>
<td>WorldGuard</td>
<td>Will respect WorldGuard protected areas</td>
<td>TRUE</td>
</tr>
<tr>
<td>Regions</td>
<td>Enabling regions created by SimpleBlockRegen (WorldGuard Required)</td>
<td>TRUE</td>
</tr>
<tr>
<td>ProtectionStones</td>
<td>Will respect ProtectionStones protected areas. ProtectionStones is based on WorldGuard, which means that if WorldGuard is set to "true" then the ProtectionStones option will "true" always. In case WorldGuard is "false", you can toggle this option between "false" and "true".</td>
<td>FALSE</td>
</tr>
<tr>
<td>MMOItems</td>
<td>Enable only if MMOItems is used and you use MMOItems tools, otherwise disable it</td>
<td>FALSE</td>
</tr>
</tbody>
</table>