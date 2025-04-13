# Creating a GameContext

The `GameContext` is the heart of your Venom-based game. It holds all runtime information about the current game state, including players, the current map, the active game phase, configurations, and more. It also manages the Guice `Injector` for dependency injection.

You cannot create a `GameContext` directly using its constructor. Instead, you must use the `GameContextBuilder`.

## Using the `GameContextBuilder`

The `GameContextBuilder` provides a fluent API to configure and bootstrap your `GameContext`. You start by obtaining a builder instance linked to your plugin.

### Basic Example

Here's a minimal example of how to create a `GameContext` in your plugin's `onEnable` method:

```java
package com.myplugin;

import de.exceptionflug.projectvenom.game.GameContextBuilder;
import de.exceptionflug.projectvenom.game.behaviours.RoundBasedGameBehaviour;
import de.exceptionflug.projectvenom.game.phases.IngamePhase; // Example phase
import de.exceptionflug.projectvenom.game.phases.LobbyPhase; // Example phase
import org.bukkit.plugin.java.JavaPlugin;

public class MyGamePlugin extends JavaPlugin {

    private GameContext gameContext;

    @Override
    public void onEnable() {
        // Start building the GameContext, linking it to this plugin instance
        this.gameContext = GameContextBuilder.create(this)
                // Define the game's lifecycle using phases (e.g., Lobby -> Ingame)
                .behaviour(RoundBasedGameBehaviour.create(LobbyPhase.class, IngamePhase.class))
                // Finalize the builder and create the context
                .createGameContext();

        getLogger().info("GameContext created successfully!");
    }

    // Optional: Provide access to the context
    public GameContext getGameContext() {
        return gameContext;
    }
}

```

### Configuration Methods

The `GameContextBuilder` offers various methods to customize your game setup:

-   **`behaviour(GameBehaviour behaviour)`**: Sets the game's core logic and phase progression. `RoundBasedGameBehaviour.create(LobbyPhase.class, IngamePhase.class, ...)` is common for games with distinct lobby, ingame, and ending phases.
    
    ```java
    .behaviour(RoundBasedGameBehaviour.create(MyLobbyPhase.class, MyIngamePhase.class, MyEndingPhase.class))
    
    ```
    
-   **`gameMapFactory(GameMapFactory factory)`**: Specifies how `AbstractGameMap` instances are created. Useful if you have custom map logic or variables. Uses `DefaultGameMapFactory` (creating `SimpleGameMap`) if omitted.
    
    ```java
    // Example: Using a lambda for a custom map class 'MyGameMap'
    .gameMapFactory(MyGameMap::create)
    
    ```
    
-   **`gamePlayerFactory(GamePlayerFactory factory)`**: Specifies how `GamePlayer` instances are created when a player joins. Use this if you need a custom player class extending `GamePlayer` to store extra player-specific data. Uses `DefaultGamePlayerFactory` (creating `GamePlayer`) if omitted.

    ```java
    // Example: Using a lambda for a custom player class 'MyGamePlayer'
    .gamePlayerFactory(MyGamePlayer::create)
    
    ```
    
-   **`gameTeamFactory(GameTeamFactory factory)`**: Defines how `GameTeam` instances are created. **Crucially, if you omit this, the game will not have team support (`TeamContext` will be null).** Provide a factory if your game involves teams
   
    ```java
    // Example: Using a lambda for a custom team class 'MyGameTeam'
    .gameTeamFactory(MyGameTeam::create)
    
    ```
    
-   **`configurator(Configurator configurator)`**: Sets a `Configurator` to define custom game `Option`s (see `DefaultOptions` for examples) that can be read from the `game.yml` configuration.

    ```java
    // Example: Defining custom options in 'MyGameOptions' class
    .configurator(Configurator.create().options(MyGameOptions.class))
    
    ```
    
-   **`statisticFields(StatisticField... fields)`**: Declares the statistics you want Venom to track (e.g., kills, deaths, wins). These should typically be defined in an enum implementing `StatisticField`.
    
    ```java
    // Example: Using fields from an enum 'MyStats'
    .statisticFields(MyStats.KILLS, MyStats.BLOCKS_PLACED)
    
    ```
    
-   **`basePackages(String... packages)`**: Adds additional Java packages for Venom to scan for components (`@Singleton`) and modules (`@Module`). By default, it scans `de.exceptionflug.projectvenom`, `net.thevace.venom`, and your plugin's main package. Add your core package if your main plugin class is in a separate sub-package (e.g., `com.myplugin.plugin` vs `com.myplugin.game`).

    ```java
    .basePackages("com.myplugin.core", "com.myplugin.features")
    
    ```
    
-   **`modules(Module... modules)`**: Manually registers custom Guice `Module` instances. This is an alternative or addition to using the `@Module` annotation for automatic scanning.
    
    ```java
    .modules(new MyCustomGuiceBindings())
    
    ```
    
-   **`componentInterceptors(SingletonInterceptor... interceptors)`**: Registers custom `SingletonInterceptor`s to perform actions on specific singleton types after they are created. Venom already includes interceptors for listeners (`EventListenerInterceptor`) and commands (`CommandExecutorInterceptor`).
   
    ```java
    .componentInterceptors(new MyCustomInterceptor())
    
    ```
    
-   **`mapPool(MapPool mapPool)`**: Provides a custom implementation for managing the available maps, voting, and selection logic. Uses `DefaultMapPool` (reading maps from `game.yml` and map-specific configs) if omitted.
    
    ```java
    .mapPool(MapPoolBuilder.create()
             .mapLoader(LocalDirectoryMapLoader.create())
             .maps(gameMapFactory.create(mapName, config, gameContext))
             .build())
    
    ```
    
-   **`gameConfig(Yaml gameConfig)`**: Specifies a custom `Yaml` instance (from `SimplixStorage`) to use for the main game configuration instead of the default `game.yml` in your plugin's data folder.

    ```java
    .gameConfig(new Yaml("path/to/my/custom_config.yml"))
    
    ```
    
-   **`displayProvider(DisplayProvider displayProvider)`**: Sets a custom provider for handling things like player list entries or name tags. Uses `BuiltInDisplayProvider` (leveraging `ScoreboardLibrary`) by default.
    
    ```java
    .displayProvider(new MyCustomDisplayProvider())
    
    ```
    

### Finalizing: `createGameContext()`

Calling `.createGameContext()` triggers the final setup process:

1.  Validates necessary configurations.
2.  Creates or loads the `game.yml` configuration (unless a custom one was provided).
3.  Initializes the `GameBehaviour` and configures game `Option`s.
4.  Sets up statistic fields.
5.  **Initializes Guice**:
    -   See details [here](https://github.com/Exceptionflug/venom-wiki/wiki/Dependency-Injection)
6.  Initializes the `TeamContext` if a `GameTeamFactory` was provided.
7.  Sets up the `DisplayProvider`.
8.  Performs post-initialization tasks for the `GameBehaviour`.
9.  Initializes the `MapPool` and selects the initial map.
10.  Returns the fully initialized `GameContext` instance.

----------

### Important Note: Required Commands in `plugin.yml`

For Venom's default functionalities (like starting the game countdown or forcing maps) to work via commands, you **must** include the following command definitions in your plugin's `plugin.yml` file:

YAML

```
# Your plugin.yml

name: MyGamePlugin
version: 1.0
main: com.myplugin.MyGamePlugin
api-version: 1.17 # Or your target version
# Other plugin settings...

commands:
  forcemap:
    description: Forces the next map to be played.
    usage: /<command> <MapName>
    permission: venom.command.forcemap
    aliases: [fm]
  start:
    description: Starts the game countdown or reduces the timer.
    usage: /<command>
    permission: venom.command.start
  timer:
    description: Sets the current phase timer to a specific value.
    usage: /<command> <Seconds>
    permission: venom.command.timer
# Add any other commands specific to your plugin below
#  myothercommand:
#    description: Does something else.

```

Failure to include these will prevent your game from starting up properly!

----------

### Full Example (`BuildItPlugin`)

This example demonstrates using several configuration methods:


```java
package de.exceptionflug.buildit;

import de.exceptionflug.buildit.map.BuildItMap;
import de.exceptionflug.buildit.options.BuildItOptions;
import de.exceptionflug.buildit.phase.BuildItIngamePhase;
import de.exceptionflug.buildit.phase.BuildItLobbyPhase;
import de.exceptionflug.buildit.player.BuildItPlayer;
import de.exceptionflug.buildit.stats.BuildItStatisticField;
import de.exceptionflug.projectvenom.game.Configurator;
import de.exceptionflug.projectvenom.game.GameContext;
import de.exceptionflug.projectvenom.game.GameContextBuilder;
import de.exceptionflug.projectvenom.game.behaviours.RoundBasedGameBehaviour;
import org.bukkit.plugin.java.JavaPlugin;

public class BuildItPlugin extends JavaPlugin {

    private GameContext gameContext;

    @Override
    public void onEnable() {
        this.gameContext = GameContextBuilder.create(this)
                // Use custom map class 'BuildItMap'
                .gameMapFactory(BuildItMap::create)
                // Define game flow with custom Lobby and Ingame phases
                .behaviour(RoundBasedGameBehaviour.create(BuildItLobbyPhase.class, BuildItIngamePhase.class))
                // Add custom game options from 'BuildItOptions' class
                .configurator(Configurator.create().options(BuildItOptions.class))
                // Declare trackable stats from 'BuildItStatisticField' enum
                .statisticFields(BuildItStatisticField.values())
                // Use custom player class 'BuildItPlayer'
                .gamePlayerFactory(BuildItPlayer::create)
                // Build the context
                .createGameContext();

        getLogger().info("BuildIt GameContext created!");
    }

    public GameContext getGameContext() {
        return gameContext;
    }
}
