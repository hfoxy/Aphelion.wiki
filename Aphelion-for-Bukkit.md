## Setting up the framework
Setting up Aphelion for Bukkit is quite simple, all you need to do is create a new AphelionBukkit using the plugin instance.

```
package my.cool.plugin;

import me.hfox.apehlion.bukkit.AphelionBukkit;

public MyCoolPlugin extends JavaPlugin {

    private ApehlionBukkit aphelion;

    @Override
    public void onEnable() {
        aphelion = new AphelionBukkit(this);
    }

}
```

## Creating Commands
There are 2 ways to create commands, through static methods and through classes.

### Static Methods
```
package my.cool.plugin;

import org.bukkit.command.CommandSender;
import me.hfox.aphelion.command.CommandContext;
import me.hfox.aphelion.command.annotations.Command;
import me.hfox.aphelion.command.annotations.CommandPermission;

public class MyCommand {

    @Command(aliases = {"my-command", "mc"}, description = "Says your name", usage = "[user]", max = 1)
    @CommandPermission("mycoolplugin.my-command")
    public static void stop(CommandSender sender, CommandContext args) throws CommandException {
        // command goes here
    }

}
```

To register this command, you will need to add `aphelion.registerCommand(MyCommand.class);`

**Advantages**
* Uses annotations to help making commands easier, such as minimum and maximum argument lengths
* Allows you to use the global permissions system to prevent users from using commands they don't have permission to use
* Can add multiple commands per class

**Disadvantages**
* Can't add "custom" commands without making modifications to the source code

### Class-based commands
```
package my.cool.plugin;

package me.hfox.aphelion.bukkit.command;

import me.hfox.aphelion.command.CommandContext;
import me.hfox.aphelion.exception.CommandException;
import org.bukkit.Bukkit;
import org.bukkit.command.CommandSender;

public class TestCommand implements BukkitCommandHandler {

    @Override
    public String[] getAliases() {
        return new String[]{"test"};
    }

    @Override
    public String getDescription() {
        return "Test command for testing!";
    }

    @Override
    public String getUsage() {
        return "[player]";
    }

    @Override
    public void handle(CommandSender sender, CommandContext<CommandSender> context) throws Exception {
        CommandSender send = sender;
        if (context.length() == 1) {
            send = Bukkit.getPlayer(context.getString(0));
        }
        
        if (send == null) {
            throw new CommandException("Player not found!");
        }
        
        send.sendMessage("test");
    }
    
}
```

To register this command, you will need to add `aphelion.registerCommand(new TestCommand());`

**Advantages**
* Allows you to create custom commands through creating new objects

**Disadvantages**
* More complex to setup
* Requires 1 class for each command