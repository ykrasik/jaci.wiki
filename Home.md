# What is Jaci?
Java Annotation Command Interface.  
Jaci generates User Interfaces (CLI/GUI) from annotated methods, which can then be embedded into your application.  
The library tries to be as UI-platform independent as possible, only requiring a thin integration layer for each UI-platform.

# What is Jaci for?
Jaci is geared towards 2 things:

1. Creating debug consoles - A debug console doesn't need to look pretty, it needs to be convenient to work with (at runtime) and convenient to add commands to (at dev time).
2. Creating quick, throw-away prototype code - When you just need to quickly test some logic (or learn a new API), just write the logic, add annotations and let Jaci generate the UI.

Jaci allows the developer to focus on what's important - the logic.  
The developer writes the logic, provides metadata about the logic (annotations) and lets Jaci generate a UI that can call this logic.

# Terminology
* Command - A piece of logic that may receive parameters.
* Directory - A group of related commands. Directories may contain child directories and commands.
* Command Hierarchy - A hierarchy of directories and commands, starting from a root directory.
* Path - A '/' delimited string that points to an entry in the hierarchy.
* Output - An output source for commands to use. Can display normal and error messages.


# Hello World
```
public class HelloWorld {
    // This field will be injected by Jaci when the class is processed.
    private CommandOutput output;

    @Command(description = "Display 'Hello, World!'")
    public void helloWorld() {
        output.message("Hello, World!");
    }
}
```
And here's how this looks like on a LibGdx CLI:  
[[images/helloWorld.PNG]]

# Where To Next
| Structure | Annotation API | CLI Information | Integration |
|-----------|----------------|-----------------|-------------|
| [Structure](https://github.com/ykrasik/jaci/wiki/Structure) | [Annotation API](https://github.com/ykrasik/jaci/wiki/Annotation-API) | [CLI](https://github.com/ykrasik/jaci/wiki/CLI-aka-Debug-Console) | [LibGdx Integration](https://github.com/ykrasik/jaci/wiki/LibGdx) |
