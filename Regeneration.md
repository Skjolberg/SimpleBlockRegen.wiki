## Methods offered by the regeneration

<p>Assuming SimpleBlockRegen is enabled on the server:</p>

```java
RegisteredServiceProvider<RegenerationManagerImpl> rsp = getServer().getServicesManager().getRegistration(RegenerationManagerImpl.class);
RegenerationManagerImpl regenerationManager = rsp.getProvider();
```

Once we have the provider, we just need to know how each method works, you can find it by [clicking here](https://github.com/Skjolberg/SimpleBlockRegenAPI/blob/master/src/main/java/net/shibacraft/simpleblockregen/api/regeneration/RegenerationManagerImpl.java)

![](https://i.gyazo.com/33091306f1e5b622a5f3fbe585053c60.png)