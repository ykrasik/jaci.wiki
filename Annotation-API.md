# Annotation API
* Methods annotated with @Command are commands.
* Command parameters may optionally be annotated with any of [@BoolParam, @IntParam, @DoubleParam, @StringParam] to customize the parameter behavior, like making it optional. If a parameter isn't annotated, it will be considered mandatory and use a default configuration.
* Methods annotated with @ToggleCommand are considered toggle commands, which are a special type of command that take a single optional boolean parameter and toggle the state of some boolean component on and off.
* Classes are analogous to directories, grouping commands together. This structure is very similar to a unit test - a "command class" for each unit that you would like to be able to call from your application.
* Paths - Any class (directory) annotated with @CommandPath can set a '/' delimited path under which it will be located in the hierarchy. Any commands defined within this class will inherit it's path. Commands may extend (but not overwrite) this path - any command annotated with @CommandPath can also specify a '/' delimited path and the command will be added to the path specified by the class's path appended with the command's path.

## [@Command](https://github.com/ykrasik/jaci/blob/master/jaci-core/src/main/java/com/github/ykrasik/jaci/api/Command.java)
**Annotation Target**: Methods.

**Description**: Annotated methods are considered commands and will be included in the hierarchy built from the class.

**Optional**: No, if a method is not annotated, it will not be processed.

**Typical Usage**: 
```
@Command(description = "Description goes here")
public void command() {
    ...
}
```

##[Toggle Command](https://github.com/ykrasik/jaci/blob/master/jaci-core/src/main/java/com/github/ykrasik/jaci/api/ToggleCommand.java)
**Annotation Target**: Methods.

**Description**: Replaces @Command. Annotated methods are considered toggle commands, which are a special type of command that takes a single optional boolean parameter and toggles the state of some boolean component on or off.  
Annotated methods must comply with the following constraints:
* Take no arguments.
* Return a ToggleCommandStateAccessor.

If a value for the command's parameter is passed, the state of the component will be set to it. If a value isn't passed, the state of the component will be set to the inverse of it's current state.

**Optional**: No, if a method is not annotated, it will not be processed.

**Typical Usage**: 
```
@ToggleCommand(description = "Toggles something")
public ToggleCommandStateAccessor toggle() {
    return new ToggleCommandStateAccessor() {
        @Override
        public void set(boolean value) {
            GlobalState.SOME_VALUE = value;
        }

        @Override
        public boolean get() {
            return GlobalState.SOME_VALUE;
        }
    };
}
```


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