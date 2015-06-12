## LibGdx
Currently, a CLI implementation is supported for LibGdx:
```
public class LibGdxCliExample extends ApplicationAdapter {
    private Stage stage;

    public static void main(String[] args) {
        new LwjglApplication(new LibGdxCliExample());
    }

    @Override
    public void create() {
        final LibGdxCli cli = new LibGdxCli.Builder()
            .processClass(AnnotationExample.class)    // This is the place to process more classes.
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
        stage.setViewport(width, height);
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
    .processClass(AnnotationExample.class)
    .build();
```
This creates a LibGdx-specific CLI builder, tells it to process the class AnnotationExample for annotations and builds a LibGdxCli.

LibGdxCli is an Actor that displays the CLI and handles input.

```
stage.addListener(new LibGdxVisibilityToggler(cli));
```
This registers an InputListener with the Stage that will toggle the CLI's visibility on and off on the default key-combination of Ctrl+`. 

If a different combination is desired, LibGdxVisibilityToggler should be subclassed.


## Screenshot
And here is how it looks like in a stand-alone window:

[[images/libGdxSample.PNG]]