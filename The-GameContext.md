# Understanding GameContext

The `GameContext` class is arguably the most crucial class in the Venom framework. It acts as the central nervous system or the "heart" of your running game instance. It holds references to nearly all major components, manages the overall game state, provides access to player data, configurations, and facilitates communication between different parts of the game logic.

**Key Points:**

* It can **only** be created using the `GameContextBuilder`.
* It's typically **injected** into other components (like `GamePhase`s, Listeners, CommandExecutors) using Guice's `@Inject` annotation, providing easy access to the game's state and services.

```java
@Singleton
public class MyGameService {
    private final GameContext context;
    private final InternationalizationContext i18n;

    @Inject
    public MyGameService(GameContext context, InternationalizationContext i18n) {
        this.context = context;
        this.i18n = i18n;
    }

    public void doSomethingWithGameData() {
        GamePhase currentPhase = context.phase();
        int playerCount = context.players().size();
        // ... access other context data ...
    }
}

```

## Accessing Core Components and State

The `GameContext` provides getter methods to access essential parts of the game:

-   **`JavaPlugin plugin()`**: Returns the instance of your Bukkit `JavaPlugin` that this game context belongs to.
-   **`Injector injector()`**: Returns the Guice `Injector` instance associated with this context. While direct use is possible, prefer constructor or field injection (`@Inject`) for retrieving dependencies.
-   **`Yaml gameConfiguration()`**: Returns the `Yaml` object (from the SimplixStorage library) representing the main `game.yml` configuration file loaded for this game.
-   **`<T extends GameBehaviour> T behaviour()`**: Returns the `GameBehaviour` instance that defines the lifecycle and initialization logic for this game mode.
-   **`<T extends GamePhase> T phase()`**: Returns the currently active `GamePhase` object (e.g., an instance of `LobbyPhase`, `IngamePhase`). This tells you the current stage of the game.
-   **`MapPool mapPool()`**: Returns the `MapPool` instance responsible for managing the available maps, handling voting (if enabled), and triggering map loading via its `MapLoader`.
-   **`<T extends AbstractGameMap> T currentMap()`**: Returns the `AbstractGameMap` instance representing the map that is currently loaded and active for gameplay.
-   **`TeamContext teamContext()`**: Returns the `TeamContext` which manages teams, players within teams, and team-related settings. Returns `null` if the game was not configured as a team game (i.e., no `GameTeamFactory` was provided during setup).
-   **`boolean teamGame()`**: A convenience method that simply returns `true` if `teamContext()` is not `null`.
-   **`ScoreboardLibrary scoreboardLibrary()`**: Returns the instance of `net.megavex.scoreboardlibrary.api.ScoreboardLibrary` used for creating and managing per-player scoreboards. Note: If the library fails to initialize (e.g., incompatible server version), this might return a `NoopScoreboardLibrary` which does nothing.

## Player Management

`GameContext` keeps track of all players currently involved in the game instance:

-   **`<T extends GamePlayer> T player(Player player)` / `<T extends GamePlayer> T player(UUID uuid)`**: The primary way to retrieve the `GamePlayer` wrapper object for a specific Bukkit `Player` or their `UUID`. This returns your custom `GamePlayer` subclass if you configured one via `GameContextBuilder.gamePlayerFactory(...)`. Returns `null` if the player is not currently tracked by the context (e.g., hasn't joined yet or has already fully left).
-   **`<T extends GamePlayer> List<T> players()`**: Returns a thread-safe List (`CopyOnWriteArrayList`) containing all currently tracked `GamePlayer` instances. Be mindful when iterating, as it creates a snapshot.
-   **`<T extends GamePlayer> List<T> alivePlayers()`**: Returns a new List containing only the `GamePlayer` instances who are _not_ currently spectators (`!player.spectator()`).
-   **`<T extends GamePlayer> List<T> spectators()`**: Returns a new List containing only the `GamePlayer` instances who _are_ currently spectators (`player.spectator()`).

_(Internal methods `addPlayer` and `removePlayer` are used by Venom's core listener logic when players join/leave the server and interact with the configured `GamePlayerFactory`.)_

## Configuration Access

-   **`<T> T optionValue(Option<T> option)`**: Retrieves the value for a specific configuration option defined by an `Option<T>` object.
    -   It looks up the `option.key()` in the `gameConfiguration()`.
    -   If the key exists, it returns the value, ensuring type safety.
    -   If the key _doesn't_ exist, it returns the `option.defaultValue()` and usually writes this default value back into the `game.yml` file for future use.
    -   It includes special handling for retrieving `Location` objects from the config.

## Statistics Management

-   **`Map<UUID, Statistics> statistics()`**: Returns the raw map holding all player `Statistics` objects, keyed by player UUID.
-   **`Statistics statistics(UUID uuid)`**: Retrieves the `Statistics` object for a specific player UUID. If the player has no statistics tracked yet, it creates and returns a new, empty `Statistics` object for them.
-   **`StatisticField[] availableStatisticFields()`**: Returns the array of `StatisticField` enum constants that were declared during the `GameContextBuilder` setup (via `.statisticFields(...)`). This defines which stats Venom might attempt to track or save.

## Utility Methods

-   **`void updateTabHeaderFooter()` / `void updateTabHeaderFooter(Player player)`**: Updates the header and footer of the player list (tab list) for all online players or a specific player. This process typically uses injected services like `InternationalizationContext` (for translations), `PlayerCountProvider`, and potentially the `Orchestrator` to generate dynamic content based on the current game state.
-   **`void pushOrchestratorUpdate()`**: Sends information about the current game state (phase name, map name, player count, max players) to the `Orchestrator` component. This is often used for integrating with external systems like server status websites, matchmaking services, or BungeeCord server management tools.

## Internal / Setup Methods

Methods like `phase(GamePhase phase)`, `currentMap(AbstractGameMap map)`, `injector(Injector injector)`, `behaviour(GameBehaviour behaviour)`, etc., are primarily used during the construction phase by the `GameContextBuilder` and later potentially by the `GameContextManipulator` to set the initial state or modify it under controlled circumstances (like phase or map changes). Developers interacting with an already built `GameContext` typically use the getter methods described above.
