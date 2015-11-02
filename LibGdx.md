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
        final LibGdxCli cli = new LibGdxCli.Builder()
            .processClasses(AnnotationExample.class)    // This is the place to process more classes.
            .build();

        stage = new Stage();
        stage.addActor(cli);

        // Add an InputListener that will toggle the CLI's visibility on and off 
        // on the default Ctrl+` key-combination.
        stage.addListener(new LibGdxVisibilityToggler(cli));

        Gdx.input.setInputProcessor(stage);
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
final LibGdxCli cli = new LibGdxCli.Builder()
    .processClasses(AnnotationExample.class)
    .build();
```
This creates a LibGdx-specific CLI builder, tells it to process the class AnnotationExample for annotations and builds a LibGdxCli.

LibGdxCli is an Actor that displays the CLI and handles input.

```
stage.addListener(new LibGdxVisibilityToggler(cli));
```
This registers an InputListener with the Stage that will toggle the CLI's visibility on and off on the default key-combination of Ctrl+`. 

If a different combination is desired, LibGdxVisibilityToggler should be subclassed.

# Customizing
You can use a different skin then the default skin used by `LibGdxCli.Builder` by calling `LibGdxCli.Builder.setSkin(Skin)`.  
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