# Project
The ``Project`` class is the base of anything created with SFML-GE. A ``Project`` exists to hold multiple scenes and all ``Resource``s via the ``ResourceManager``, such as images, sounds, fonts, shaders, and any custom ``Resource``s.

The Project class also keeps track of user-defined inputs.
Below are the methods inside the project class, and what they do.

## GetResource<T>()
```cs
public T GetResource<T>(string name) where T : Resource
{
    return Resources.GetResource<T>(name);
}
```
``Project.GetResource`` is just a convenient wrapper and relays the parameters to the ``ResourceManager.GetResource`` function.

An example of how to use GetResource<T>() is below.
```cs
Project myProject;
Sprite2D mySprite;

mySprite.Texture = myProject.GetResource<TextureResource>("testimg"); //Sets a sprite's texture to the texture "testimg"
```
