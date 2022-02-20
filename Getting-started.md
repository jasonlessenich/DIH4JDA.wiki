# Importing the Project

You will need to add this project as a dependency, as well as [JDA](https://github.com/DV8FromTheWorld/JDA), 
and Reflections.

## Maven
## Maven
```xml
<dependency> 
    <groupId>com.github.DynxstyGIT</groupId> 
    <artifactId>DIH4JDA</artifactId> 
    <version>${DIH4JDA_VERSION}</version> 
</dependency>
```

## Gradle
```gradle
plugins {
    id 'java'
    maven { url 'https://jitpack.io' }
}

dependencies {
    [...]
    implementation 'com.github.DynxstyGIT:DIH4JDA:${DIH4JDA_VERSION}'
    implementation 'org.reflections:reflections:0.10.2'
    implementation 'net.dv8tion:JDA:5.0.0-alpha.5'
}
```

# Creating a new DIH4JDA instance
Creating a new DIH4JDA instance is as easy as it should be.
```java
DIH4JDA dih4JDA = DIH4JDABuilder
        .setJDA(jda) // Your JDA instance
        .setCommandsPackage("com.dynxsty.superawesomebot.commands") // The main package where all your commands are in.
        .build();
```

Upon calling `.build();`, the bot will register all commands (Classes, that extend the `SlashCommands` class) that are in the given `commandsPackage`.