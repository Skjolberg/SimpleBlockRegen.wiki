## Methods offered by the blocklist

<p>Assuming SimpleBlockRegen is enabled on the server:</p>

```java
RegisteredServiceProvider<BlockListManagerImpl> rsp = getServer().getServicesManager().getRegistration(BlockListManagerImpl.class);
BlockListManagerImpl blocklistManager= rsp.getProvider();
```

Once we have the provider, we just need to know how each method works, you can find it by [clicking here](https://github.com/Skjolberg/SimpleBlockRegenAPI/blob/master/src/main/java/net/shibacraft/simpleblockregen/api/blocklist/BlockListManagerImpl.java)

![](https://i.gyazo.com/2b6a4232254c03459eb5a2ccbb4faf6f.png)