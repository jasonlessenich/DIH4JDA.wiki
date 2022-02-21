# Importing the Project

## Maven

Add the [JitPack](https://jitpack.io/) repository to your `pom.xml`
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Add the dependency (Make sure to replace `${DIH4JDA_VERSION}` with the latest version)
```xml
<dependency> 
    <groupId>com.github.DynxstyGIT</groupId> 
    <artifactId>DIH4JDA</artifactId> 
    <version>${DIH4JDA_VERSION}</version> 
</dependency>
```

## Gradle

Add the [JitPack](https://jitpack.io/) repository to your `build.gradle`
```gradle
repositories { 
    [...]
    maven { url 'https://jitpack.io' } 
}
```

Add the dependency (Make sure to replace `${DIH4JDA_VERSION}` with the latest version)
```gradle
dependencies {
    [...]
    implementation 'com.github.DynxstyGIT:DIH4JDA:${DIH4JDA_VERSION}'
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