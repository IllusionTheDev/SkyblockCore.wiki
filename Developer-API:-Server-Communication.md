When you need to do any communication between an instance and a proxy, or between proxies, it is suggested that you use the Packet system built-in to SkyblockCore.

Each packet has its own Identifier, which should be registered on the PacketManager class.
Let's say you want to make a packet sent from the Proxy, to the Instance.

```java
@Getter
public class WhateverMyPacketIs extends ProxyToServerPacket {

    private static final String PROXY_ID = ProxyServer.getInstance().getName(); // Proxy ID

    private final int someData; // Some data stored in the packet

    public WhateverMyPacketIs(byte[] bytes) { // Used when reading
        super(bytes);

        someData = readInt(); // Read the data
    }

    public WhateverMyPacketIs(String targetServer, int someData) {
        super(PROXY_ID, targetServer); // Write Proxy ID, along with the target server

        this.someData = someData; // Set internal data

        writeInt(someData); // Serialize the custom data
    } 
}
```

Before creating the packet, it must be registered, it is as simple as:

//                            ID     Class
`PacketManager.registerPacket(0xFF, WhateverMyPacketIs.class);`

And to send the packet (bungee way)

```java
SkyblockBungeePlugin plugin = ...;
ProxiedPlayer player = ...;

PacketManager packetManager = plugin.getPacketManager();
String server = player.getServer().getInfo().getName();

WhateverMyPacketIs packet = new WhateverMyPacketIs(server, 32); // Custom data (payload) is 32 on this example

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
PacketDirection direction = PacketDirection.INSTANCE_TO_PROXY; // Available types: INSTANCE_TO_PROXY, PROXY_TO_INSTANCE, PROXY_TO_PROXY
PacketProcessor receiver = new PacketReceiver();

packetManager.registerProcessor(direction, receiver);
```
Keep in mind you shouldn't store any Bukkit / Bungee specific data, as it is likely to cause NoClassDefFoundException errors when transferring.
