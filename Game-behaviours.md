
# Understanding GameBehaviour

The `GameBehaviour` interface in Venom defines the fundamental lifecycle, initialization steps, and overall structure for a specific type of game mode. It acts as a blueprint that dictates how the `GameContext` should be configured and what initial state the game should adopt. By implementing this interface, you can tailor Venom to suit various game types beyond standard minigames.

## The `GameBehaviour` Interface

Any class implementing `GameBehaviour` must provide logic for two key methods, called at different stages during the `GameContext` creation process:

1.  **`init(GameContext gameContext, GameContextBuilder builder)`**:
    * **When it's called**: During the execution of `GameContextBuilder.createGameContext()`, specifically *after* the basic `GameContext` object exists but *before* final configuration steps like Guice initialization are fully completed.
    * **Purpose**: This method allows the behavior to influence the ongoing build process. Common tasks include:
        * **Registering Options**: Adding game-mode-specific configuration options (e.g., using `builder.configurator().options(MySpecificOptions.class)`). These options will then be loaded from `game.yml`.
        * **Adding Guice Modules**: Registering custom Guice modules (`builder.modules(...)`). This is essential for binding specific implementations of game phases or other services required by this particular game mode.

2.  **`postInit(GameContext gameContext)`**:
    * **When it's called**: At the very *end* of the `GameContextBuilder.createGameContext()` method, after the Guice injector has been created, all `@Singleton` components are instantiated, interceptors have run, and the `MapPool` is initialized. The `GameContext` is fully functional at this point.
    * **Purpose**: This method performs the final setup actions on the fully initialized `GameContext`. The most critical task here is typically **setting the initial `GamePhase`** for the game mode using the `GameContextManipulator`.

## Default Implementation: `RoundBasedGameBehaviour`

Venom provides a default implementation suitable for most minigames that follow a typical cycle: Lobby -> Ingame -> Ending.

* **Creation**: You create an instance using `RoundBasedGameBehaviour.create(YourLobbyPhase.class, YourIngamePhase.class)`. You must provide the specific classes that implement your game's lobby and ingame logic (these classes should extend `LobbyPhase` and `IngamePhase` respectively).
* **`init()` Logic**:
    * Registers standard options relevant to round-based games (e.g., min/max players, lobby timer) defined in `RoundBasedOptions.class`.
    * Adds a Guice module that explicitly binds the `LobbyPhase` interface to your provided `YourLobbyPhase.class` and the `IngamePhase` interface to your `YourIngamePhase.class`. This tells the Dependency Injection system which specific classes to use when a `LobbyPhase` or `IngamePhase` is requested.
* **`postInit()` Logic**:
    * Uses `GameContextManipulator.create(gameContext).changePhase(YourLobbyPhase.class)` to immediately switch the game into the lobby phase as soon as the context is ready.

## Creating Custom `GameBehaviour` (e.g., for "Stable Modes")

If your game doesn't fit the standard round-based model (like continuous Survival, Creative, Factions, or Hub servers – often called "Stable Modes"), you need to implement your own `GameBehaviour`.

**Why?**

* To define a different game lifecycle (e.g., no distinct lobby or ending phase).
* To register options specific to a continuous gameplay mode.
* To initialize the game directly into a persistent gameplay phase.

**How?**

1.  **Create a Class**: Define a new class that implements the `GameBehaviour` interface.
2.  **Implement `init()`**:
    * Register any custom `Option` classes relevant to your stable mode using `builder.configurator().options(...)`.
    * If you have specific services or a main gameplay phase for this mode, add a Guice module to bind them using `builder.modules(...)`. You might bind a single `StableGameplayPhase.class` implementation here.
3.  **Implement `postInit()`**:
    * Use the `GameContextManipulator` to set the initial (and potentially only) game phase. For a stable mode, this would likely be your main gameplay phase class.

**Conceptual Example: `StableGameBehaviour`**

```java
package com.myplugin.gamemodes;

import de.exceptionflug.projectvenom.game.GameBehaviour;
import de.exceptionflug.projectvenom.game.GameContext;
import de.exceptionflug.projectvenom.game.GameContextBuilder;
import de.exceptionflug.projectvenom.game.GameContextManipulator;
import com.google.inject.AbstractModule; // Guice module example

// Assume StableGameplayPhase is your class managing the continuous game
import com.myplugin.phases.StableGameplayPhase;
// Assume StableGameOptions contains relevant config options
import com.myplugin.options.StableGameOptions;

public class StableGameBehaviour implements GameBehaviour {

    @Override
    public void init(GameContext gameContext, GameContextBuilder builder) {
        // Register options specific to this stable mode
        builder.configurator().options(StableGameOptions.class);

        // Optionally, add Guice bindings if needed for this mode's services
        // Example: Binding the main phase implementation
        builder.modules(new AbstractModule() {
            @Override
            protected void configure() {
                bind(StableGameplayPhase.class).asEagerSingleton();
                // Bind other services specific to this stable mode...
            }
        });

        System.out.println("[StableGame] Initializing behaviour...");
    }

    @Override
    public void postInit(GameContext gameContext) {
        // Set the initial and likely only phase for this stable mode
        GameContextManipulator manipulator = GameContextManipulator.create(gameContext);
        manipulator.changePhase(StableGameplayPhase.class); // Start directly into the main gameplay phase

        System.out.println("[StableGame] Behaviour post-initialization complete. Starting StableGameplayPhase.");
    }

    // Optional: Static factory method for convenience
    public static StableGameBehaviour create() {
        return new StableGameBehaviour();
    }
}

```

## Usage

To use a specific `GameBehaviour`, you pass an instance of it to the `GameContextBuilder`:

Java

```
// Using the default round-based behaviour
GameContextBuilder.create(this)
    .behaviour(RoundBasedGameBehaviour.create(MyLobbyPhase.class, MyIngamePhase.class))
    // ... other settings ...
    .createGameContext();

// Using a custom stable-mode behaviour
GameContextBuilder.create(this)
    .behaviour(StableGameBehaviour.create()) // Use the custom behaviour
    // ... other settings ...
    .createGameContext();

```

By choosing or creating the appropriate `GameBehaviour`, you lay the foundation for your specific game mode's structure and initialization within the Venom framework. Details about implementing the actual `GamePhase` classes are covered separately.
