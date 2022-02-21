# Slash Commands

## Creating Slash Commands

### Commands
DIH4JDA makes it quite easy to create Slash Commands.  
Just let your class extend the `SlashCommand` class and if your command should run code on execution, implement `ISlashCommand`.  
Everything about the Command itself, like `CommandData` and `CommandPrivilege[]`'s, should be set in the constructor. 

```java
public class PingCommand extends GuildSlashCommand implements ISlashCommand {

    public PingCommand() {
        this.setCommandData(Commands.slash("ping", "Pong!"));
    }

    @Override
    public void handleSlashCommandInteraction(SlashCommandInteractionEvent event) {
        event.reply("Pong!").queue();
    }
```

### Subcommands
Adding a Subcommand is just like adding a regular Slash Command. 
Let's say, we want two separate commands, that look like the following:
`/fruits apple`
`/fruits banana`

We achieve that by defining the main command, `fruits`, and setting the Subcommands's
classes.

```java
public class FruitsCommand extends GuildSlashCommand {

    public FruitsCommand() {
        this.setCommandData(Commands.slash("fruits", "yum"));
        this.setSubcommandClasses(AppleSubCommand.class, BananaSubCommand.class);
    }
```

Our Apple Sub Command Class should look like the following:

```java
public class AppleSubCommand extends SlashSubcommand implements ISlashCommand {

    public AppleSubCommand() {
        this.setSubcommandData(new SubcommandData("apple", "yum"));
    }

    @Override
    public void handleSlashCommandInteraction(SlashCommandInteractionEvent event) {
        event.reply("Apple!").queue();
    }
}
```

Subcommands work just like regular Slash commands.  
The only difference is, that a Sub Command must implement `SlashSubCommand` instead of `SlashCommand`. 

### Subcommand Groups

Subcommand Groups are another possibility for nesting commands.
With Sub Command Groups, we could create a command structure like this:
```
fruits
├── red
│   ├── apple
│   └── cherry
└── yellow
    ├── banana
    └── pineapple
```

Where `fruits` would be the main Slash Command, the different colors, `red` and `yellow` the Sub Command Groups and the actual fruits, `apple`, `cherry`, `banana` & `pineapple` the Sub Commands.

Thus, our class should look like this.

`/fruits`
```java
public class FruitsCommand extends GuildSlashCommand {

    public FruitsCommand() {
        this.setCommandData(new CommandData("fruits", "yum"));
        this.setSubcommandGroupClasses(RedSubCommandGroup.class, YellowSubCommandGroup.class);
    }
}
```

`/fruits red`
```java
public class RedSubCommandGroup extends SlashSubcommandGroup {

    public RedSubCommandGroup() {
        setSubcommandGroupData(new SubcommandGroupData("red", "the fruit's color"));
        setSubcommandClasses(AppleSubCommand.class, CherrySubCommand.class);
    }
}
```

`/fruits red apple`
```java
public class AppleSubCommand extends SlashSubcommand implements ISlashCommand {

    public AppleSubCommand() {
        setSubcommandData(new SubcommandData("apple", "yum"));
    }

    @Override
    public void handleSlashCommandInteraction(SlashCommandInteractionEvent event) {
        event.reply("Apples are red! (Okay, there are green ones too.)").queue();
    }
}
```

## Slash Command Privileges
You can set Slash Command Privileges using the `setCommandPrivileges()` method in the Constructor like this:

```java
public PingContextMenu() {
    this.setCommandData(Commands.user("Ping"));
    this.setCommandPrivileges(CommandPrivilege.enableUser(690871346380537857L));
}
```
However, if you're using Guild Commands, you may need to have a Guild Object. But how do you get that?
Correct! Just put the Guild object into the Constructor's arguments and you're good to go! 

```java
public PingContextMenu(Guild guild) {
    this.setCommandData(Commands.user("Ping"));
    this.setCommandPrivileges(CommandPrivilege.disableRole(guild.getIdLong()), CommandPrivilege.enableUser(690871346380537857L));
}
```

# Context Menu Commands

## Creating Context Commands
Creating Context Menu Commands is very similar to Slash Commands. First, you have to define what type of Context Command it is, by either extending `GuildContextCommand` or `GlobalContextCommand`. If the command should be executed upon use, you must implement the `I{contextType}ContextCommand` interface.

### User Context Menus
```java
public class PingContextMenu extends GuildContextCommand implements IUserContextCommand {

	public PingContextMenu() {
		this.setCommandData(Commands.user("Ping"));
	}

	@Override
	public void handleUserContextInteraction(UserContextInteractionEvent event) {
		event.reply("Pong!").queue();
	}
}
```

### Message Context Menus
```java
public class PingContextMenu extends GuildContextCommand implements IMessageContextCommand {

	public PingContextMenu() {
		this.setCommandData(Commands.message("Ping"));
	}

	@Override
	public void handleMessageContextInteraction(MessageContextInteractionEvent event) {
		event.reply("Pong!").queue();
	}
}
```
