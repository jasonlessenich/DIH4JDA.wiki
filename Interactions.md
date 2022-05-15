# Slash Commands

## Commands
DIH4JDA makes it quite easy to create Slash Commands.  
Just let your class extend the `SlashCommand` class, and you're basically ready to go.
Everything about the Command itself, like the `CommandData`, must be set in the constructor. 

```java
public class PingCommand extends SlashCommand {

    public PingCommand() {
        setType(ExecutableCommand.Type.GUILD); // optional, a default can be set using DIH4JDABuilder#setDefaultCommandType
        setCommandData(Commands.slash("ping", "Pong!"));
    }

    @Override
    public void execute(SlashCommandInteractionEvent event) {
        event.reply("Pong!").queue();
    }
```

### Subcommands
Adding a Subcommand is basically the same as adding a regular Slash Command. 
Let's say, we want two separate commands: `/fruits apple` and `/fruits banana`.

We achieve that by defining the main command, `fruits`, and setting the Subcommands's
classes.

```java
public class FruitsCommand extends SlashCommand {

    public FruitsCommand() {
        setCommandData(Commands.slash("fruits", "yum"));
        setSubcommands(AppleSubCommand.class, BananaSubCommand.class);
    }
```

Our Apple Sub Command Class should look like the following:

```java
public class AppleSubCommand extends SlashCommand.Subcommand {

    public AppleSubCommand() {
        setSubcommandData(new SubcommandData("apple", "yum"));
    }

    @Override
    public void execute(SlashCommandInteractionEvent event) {
        event.reply("Apple!").queue();
    }
}
```

TLDR; Subcommands work just like regular Slash commands.  
The only difference is, that a Subcommand must extend `SlashCommand.Subcommand` instead of `SlashCommand`. 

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

Where `fruits` would be the main Slash Command, the different colors, `red` and `yellow` the Subcommand Groups and the actual fruits, `apple`, `cherry`, `banana` & `pineapple` the Subcommands.

Thus, our class should look like this.

`/fruits`
```java
public class FruitsCommand extends SlashCommand {

    public FruitsCommand() {
        setCommandData(Commands.slash("fruits", "yum"));
        setSubcommandGroups(RedSubCommandGroup.class, YellowSubCommandGroup.class);
    }
}
```

`/fruits red`
```java
public class RedSubCommandGroup extends SlashCommand.SubcommandGroup {

    public RedSubCommandGroup() {
        setSubcommandGroupData(new SubcommandGroupData("red", "the fruit's color"));
        setSubcommands(AppleSubCommand.class, CherrySubCommand.class);
    }
}
```

`/fruits red apple`
```java
public class AppleSubCommand extends SlashCommand.Subcommand {

    public AppleSubCommand() {
        setSubcommandData(new SubcommandData("apple", "yum"));
    }

    @Override
    public void execute(SlashCommandInteractionEvent event) {
        event.reply("Apples are red!").queue();
    }
}
```

# Context Menu Commands

## Creating Context Commands
The process of creating Context Menu Commands is very similar to Slash Commands. First, you have to define what type of Context Command it is, by either extending `ContextCommand.User` or `ContextCommand.Message`. 

### User Context Menus
```java
public class PingContextMenu extends ContextCommand.User {

	public PingContextMenu() {
            setType(ExecutableCommand.Type.GUILD); // optional, a default can be set using DIH4JDABuilder#setDefaultCommandType
	    setCommandData(Commands.user("Ping"));
	}

	@Override
	public void execute(UserContextInteractionEvent event) {
	    event.reply("Pong!").queue();
	}
}
```

### Message Context Menus
```java
public class PingContextMenu extends ContextCommand.Message {

	public PingContextMenu() {
	    setCommandData(Commands.message("Ping"));
	}

	@Override
	public void execute(MessageContextInteractionEvent event) {
	    event.reply("Pong!").queue();
	}
}
```

# Auto Complete
To enable the Auto Complete handling, all that needs to be done is to implement the `AutoCompleteHandler` interface and set `enableAutoCompleteHandling()` in any executable command's constructor.

```java
public class PingCommand extends SlashCommand implements AutoCompleteHandler {

 public PingCommand() {
     setCommandData(Commands.slash("ping", "Ping someone")
        .addOption(OptionType.STRING, "user-id", "The user's id"));
     enableAutoCompleteHandling();
 }

[...]
```

This will execute this class's overridden `handleAutoComplete` method each time the `CommandAutoCompleteInteractionEvent` is fired for the corresponding command.

# Interaction Handlers
The Interaction Handlers work basically like the AutoComplete Handler. All that needs to be done is to extend the `ComponentHandler` class and set the Ids that should be handled in the constructor.

```java
public class TestHandler extends ComponentHandler {

     public TestHandler() {
         handleButtonIds("test-button");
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

Or combine that with a Slash Command: (`SlashCommand` extends the `ComponentHandler` class)

```java
public class TestCommand extends SlashCommand {

     public TestCommand() {
         setCommandData(Commands.slash("test", "test description"));
         handleButtonIds("test-button");
     }
 
    @Override
    public void execute(SlashCommandInteractionEvent event) {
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


