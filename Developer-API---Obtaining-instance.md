Obtaining the Skyblock instance (Spigot)

```java
private SkyblockPlugin getSkyblock() {
    return (SkyblockPlugin) Bukkit.getPluginManager().getPlugin("Skyblock");
}
```

Obtaining the Skyblock instance (Bungee)

```java
private SkyblockBungeePlugin getSkyblock() {
    return (SkyblockBungeePlugin) getProxy().getPluginManager().getPlugin("SkyblockBungee");
}
```

