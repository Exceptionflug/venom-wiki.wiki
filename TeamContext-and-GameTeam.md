# Understanding Teams in Venom

Venom provides an optional, integrated system for managing player teams within your game. This includes assigning players to teams, associating colors and prefixes, handling team-specific spawning (via `PerTeamTeleporter`), and providing automatic balancing logic.

## Enabling Team Mode

The team system is **disabled by default**. To enable it, you **must** provide an implementation of the `GameTeamFactory` interface when building your `GameContext`:

```java
import de.exceptionflug.projectvenom.game.team.GameTeam; // Default GameTeam implementation
import de.exceptionflug.projectvenom.game.team.GameTeamFactory;
// ... other imports

GameContextBuilder.create(this)
    // Provide a factory. This one uses the default GameTeam class.
    .gameTeamFactory(GameTeam::create) // Or use a factory for your custom GameTeam subclass
    // ... other builder settings ...
    .createGameContext();

```

Providing this factory signals Venom to initialize the team components. During the `GameContext` creation, an internal `TeamGameConfigurator` uses this factory, along with a `TeamColorProvider`, to set up the `TeamContext`.

## `TeamContext`

This class acts as the central hub for managing all teams within the current `GameContext`. If team mode is enabled, you can access it via `gameContext.teamContext()`.

-   **Responsibilities**:
    -   Holds the list of all active `GameTeam` instances for the match.
    -   Provides access to the `TeamAutoBalancer` for balancing logic.
    -   Allows retrieving specific teams or lists of teams.
-   **Creation**: It's created internally during `GameContext` setup based on the `GameTeamFactory`, `TeamColorProvider`, and the number of teams configured (usually via `TeamOptions.COUNT`).
-   **Key Methods**:
    -   **`<T extends GameTeam> List<T> teams()`**: Returns an unmodifiable list of all `GameTeam` instances.
    -   **`<T extends GameTeam> List<T> aliveTeams()`**: Returns a list of teams that have at least one member who is not a spectator.
    -   **`<T extends GameTeam> T team(TeamColorProvider.TeamColor color)`**: Retrieves the specific `GameTeam` instance associated with the given `TeamColor`. Returns `null` if no team with that color exists.
    -   **`TeamAutoBalancer balancer()`**: Returns the instance of the team balancer service.

## `GameTeam`

This class represents a single team within the game.

-   **Properties**:
    -   Each team has a unique `TeamColorProvider.TeamColor`.
    -   It maintains a `Set<GamePlayer>` of its current members.
    -   It has a `playerListWeight` used for sorting members in the tab list.
-   **Key Methods**:
    -   **`TeamColorProvider.TeamColor teamColor()`**: Gets the `TeamColor` of this team.
    -   **`Set<GamePlayer> members()`**: Returns the set of players currently in this team.
    -   **`boolean addPlayer(GamePlayer player)`**: Attempts to add a player to the team.
        -   Checks against the maximum team size (from `TeamOptions.MAX_PLAYERS`).
        -   Removes the player from their previous team, if any.
        -   Updates the `GamePlayer`'s internal team reference.
        -   Fires a `PlayerTeamChangedEvent`.
        -   Returns `true` if the player was successfully added, `false` if the team was full.
    -   **`boolean removePlayer(GamePlayer player)`**: Removes a player from the team.
        -   Updates the `GamePlayer`'s internal team reference to `null`.
        -   Fires a `PlayerTeamChangedEvent`.
        -   Returns `true` if the player was successfully removed, `false` if they weren't in the team.
    -   **`boolean alive()`**: Returns `true` if the team has at least one non-spectator member.
    -   **`int playerListWeight()` / `void playerListWeight(int weight)`**: Gets or sets the sorting weight for this team in the player list (tab list). This weight is typically applied to all team members for consistent sorting. Remember to update display providers (like scoreboards or tab lists) if you change this dynamically.
-   **Customization**: Like `GamePlayer`, you can create a subclass extending `GameTeam` to add custom team-specific data (e.g., team score, available upgrades, base location). To use your custom class, you must provide a corresponding custom `GameTeamFactory`.

## `GameTeamFactory` Interface

This is a simple functional interface with one method:

-   **`GameTeam create(GameContext gameContext, TeamColorProvider.TeamColor teamColor)`**: Defines how to create a `GameTeam` instance (either the default `GameTeam` or your custom subclass) for a given color within the specified context.

Providing an implementation of this interface (often as a method reference like `MyCustomTeam::create` or `GameTeam::create`) via `GameContextBuilder.gameTeamFactory(...)` is the **essential step** to activate the entire team system.

## `TeamColorProvider`

This singleton service provides information about the available team colors.

-   **`TeamColor teamColor(int index)`**: Retrieves a `TeamColor` based on its index (used during `TeamContext` initialization based on `TeamOptions.COUNT`).
-   **`TeamColor` Enum**: This nested enum defines the standard team colors (RED, BLUE, YELLOW, GREEN, etc.) and associated properties:
    -   **`teamPrefix()`**: The Adventure `Component` representing the color prefix (e.g., `§c`, `§9`). This is automatically applied to player names via `GamePlayer.coloredName()` / `GamePlayer.prefixedName()`.
    -   **`teamName(InternationalizationContext context, Locale locale)`**: Gets the localized display name for the team color (e.g., "Red Team", "Blaues Team") by looking up keys like `Messages.teamNames.RED` via the provided `InternationalizationContext`.
    -   **`bukkitColor()`**: The corresponding Bukkit `org.bukkit.Color`.
    -   **`blockSubID()`**: The legacy data value used for colored blocks/items like wool or stained glass.

## `TeamAutoBalancer`

This service aims to distribute players evenly across teams.

-   **Access**: Get it via `teamContext.balancer()`.
-   **Purpose**: To prevent situations where one team has significantly more players than another.
-   **`balanceTeams()` Method**: This is the core logic. When called:
    -   It iterates through teams, checking if they are "unfairly" balanced (size difference > 1 compared to others) or empty.
    -   It attempts to move players **who are not in a party** (checked via `PartyContext`) from the largest teams to the smallest teams to achieve balance.
    -   It assigns players currently without a team (`playersInNoTeam()`) to the smallest available teams.
    -   It logs its balancing actions.
-   **Helpers**: `biggestTeam()` and `smallestTeam()` find teams based on member count.
-   **Triggering**: Balancing can be triggered manually by calling `balanceTeams()`. It's often called automatically during the `LobbyPhase` if the `TeamOptions.AUTO_BALANCE` configuration option is enabled.

## Relevant Configuration (`TeamOptions`)

Several options, typically configured by adding `TeamOptions.class` to the `Configurator` in your `GameBehaviour`, control the team system (values read from `game.yml`):

-   **`TeamOptions.COUNT`**: The number of teams to create for the match.
-   **`TeamOptions.MAX_PLAYERS`**: The maximum number of players allowed in a single team.
-   **`TeamOptions.AUTO_BALANCE`**: A boolean indicating whether the `TeamAutoBalancer.balanceTeams()` should be run automatically at certain points (like the end of the lobby phase).
