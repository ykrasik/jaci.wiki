## LibGdx
Currently, a CLI implementation is supported for LibGdx:  
[[images/helloWorld.PNG]]

Command definition file:  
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

LibGdx integration:  
```
public class LibGdxCliExample extends ApplicationAdapter {
    private Stage stage;

    public static void main(String[] args) {
        new LwjglApplication(new LibGdxCliExample());
    }

    @Override
    public void create() {
        final LibGdxCli cli = new LibGdxCliBuilder()
            .process(new AnnotationExample())    // This is the place to process more classes.
            .setDecorateApplicationLog(true)  // Any log output sent to Gdx.app.log() and friends will also be logged in the CLI.
            .build();

        stage = new Stage();
        stage.addActor(cli);

        final InputMultiplexer multiplexer = new InputMultiplexer();

        // Add an InputListener that will toggle the CLI's visibility on and off on the ` key.
        multiplexer.addProcessor(new KeyCombinationProcessor(Keys.GRAVE) {
            @Override
            protected void fire() {
                cli.toggleVisibility();
            }
        });
        multiplexer.addProcessor(stage);

        Gdx.input.setInputProcessor(multiplexer);
    }

    @Override
    public void resize(int width, int height) {
        stage.getViewport().update(width, height);
    }

    @Override
    public void render() {
        stage.act();
        stage.draw();
    }
}
```

The interesting code is:
```
final LibGdxCli cli = new LibGdxCliBuilder()
    .process(new AnnotationExample())
    .setDecorateApplicationLog(true)
    .build();
```
This creates a LibGdx-specific CLI builder, tells it to process the object AnnotationExample for annotations and builds a LibGdxCli.

LibGdxCli is an Actor that displays the CLI and handles input.

The command `.setDecorateApplicationLog(true)` installs a decorator around the default Gdx.app that decorates calls to Gdx.app.log() and friends and also shows these calls in the CLI.
```
multiplexer.addProcessor(new KeyCombinationProcessor(Keys.GRAVE) {
    @Override
    void fire() {
        cli.toggleVisibility();
    }
});
```
This adds an InputListener that will act before the Stage does and will toggle the CLI's visibility on and off when the ` key is pressed. A more advanced key-combination is also supported by the class, but we used this for simplicity. 

# Choosing a libGdx distribution
Unfortunately, at present (libGdx 1.8), the libGdx reflection API does not support parameter annotations. 
Unsupported parameter annotations mean that it is impossible to give names to method parameters, mark them as optional with default values (all parameters will be considered mandatory) or constrain their accepted values. 
Since parameter annotations are a big part of the library, and this only potentially affects GWT, it was decided to create 2 jaci-libgdx distributions:

#### jaci-libgdx-cli-java
Uses the Java reflection API. Supports full reflection capabilities (including parameter annotations), but does not compile with GWT. 
Use this if you want full support for Jaci's capabilities and aren't using GWT backend.
```
compile "com.github.ykrasik:jaci-libgdx-cli-java:0.3.2"
```

#### jaci-libgdx-cli-gwt
Uses the libGdx reflection API. Does not support parameter annotations (they will be ignored), but compiles with GWT. 
Use this if you use GWT as a backend.
```
compile "com.github.ykrasik:jaci-libgdx-cli-gwt:0.3.2"
```

In your .gwt.xml file, add the following:
```
<inherits name='com.github.ykrasik.jaci' />
```

# Customizing
You can use a different skin then the default skin used by `LibGdxCli.Builder` by calling `LibGdxCliBuilder.setSkin(Skin)`.  
The custom skin must provide the following:

* A `LabelStyle` called 'workingDirectory' that will be used to style the 'workingDirectory' label.
* A `Drawable` called 'workingDirectoryBackground' that will be used as the background of the 'workingDirectory' label.
* A `TextFieldStyle` called 'commandLine' that will be used to style the command line text field.
* A `TextButtonStyle` called 'closeCliButton' that will be used to style the close button.
* A `Drawable` called 'bottomRowBackground' that will be used as the background of the 'bottom row' (working directory, command line, close button).
* A `LabelStyle` called 'outputEntry' that will be used to style output buffer entry lines (each printed line).
* A `Drawable` called 'cliBackground' that will be used as the background of the whole widget.

## Screenshot
And here is how it looks like in a stand-alone window:

[[images/libGdxSample.PNG]]