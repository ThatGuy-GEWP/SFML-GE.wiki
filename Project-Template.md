# Your First Project
Below is some code that simply creates and starts a project.
```cs
public class Program
    {
        //Here you can set the resolution and name of your window.
        public static RenderWindow App { get; private set; } = new RenderWindow(
            new VideoMode(1280, 720), 
            "SFML-GE Template", 
            Styles.Close | Styles.Titlebar
        );

        static void Main(string[] args)
        {
            bool appOpen = true;

            App.Closed += (a, args) => { App.Close(); appOpen = false; }; // adds an event that closes the RenderWindow
            App.SetFramerateLimit(144);

            // Create a project, projects hold scenes and resources.
            // The first string is the target directory for the project's resources.
            Project mainProject = new Project("Res", App);

            // Creates and loads an empty scene.
            Scene scene = mainProject.CreateSceneAndLoad("DefaultScene");

            mainProject.Start();  // Starts the project.
            while (appOpen) // Below is the update loop
            {
                mainProject.Update(); // Update active scene and gameobjects inside

                App.Clear(); // Clear the RenderWindow
                mainProject.Render(App); // Render the current project to the RenderWindow
                App.Display(); // Display the new RenderWindow frame.
            }
        }
    }
```
 This will simply create an empty scene.