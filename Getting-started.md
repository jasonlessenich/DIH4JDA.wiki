# Importing the Project

You will need to add this project as a dependency, as well as [JDA](https://github.com/DV8FromTheWorld/JDA), [Lombok](https://projectlombok.org/)
and Reflections.

With Maven:
```maven
soonTM
```

With Gradle:
```gradle
dependencies {
    [...]
    implementation 'com.dynxsty:dih4jda:${DIH4JDA_VERSION}'
    implementation 'org.reflections:reflections:0.10.2'
    implementation 'net.dv8tion:JDA:4.3.0_347'

    // This may be removed in a future release
    compileOnly 'org.projectlombok:lombok:1.18.20'
    annotationProcessor 'org.projectlombok:lombok:1.18.22'
    testCompileOnly 'org.projectlombok:lombok:1.18.22'
    testAnnotationProcessor 'org.projectlombok:lombok:1.18.20'
}
```

# Creating a new DIH4JDA instance
Creating a new DIH4JDA instance is as easy as it should be.
```java
DIH4JDA dih4JDA = new DIH4JDABuilder()
        .setCommandType(SlashCommandType.GUILD) // Choose if either your commands should be global or per-guild. (last one preferred for smaller bots)
        .setCommandsPackage("com.dynxsty.superawesomebot.commands") // The main package where all your commands are in.
        .setJDA(jda) // Your JDA instance
        .build();
```

Upon calling `.build();`, the bot will register all commands (Classes, that extend the `SlashCommands` class) that are in the given `commandsPackage`.