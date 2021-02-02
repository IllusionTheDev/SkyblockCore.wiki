**Spigot**:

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

**Bungee**:

There is no Bungee Command API (yet?) 