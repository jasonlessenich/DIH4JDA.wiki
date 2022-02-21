# Slash Commands

## Creating Slash Commands

### Commands
DIH4JDA makes it quite easy to create Slash Commands.  
Just let your class extend the `SlashCommand` class and if your command should run code on execution, implement `ISlashCommand`.  
Everything about the Command itself, like `CommandData` and `CommandPrivilege[]`'s, should be set in the constructor. 

```java
public class PingCommand extends SlashCommand implements ISlashCommand {

    public PingCommand() {
        this.setCommandData(Commands.slash("ping", "Pong!"));
        this.setType(SlashCommandType.GUILD);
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
public class FruitsCommand extends SlashCommand {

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
public class FruitsCommand extends SlashCommand {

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
soonTm

# Context Menu Commands

## Creating Context Menu Commands
soonTm