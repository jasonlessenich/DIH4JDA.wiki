# Slash Commands

## Commands
DIH4JDA makes it quite easy to create Slash Commands.  
Just let your class extend the `SlashCommand` class and if your command should run code on execution, implement `ISlashCommand`.  
Everything about the Command itself, like `CommandData` and `CommandPrivilege[]`'s, should be set in the constructor. 

```java
public class PingCommand extends SlashCommand implements ISlashCommand {

    public PingCommand() {
        setCommandData(new CommandData("ping", "Pong!"));
    }

    @Override
    public void handleSlash(SlashCommandEvent event) {
        event.reply("Pong!").queue();
    }
```

## Sub Commands
Adding a Sub Command is just like adding a regular Slash Command. 
Let's say, we want two separate commands, that look like this:
`/fruits apple`
`/fruits banana`

We do that, by defining the main command, `fruits`, and adding the Sub Commands's
classes.

```java
public class FruitsCommand extends SlashCommand {

    public FruitsCommand() {
        setCommandData(new CommandData("fruits", "yum"));
        setSubCommandClasses(new Class[]{AppleSubCommand.class, BananaSubCommand.class});
    }
```

Our Apple Sub Command Class should look like the following:

```java
public class AppleSubCommand extends SlashSubCommand implements ISlashCommand {

    public AppleSubCommand() {
        setSubCommandData(new SubcommandData("apple", "yum"));
    }

    @Override
    public void handleSlash(SlashCommandEvent event) {
        event.reply("Apple!").queue();
    }
}
```

Sub Commands work just like regular Slash commands.  
The only difference is, that a Sub Command must implement `SlashSubCommand` instead of `SlashCommand`. 

## Sub Command Groups

Sub Command Groups are another possibility of nesting commands.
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
        setCommandData(new CommandData("fruits", "yum"));
        setSubCommandGroupClasses(new Class[]{RedSubCommandGroup.class, YellowSubCommandGroup.class});
    }
}
```

`/fruits red`
```java
public class RedSubCommandGroup extends SlashSubCommandGroup {

    public RedSubCommandGroup() {
        setSubCommandGroupData(new SubcommandGroupData("red", "the fruit's color"));
        setSubCommandClasses(new Class[]{AppleSubCommand.class, CherrySubCommand.class});
    }
}
```

`/fruits red apple`
```java
public class AppleSubCommand extends SlashSubCommand implements ISlashCommand {

    public AppleSubCommand() {
        setSubCommandData(new SubcommandData("apple", "yum"));
    }

    @Override
    public void handleSlash(SlashCommandEvent event) {
        event.reply("Apples are red! (Okay, there are green ones too.)").queue();
    }
}
```

# Message Interactions

## Buttons
soonTM

## Selection Menus
soonTM

# Context Menu Interactions
On hold until JDA releases support for Context Menus.

# Modal/Form Interactions
On hold until JDA releases support for Modal/Forms.