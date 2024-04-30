# Project
The ``Project`` class is the base of anything created with SFML-GE. A ``Project`` exists to hold multiple scenes and all ``Resource``s via the ``ResourceManager``, such as images, sounds, fonts, shaders, and any custom ``Resource``s.

The Project class also keeps track of user-defined inputs.
Below are the methods inside the project class, and what they do.

## CreateScene()
One of the most important functions of the Project class.
Creates a scene but does not load it, great if you're initializing all your scenes at the start and only loading the
ones you need manually.

An example of how to use CreateScene() is below
```cs
Project myProject;

Scene myScene = myProject.CreateScene("My Scene!") //Scene will default to the name "untitled" if not provided with one.
// do things with the scene...
```


## CreateSceneAndLoad()
Same as [CreateScene()](#CreateScene())

An example of how to use CreateScene() is below
```cs
Project myProject;

Scene myScene = myProject.CreateScene("My Scene!") //Scene will default to the name "untitled" if not provided with one.
// do things with the scene...
```

## GetResource<T>()
``Project.GetResource`` is just a convenient wrapper and relays the parameters to the ``ResourceManager.GetResource`` function.

An example of how to use GetResource<T>() is below.
```cs
Project myProject;
Sprite2D mySprite;

mySprite.Texture = myProject.GetResource<TextureResource>("testimg"); //Sets a sprite's texture to the texture "testimg"
```
