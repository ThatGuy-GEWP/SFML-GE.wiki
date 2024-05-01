# Project
The ``Project`` class holds just about everything in SFML-GE. A ``Project`` exists to hold multiple scenes and all ``Resource``s via the ``ResourceManager``, such as images, sounds, fonts, shaders, and any custom ``Resource``s.

The Project class also keeps track of user-defined inputs.
Below are the methods inside the project class, and what they do.


## Methods
### CreateScene()
One of the most important functions of the Project class.
Creates a scene but does not load it, great if you're initializing all your scenes at the start and only loading the
ones you need manually.

An example of how to use CreateScene() is below
```cs
Project myProject;

Scene myScene = myProject.CreateScene("My Scene!") //Scene will default to the name "untitled" if not provided with one.
// do things with the scene...
```

### LoadScene()
A Created scene does nothing on its own, and for any of the GameObjects or components inside of it to update, it must be loaded.
This function does just that, and if a scene is already loaded it will unload it and call the relevant functions.  
  
Unloading a scene *will* stop all sounds. but any references to sounds *should* be kept alive.

### CreateSceneAndLoad()
Same as [CreateScene()](#CreateScene), but calls [LoadScene()](#LoadScene) on itself after creation.
Any scenes loaded *before* Project.Start() should not do anything, but for the sake of good practice, you should
only load a scene when you need it.
> [!NOTE]
> If your planning on using multiple scenes, consider using [CreateScene()](#CreateScene) then loading it with [LoadScene()](#LoadScene)

### GetResource<T>()
``Project.GetResource`` is just a convenient wrapper and relays the parameters to the ``ResourceManager.GetResource`` function.

An example of how to use GetResource<T>() is below.
```cs
Project myProject;
Sprite2D mySprite;

mySprite.Texture = myProject.GetResource<TextureResource>("testimg"); //Sets a sprite's texture to the texture "testimg"
```

### AddInput()
Lets you register an input to be monitored.
This function will add the key under an input name to the ``inputs`` directory.
if you would like you can access the directory *directly*, useful for things like a control screen.  
  
Below is an example on how to use AddInput().

```cs
Project myProject;

myProject.AddInput("jump", Keyboard.Key.Space); // registers the Space key to an input named "jump"
```

you can check the status on these inputs with the functions:  
``IsInputPressed(string inputName)``, ``IsInputJustPressed(string inputName)``, ``IsInputReleased(string inputName)``.

### Start()
[Update()](#Update) will automatically run Start() if it hasn't been run yet. This function exists if
you decide you want the project to start *before* the first Update, it should not be run multiple times.

### Update()
Should be run every frame *before* [Render()](#Render), as its responsible for feeding draw calls *into* the RenderManager

### Render()
Usage:
```
RenderWindow App;
Project myProject;

App.Clear();
myProject.Render(App);
App.Display();
```

By default Render() does ***NOT*** clear the screen or display the results, render draws to any RenderTarget it's fed, and can allow for things like multiple projects drawing to different RenderTargets/RenderWindows, in the future this *might* be changed as its stupidly inconvenient for any real use-case.

## Variables

### Resources
Resources is a ``ResourceCollection``, used to hold any and all assets in the folder it's pointed to. useful for when you don't want to hard code paths, or manage Audio or Texture instances.

### ActiveScene
The current scene that's loaded, ``Null`` if no scenes are loaded.

### debuggerContext
The current ``DebuggerContext`` of the project, a ``DebuggerContext`` is a simple GUI that allows you to see all GameObjects in the ActiveScene and any public Component values. to create a DebuggerContext simply instance one like so:
```
Project myProject;

new DebuggerContext(mainProject) // DebuggerContext will attach itself to the provided Project.
```
The ``DebuggerContext`` just sets up some GUIComponents inside the active scene, attaching them to a new gameObject named "EditorHudHolder"
![image](https://github.com/ThatGuy-GEWP/SFML-GE/assets/24467262/55a4b7ba-cd85-4db9-9e7a-cd3af4cd4e8d)

### App
The attached RenderWindow, this is here simply because I cannot be bothered with the garbage that is mirroring all the RenderWindow events to Project, since for some unfathomable reason SFML.Net expects you to create a new RenderWindow every time you want to change anything other then the name and the icon, destroying all binded events in the process.

This is accessible at all times as long as you can access the Project itself.

### inputs
A Dictionary with a key-value pair of <string, SFML.Window.Keyboard.Key>  
Every Project.Update() call, the project will check the status of any keys inside the inputs dictionary.
the various ways you can access the state of these inputs is explained in [AddInput()](#AddInput)

### Started
a bool that is true when the project has been started, false otherwise.

### resourceDir
a nullable string that contains the target directory to collect resources from, relative to where the project's executable was started.