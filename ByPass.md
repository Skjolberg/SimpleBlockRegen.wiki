## Methods offered by the bypass

<p>Assuming SimpleBlockRegen is enabled on the server:</p>

```java
RegisteredServiceProvider<ByPassManagerImpl> rsp = getServer().getServicesManager().getRegistration(ByPassManagerImpl.class);
ByPassManagerImpl bypassManager = rsp.getProvider();
```

Once we have the provider, we just need to know how each method works, you can find it by [clicking here](https://github.com/Skjolberg/SimpleBlockRegenAPI/blob/master/src/main/java/net/shibacraft/simpleblockregen/api/bypass/ByPassManagerImpl.java)

![](https://i.gyazo.com/1cde74d91011481645a19bf9e2ac0281.png)