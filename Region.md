## Methods offered by the region

<p>Assuming SimpleBlockRegen is enabled on the server:</p>

```java
RegisteredServiceProvider<RegionManagerImpl> rsp = getServer().getServicesManager().getRegistration(RegionManagerImpl.class);
RegionManagerImpl regionManager = rsp.getProvider();
```

Once we have the provider, we just need to know how each method works, you can find it by [clicking here](https://github.com/Skjolberg/SimpleBlockRegenAPI/blob/master/src/main/java/net/shibacraft/simpleblockregen/api/region/RegionManagerImpl.java)

![](https://i.gyazo.com/a4f6a24d4d9be4ba8b66d9fe030a51e5.png)