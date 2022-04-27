# Slash Commands

## Commands
DIH4JDA makes it quite easy to create Slash Commands.  
Just let your class extend the `SlashCommand` class, and you're basically ready to go.
Everything about the Command itself, like the `CommandData` and `CommandPrivilege`s, must be set in the constructor. 

```java
public class PingCommand extends GuildSlashCommand {

    public PingCommand() {
        setCommandData(Commands.slash("ping", "Pong!"));
    }

    @Override
    public void handleSlashCommand(SlashCommandInteractionEvent event) {
        event.reply("Pong!").queue();
    }
```

### Subcommands
Adding a Subcommand is basically the same as adding a regular Slash Command. 
Let's say, we want two separate commands: `/fruits apple` and `/fruits banana`.

We achieve that by defining the main command, `fruits`, and setting the Subcommands's
classes.

```java
public class FruitsCommand extends GuildSlashCommand {

    public FruitsCommand() {
        setCommandData(Commands.slash("fruits", "yum"));
        setSubcommands(AppleSubCommand.class, BananaSubCommand.class);
    }
```

Our Apple Sub Command Class should look like the following:

```java
public class AppleSubCommand extends Subcommand {

    public AppleSubCommand() {
        setSubcommandData(new SubcommandData("apple", "yum"));
    }

    @Override
    public void handleSlashCommand(SlashCommandInteractionEvent event) {
        event.reply("Apple!").queue();
    }
}
```

TLDR; Subcommands work just like regular Slash commands.  
The only difference is, that a Subcommand must extend `Subcommand` instead of `SlashCommand`. 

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
        setCommandData(Commands.slash("fruits", "yum"));
        setSubcommandGroups(RedSubCommandGroup.class, YellowSubCommandGroup.class);
    }
}
```

`/fruits red`
```java
public class RedSubCommandGroup extends SubcommandGroup {

    public RedSubCommandGroup() {
        setSubcommandGroupData(new SubcommandGroupData("red", "the fruit's color"));
        setSubcommands(AppleSubCommand.class, CherrySubCommand.class);
    }
}
```

`/fruits red apple`
```java
public class AppleSubCommand extends Subcommand {

    public AppleSubCommand() {
        setSubcommandData(new SubcommandData("apple", "yum"));
    }

    @Override
    public void handleSlashCommand(SlashCommandInteractionEvent event) {
        event.reply("Apples are red!").queue();
    }
}
```

## Slash Command Privileges
You can set Slash Command Privileges using the `setCommandPrivileges()` method in the Constructor like this:

```java
public PingCommand() {
    setCommandData(Commands.slash("ping", "Pong!"));
    setCommandPrivileges(CommandPrivilege.enableUser(690871346380537857L));
}
```
However, if you're using Guild Commands, you may need to have a Guild Object. But how do you get that?
Correct! Just put the Guild object into the Constructor's arguments, and you're good to go! 

```java
public PingCommand(Guild guild) {
    setCommandData(Commands.slash("ping", "Pong!"));
    setCommandPrivileges(CommandPrivilege.disableRole(guild.getIdLong()), CommandPrivilege.enableUser(690871346380537857L));
}
```

# Context Menu Commands

## Creating Context Commands
Creating Context Menu Commands are very similar to Slash Commands. First, you have to define what type of Context Command it is, by either extending `GuildContextCommand` or `GlobalContextCommand`. If the command should be executed upon use, you must implement the `I{contextType}ContextCommand` interface.

### User Context Menus
```java
public class PingContextMenu extends GuildContextCommand implements UserContextCommand {

	public PingContextMenu() {
	    setCommandData(Commands.user("Ping"));
	}

	@Override
	public void handleUserContextInteraction(UserContextInteractionEvent event) {
	    event.reply("Pong!").queue();
	}
}
```

### Message Context Menus
```java
public class PingContextMenu extends GuildContextCommand implements MessageContextCommand {

	public PingContextMenu() {
	    setCommandData(Commands.message("Ping"));
	}

	@Override
	public void handleMessageContextInteraction(MessageContextInteractionEvent event) {
	    event.reply("Pong!").queue();
	}
}
```

# Auto Complete
To enable the Auto Complete handling, all that needs to be done is to implement the `AutoCompleteHandler` interface and set `enableAutoCompleteHandling()` in any executable command's constructor.

```java
public class PingCommand extends GuildSlashCommand implements AutoCompleteHandler {

 public PingCommand() {
     setCommandData(Commands.slash("ping", "Ping someone")
        .addOption(OptionType.STRING, "user-id", "The user's id"));
     enableAutoCompleteHandling();
 }

[...]
```

This will execute this class's overridden `handleAutoComplete` method each time the `CommandAutoCompleteInteractionEvent` is fired for the corresponding command.

# Interaction Handlers
The Interaction Handlers work basically like the Auto Complete Handler. All that needs to be done is implement the desired interface (ButtonHandler, SelectMenuHandler or ModalHandler) and set the ids that should be handled in the constructor.

```java
public class TestCommand extends GuildSlashCommand implements ButtonHandler {

     public TestCommand(Guild guild) {
         setCommandData(Commands.slash("test", "test description"));
         handleButtonIds("test-button");
     }
 
    @Override
    public void handleSlashCommand(SlashCommandInteractionEvent event) {
        event.reply("test")
            .addActionRow(
 	        Button.secondary(ComponentIdBuilder.build("test-button", 1), "Click me!"),
 		Button.secondary(ComponentIdBuilder.build("test-button", 2), "NO! Click me!")
            ).queue();
    }

     @Override
     public void handleButton(ButtonInteractionEvent event, Button button) {
         String[] id = ComponentIdBuilder.split(button.getId());
 	 String content = "";
 	 switch (id[1]) {
 	     case "1": content = "Thanks for not clicking the other button! :)"; break;
 	     case "2": content = "Phew, thanks for clicking me..."; break;
         }
 	 event.reply(content).queue();
    }
 }
```

As seen in the example above, this will handle all set identifiers in the `handle[...]` method.
It is recommended to use the `ComponentIdBuilder#build` method for consistent component-id building.


