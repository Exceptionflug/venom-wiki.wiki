# Map Loading in Venom

Venom includes a flexible system for managing and loading game maps. This involves two key components: the `MapPool` and the `MapLoader`. Understanding how they interact allows for significant customization of how maps are handled in your game.

## 1. The `MapPool`

The `MapPool` acts as the central manager for all maps available in your game instance. Its main responsibilities include:

* **Holding Map Instances**: It maintains a collection (`Set`) of `AbstractGameMap` objects, representing all potential maps for the game.
* **Providing Access**: You can retrieve the set of all maps (`maps()`) or get a specific map by its internal name (`mapByName(String name)`).
* **Map Voting**: If enabled (`votingEnabled()`), it handles player votes (`mapVote()`, `hasVoted()`, `votedMap()`), calculates results (`bestMap()`, `mapVoteCount()`), and allows clearing votes (`clearVote()`, `clearVotes()`). Map voting is typically configured via `lobby.mapVoting.enabled` in `game.yml`.
* **Random Selection**: Provides a method to pick a random map (`randomMap()`).
* **Triggering Loading**: Crucially, when the `bukkitWorld(AbstractGameMap map)` method is called, the `MapPool` checks if the corresponding Bukkit `World` is already loaded. If not, it **delegates the loading process to the associated `MapLoader`**.

You typically create a `MapPool` instance using the `MapPoolBuilder`, which requires at least one map instance and a configured `MapLoader`.

```java
// Example: Creating a MapPool instance (conceptual)
MapPool pool = MapPoolBuilder.createBuilder()
    .mapLoader(myMapLoader) // Provide a MapLoader instance
    .maps(mySetOfAbstractGameMaps) // Provide the maps
    .createMapPool();

```

## 2. The `MapLoader` Interface

The `MapLoader` interface defines the _strategy_ for how map data is physically obtained and loaded into Bukkit as a playable `World`. It has two core methods that any implementation must provide:

-   **`File download(String mapName) throws IOException;`**:
    
    -   **Purpose**: This method is responsible for _acquiring_ the necessary map files and placing them in a location where Bukkit can load them as a world. This might involve:
        -   Copying files from a template directory.
        -   Downloading files from a URL.
        -   Extracting files from an archive (like a .zip).
        -   Generating map data programmatically.
    -   **Return Value**: It must return a `File` object pointing to the root directory of the prepared world folder (the one containing `level.dat`, `region/`, etc.).
    -   **Execution**: This is called by the `MapPool` _before_ `load()` if the map hasn't been prepared yet (i.e., `map.worldPath()` is null).
-   **`World load(String mapName) throws Exception;`**:
    
    -   **Purpose**: This method takes the prepared map files (assumed to be at the location returned by `download` or already existing) and actually loads them into Bukkit using the server's API.
    -   **Implementation**: This usually involves using `new WorldCreator(mapName)` and `Bukkit.createWorld(...)` or interacting with specific world management APIs.
    -   **Return Value**: It returns the loaded Bukkit `World` object.
    -   **Execution**: This is called by the `MapPool` after `download()` (if necessary) to get the final `World` object.

## 3. Default Implementation: `LocalDirectoryMapLoader`

Venom provides a standard `MapLoader` called `LocalDirectoryMapLoader`. This is the default loader used if you don't specify a custom one when creating the default `MapPool`.

-   **`download(mapName)` Behavior**:
    
    1.  Defines the source directory as `maps/<mapName>/` (relative to the server's root directory).
    2.  Defines the target directory as `<mapName>/` (in the server's root directory, where Bukkit worlds are typically located).
    3.  **Cleans up**: Deletes the entire target directory (`<mapName>/`) if it already exists.
    4.  **Copies**: Recursively copies the entire contents of the source directory (`maps/<mapName>/`) to the target directory (`<mapName>/`).
    5.  Returns the `File` object for the target directory.
    
    -   **Assumption**: This loader expects you to have complete, loadable world templates stored in a folder named `maps` in your main server directory.
-   **`load(mapName)` Behavior**:
    
    1.  Checks if a world with `mapName` is already loaded; if so, returns it.
    2.  Otherwise, it uses `Bukkit.createWorld(new WorldCreator(mapName))` to load the world from the directory prepared by `download()`.

## 4. Customizing Map Loading

You have two primary ways to customize how maps are loaded:

### Option 1: Implement a Custom `MapLoader` (Recommended for Loading Logic)

This is the most common and direct way to change the map loading _mechanism_. Create your own class that implements the `MapLoader` interface.

**Potential Use Cases:**

-   **ZIP Archive Loading**: `download()` extracts a world from a `.zip` file located elsewhere.
-   **Remote Downloading**: `download()` fetches map data from a web server (HTTP GET) or file share.
-   **Database Loading**: `download()` retrieves world data stored in a database.
-   **World Reset Strategies**: `download()` might copy from a "clean" template but preserve certain files or regions.
-   **Integration with World Managers**: Use APIs from plugins like SlimeWorldManager or AdvancedSlimeWorldManager within your `download()` and `load()` methods for more advanced, memory-efficient map handling.

**Example Structure:**

```java
import de.exceptionflug.projectvenom.game.map.MapLoader;
import org.bukkit.World;
import java.io.File;
import java.io.IOException;

public class MyCustomZipMapLoader implements MapLoader {

    private final File zipArchiveDirectory;

    public MyCustomZipMapLoader(File zipArchiveDirectory) {
        this.zipArchiveDirectory = zipArchiveDirectory;
    }

    @Override
    public File download(String mapName) throws IOException {
        File targetDirectory = new File(mapName); // Target in server root
        File sourceZip = new File(zipArchiveDirectory, mapName + ".zip");

        if (!sourceZip.exists()) {
            throw new IOException("Source zip file not found: " + sourceZip.getPath());
        }

        // 1. Clean up target directory (implement cleanup logic like LocalDirectoryMapLoader)
        cleanupTarget(targetDirectory.toPath());

        // 2. Extract zip contents to target directory (use a Zip utility library)
        extractZip(sourceZip, targetDirectory);

        return targetDirectory;
    }

    @Override
    public World load(String mapName) throws Exception {
        // Standard Bukkit loading mechanism usually works after extraction
        if (Bukkit.getWorld(mapName) != null) {
            return Bukkit.getWorld(mapName);
        }
        return Bukkit.createWorld(new WorldCreator(mapName));
    }

    // Helper methods for cleanup and zip extraction
    private void cleanupTarget(Path targetDirectory) throws IOException {
        // ... implementation ...
    }

    private void extractZip(File sourceZip, File targetDirectory) throws IOException {
        // ... implementation ...
    }

    public static MyCustomZipMapLoader create(File zipDir) {
        return new MyCustomZipMapLoader(zipDir);
    }
}

```

You would then provide an instance of `MyCustomZipMapLoader` when building your `MapPool`.

### Option 2: Implement a Custom `MapPool`

While the `MapLoader` handles the technical loading, you might want to customize the _management_ aspect. You could create a class extending or implementing `MapPool` logic (though extending the default `MapPool` isn't directly supported by its `final` keyword, you'd build your own structure).

**Potential Use Cases:**

-   Implementing a different map voting algorithm.
-   Fetching the list of available maps from an external source instead of relying solely on pre-configured `AbstractGameMap` instances.
-   Adding complex map rotation or weighting logic to `randomMap()` or `bestMap()`.

**Setting a Custom `MapPool`:**

As noted, creating maps via `GameMapFactory` often requires the `GameContext` instance, which isn't fully available during the initial `GameContextBuilder` phase _before_ the injector is ready. If your custom `MapPool` (or the maps it needs) depends on the `GameContext` or injected dependencies, you need to set it _after_ the initial `GameContext` creation using the `GameContextManipulator`:

```java
// In your plugin's onEnable or equivalent setup method:

// 1. Create the initial GameContext (potentially with a default/temporary MapPool/MapLoader)
GameContext gameContext = GameContextBuilder.create(this)
        // ... other builder settings ...
        .createGameContext(); // Guice injector is now ready

// 2. Now that GameContext and Injector exist, create your custom components
GameMapFactory myMapFactory = gameContext.injector().getInstance(MyGameMapFactory.class); // Get factory via DI
MapLoader myCustomLoader = MyCustomZipMapLoader.create(new File("map_zips")); // Or get via DI
Set<AbstractGameMap> actualMaps = loadMapsUsingFactory(myMapFactory, gameContext); // Load map definitions

// 3. Build your custom MapPool
MapPool customMapPool = MapPoolBuilder.createBuilder()
        .mapLoader(myCustomLoader)
        .maps(actualMaps)
        .createMapPool();

// 4. Use the manipulator to inject the final MapPool into the context
GameContextManipulator manipulator = GameContextManipulator.create(gameContext);
manipulator.changeMapPool(customMapPool); // Overrides the initial default map pool

getLogger().info("Custom MapPool has been set!");

```

This approach ensures all dependencies, including the `GameContext` itself and any Guice-injected services needed by your factories or loaders, are available when constructing the final `MapPool`.
