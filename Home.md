# What is Jaci?
Java Annotation Command Interface.
Jaci generates User Interfaces (CLI/GUI) from annotated methods, which can then be embedded into your application.

The library tries to be as UI-platform independent as possible, only requiring a thin integration layer for each UI-platform.

# What problems does Jaci solve?
Jaci is geared towards 2 things:

1. Creating debug consoles - A debug console doesn't need to look pretty, it needs to be convenient to work with (at runtime) and convenient to add commands to (at dev time).
2. Creating quick, throw-away prototype code - When you just need to quickly test some logic (or learn a new API), just write the logic, add annotations and let Jaci generate the UI.

# How does Jaci solve these problems?

#### Quick terminology:
* Command - A piece of logic that may receive parameters.
* Directory - A group of related commands. Directories may contain child directories and commands.
* Command Hierarchy - A hierarchy of directories and commands, starting from a root directory.
* Path - A '/' delimited string that points to an entry in the hierarchy.
* Output - An output source for commands to use. Can display normal and error messages.

## Annotation API
* Methods annotated with @Command are commands.
* Command parameters may optionally be annotated with any of [@BoolParam, @IntParam, @DoubleParam, @StringParam] to customize the parameter behavior, like making it optional. If a parameter isn't annotated, it will be considered mandatory and use a default configuration.
* Methods annotated with @ToggleCommand are considered toggle commands, which are a special type of command that take a single optional boolean parameter and toggle the state of some boolean component on and off.
* Classes are analogous to directories, grouping commands together. This structure is very similar to a unit test - a "command class" for each unit that you would like to be able to call from your application.
* Paths - Any class (directory) annotated with @CommandPath can set a '/' delimited path under which it will be located in the hierarchy. Any commands defined within this class will inherit it's path. Commands may extend (but not overwrite) this path - any command annotated with @CommandPath can also specify a '/' delimited path and the command will be added to the path specified by the class's path appended with the command's path.

```
@CommandPath("some/path")
public class AnnotationExample {
    private CommandOutput output;

    @Command(description = "Does nothing, really.")
    public void simpleCommand(boolean bool) {
        output.message("bool=%s", bool);

    }
}
```

Let's explain what's going on here:
* AnnotationExample defines a directory that has 1 command and is mounted at: '/some/path/'.
* There is a private, non-initialized CommandOutput parameter. CommandOutput is the way by which commands send output to the host application. When processing a class, Jaci will inject any fields of the type CommandOutput with an implementing instance.
* The single command that is defined in the class, 'simpleCommand' has a single primitive boolean parameter (primitives and their boxed counterpards are always interchangeable). Since the parameter isn't annotated, it will be considered a mandatory parameter and have a name generated for it (in this case, it will be 'booleanParam0'). Mandatory parameters must explicitly be passed a value by the caller.
* The command then just sends the parameter's value to the output. The string sent to the output will be formatted with String.format().


Here is how this looks on a LibGdx CLI implementation:

[[images/simpleCommand.PNG]]

We can see that at first we try to invoke the command without passing it's mandatory boolean parameter, so the CLI encounters a parse error and the command isn't called.
The following calls do pass the parameter, and it is printed to the output.

This is, of course, a very simple example. Full annotation spec: TODO.
