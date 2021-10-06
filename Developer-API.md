## Obtaining instance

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
<hr>

## Registering custom command

### Spigot:

This is an example on how to implement a /is help command

```java
public class MyHelpCommand implements SkyblockCommand {

    @Override
    public String getIdentifier() {
        return "island.help";
    }

    @Override
    public void execute(CommandSender sender, String... args) {
        sender.sendMessage("This is a help message!");
    }

}
```
Now to register the command

```java
skyblock.getCommandManager().register(new MyHelpCommand());
```
### Bungee:

There is no Bungee Command API (yet?)

<hr>

## Server Communication

When you need to do any communication between an instance and a proxy, or between proxies, it is suggested that you use the Packet system built-in to SkyblockCore.

Each packet has its own Identifier, which should be registered on the PacketManager class. Let's say you want to make a packet sent from the Proxy, to the Instance.

```java
@Getter
public class WhateverMyPacketIs extends ProxyToServerPacket {

    private final int someData; // Some data stored in the packet

    public WhateverMyPacketIs(byte[] bytes) { // Used when reading
        super(bytes);

        someData = readInt(); // Read the data
    }

    public WhateverMyPacketIs(String proxyId, String targetServer, int someData) {
        super(proxyId, targetServer); // Write Proxy ID, along with the target server

        this.someData = someData; // Set internal data

        writeInt(someData); // Serialize the custom data
    } 
}
```
Before creating the packet, it must be registered, it is as simple as:

// ID Class `PacketManager.registerPacket(0xFF, WhateverMyPacketIs.class);`

And to send the packet (bungee way)

```java
SkyblockBungeePlugin plugin = ...;
ProxiedPlayer player = ...;

PacketManager packetManager = plugin.getPacketManager();
String server = player.getServer().getInfo().getName();

WhateverMyPacketIs packet = new WhateverMyPacketIs(ProxyServer.getInstance().getName(), server, 32); // Custom data (payload) is 32 on this example

packetManager.send(packet);
```

Now, to listen to an incoming packet, you need to register the listener on the packet manager:

```java
PacketManager packetManager = ...;

packetManager.subscribe(WhateverMyPacketIs.class, new PacketHandler<WhateverMyPacketIs>() {

    @Override
    public void onSend(WhateverMyPacketIs packet) {
        // Called when sending the packet
    }

    @Override
    public void onReceive(WhateverMyPacketIs packet) {
        Bukkit.broadcastMessage("Received payload " + packet.getSomeData());
    }

});
```

Let's say you want to implement a custom packet messaging service, such as RabbitMQ

```java
public class PacketReceiver implements PacketProcessor {

    @Override
    public void send(Packet packet) {
        byte[] bytes = packet.getAllBytes();
        // ...
    }

    public void onReceive(byte[] array) { // Not part of PacketProcessor, Just use your messaging API
        PacketManager packetManager = ...;
        packetManager.read(array);
    }

}
```

And to register

```java
PacketManager packetManager = ...;
PacketDirection direction = PacketDirection.PROXY_TO_PROXY; // Available types: INSTANCE_TO_PROXY, PROXY_TO_INSTANCE, PROXY_TO_PROXY
PacketProcessor receiver = new PacketReceiver();

packetManager.registerProcessor(direction, receiver);
```

Keep in mind you shouldn't store any Bukkit / Bungee specific data, as it is likely to cause NoClassDefFoundException errors when transferring.

<hr>

## Useful methods for Developers

These methods are included on the base SkyblockCore project and are free for any developer to grab:

* ItemStack conversion to base64 -> [here](https://github.com/IllusionTheDev/SkyblockCore/blob/master/src/main/java/me/illusion/skyblockcore/spigot/sql/serialized/SerializedItemStackArray.java)

* Empty world generation -> [here](https://github.com/IllusionTheDev/SkyblockCore/blob/master/src/main/java/me/illusion/skyblockcore/spigot/island/world/EmptyWorldGenerator.java)

* Spigot plugin downloader -> [here](https://github.com/IllusionTheDev/SkyblockCore/blob/master/src/main/java/me/illusion/skyblockcore/shared/updating/Updater.java)

* MongoDB, MySQL and SQLite storage examples -> [here](https://github.com/IllusionTheDev/SkyblockCore/tree/master/src/main/java/me/illusion/skyblockcore/shared/storage)

* Usage of .mca files to paste data quickly on unloaded worlds -> [here](https://github.com/IllusionTheDev/SkyblockCore/blob/master/src/main/java/me/illusion/skyblockcore/spigot/pasting/handler/DefaultHandler.java)
