# Built-in Venom Events

Beyond the standard Bukkit events, Venom fires its own set of custom events at specific points during the game's lifecycle or when significant state changes occur within the framework. Listening to these events allows your plugin to react precisely to Venom-specific actions and state transitions.

You listen to these events just like any standard Bukkit event, using `@EventHandler` in a registered `Listener` class.

---

### `GameEndingEvent`

* **Fired When**: At the very beginning of the `EndingPhase`, after the `endGame(...)` method has been called on the `IngamePhase` and winner information has been passed to the `EndingPhase`.
* **Purpose**: To signal that the main gameplay has concluded and the game is transitioning to its end state. Allows plugins to perform actions based on the game's outcome and winners.
* **Key Data**:
    * `List<GamePlayer> winners()`: Returns the list of individual winning players (if applicable).
    * `List<GameTeam> winnerTeams()`: Returns the list of winning teams (if applicable).
* **Cancellable**: No. This event is purely informational about a state that has already been decided.

---

### `GameMapChangeEvent`

* **Fired When**: *Before* the `GameContext`'s current map is about to be changed via `GameContextManipulator.changeMap(...)`. This happens before the old map's `Listener` is unregistered and before the new map's `onSelect()` is called.
* **Purpose**: Allows intervention *before* a map change occurs. You can inspect the old and new maps, potentially change the map being switched to, or cancel the change altogether.
* **Key Data**:
    * `T oldMap()`: The `AbstractGameMap` currently active.
    * `T newMap()`: The `AbstractGameMap` that is proposed to become active.
    * `void newMap(T newMap)`: Allows you to change the target map of the transition.
* **Cancellable**: Yes. Setting `setCancelled(true)` will prevent the map change from occurring.

---

### `GameMapChangedEvent`

* **Fired When**: *After* a map change has successfully completed via `GameContextManipulator.changeMap(...)`. This occurs after the new map has been set in the `GameContext`, its `onSelect()` method has been called, and it has been registered as a `Listener`.
* **Purpose**: To notify systems that the active map has changed. Useful for updating UI elements (like scoreboards showing the current map), loading map-specific resources, or triggering map-related logic.
* **Key Data**:
    * `T map()`: The new `AbstractGameMap` that is now active.
* **Cancellable**: Yes (implements `Cancellable`), however, cancelling this event typically has no effect as the map change has already fully occurred. It primarily serves an informational role.

---

### `GamePhaseChangeEvent`

* **Fired When**: *Before* the `GameContext`'s active `GamePhase` is about to be changed via `GameContextManipulator.changePhase(...)`. This happens before the old phase's `onStop()` is called and its `Listener` is unregistered.
* **Purpose**: Allows intervention *before* a phase transition. You can inspect the old and new phases, potentially change the target phase, or cancel the transition entirely.
* **Key Data**:
    * `GameContext gameContext()`: The context in which the change is happening.
    * `GamePhase oldPhase()`: The `GamePhase` currently active.
    * `GamePhase newPhase()`: The `GamePhase` that is proposed to become active.
    * `void newPhase(GamePhase newPhase)`: Allows you to change the target phase of the transition.
* **Cancellable**: Yes. Setting `setCancelled(true)` will prevent the phase change.

---

### `GamePlayerJoinEvent`

* **Fired When**: After a player successfully joins the server and *after* their corresponding `GamePlayer` object has been created by the `GamePlayerFactory` and added to the `GameContext`. This occurs shortly after the standard Bukkit `PlayerJoinEvent`.
* **Purpose**: Provides a reliable point to access the newly created `GamePlayer` object and perform Venom-specific setup for the joining player, knowing that the `GamePlayer` wrapper exists.
* **Key Data**:
    * `GameContext gameContext()`: The context the player joined.
    * `GamePlayer player()`: The `GamePlayer` instance for the joining player.
* **Cancellable**: No.

---

### `GamePlayerQuitEvent`

* **Fired When**: When a player leaves the server, just *before* their `GamePlayer` object is removed from the `GameContext`'s internal list. This occurs around the same time as the Bukkit `PlayerQuitEvent`.
* **Purpose**: Provides access to the `GamePlayer` object just before the player fully disconnects. Useful for performing final actions related to the player's game state, like saving statistics or performing game-specific cleanup.
* **Key Data**:
    * `GameContext gameContext()`: The context the player is leaving.
    * `GamePlayer player()`: The `GamePlayer` instance for the quitting player.
* **Cancellable**: No.

---

### `PlayerPrefixChangedEvent`

* **Fired When**: Whenever a player's display prefix or tab list weight is modified through methods like `GamePlayer.prefix()`, `GamePlayer.playerListWeight()`, or `GamePlayer.prefixAndWeight()`. It might also be fired implicitly when team changes affect the displayed prefix.
* **Purpose**: To signal that a player's visual representation (primarily prefix color/content and tab list sorting) may have changed. Systems like custom tab list managers or scoreboards should listen to this to know when to refresh a player's display.
* **Key Data**:
    * `GamePlayer player()`: The player whose prefix/weight was updated.
    * `Component prefix()`: A convenience method to get the player's *new* prefix directly from the `GamePlayer` object.
* **Cancellable**: No.

---

### `PlayerTeamChangedEvent`

* **Fired When**: After a player has been successfully added to or removed from a `GameTeam` using `GameTeam.addPlayer()` or `GameTeam.removePlayer()`.
* **Purpose**: To notify systems about changes in team composition. Useful for updating scoreboards, team-based UI elements, or game logic that depends on team membership.
* **Key Data**:
    * `GamePlayer player()`: The player who switched teams.
    * `GameTeam oldTeam()`: The team the player was previously on (can be `null` if they were not on a team).
    * `GameTeam newTeam()`: The team the player has now joined (can be `null` if they left a team without joining another).
* **Cancellable**: No.

---

## Listening to Events

You listen to these Venom events using the standard Bukkit API:

```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import de.exceptionflug.projectvenom.game.events.GamePhaseChangeEvent;
import de.exceptionflug.projectvenom.game.events.PlayerTeamChangedEvent;
// ... other imports

public class MyGameListener implements Listener {

    @Inject private GameContext context; // Example injection

    @EventHandler
    public void onPhaseChange(GamePhaseChangeEvent event) {
        // Only process events for our context if multiple Venom games run on one server (unlikely but possible)
        if (!event.gameContext().equals(context)) {
            return;
        }

        System.out.println("Phase changing from " + event.oldPhase().internalName() + " to " + event.newPhase().internalName());

        // Example: Prevent changing *out* of IngamePhase under certain conditions
        if (event.oldPhase().ingamePhase() && shouldPreventEnd()) {
            // event.setCancelled(true);
        }
    }

    @EventHandler
    public void onTeamChange(PlayerTeamChangedEvent event) {
        GamePlayer player = event.player();
        GameTeam newTeam = event.newTeam();
        GameTeam oldTeam = event.oldTeam();

        String oldTeamName = oldTeam != null ? oldTeam.teamColor().name() : "None";
        String newTeamName = newTeam != null ? newTeam.teamColor().name() : "None";

        System.out.println("Player " + player.handle().getName() + " changed team from " + oldTeamName + " to " + newTeamName);
        // Update scoreboard or other team displays for this player
    }

    private boolean shouldPreventEnd() {
        // Some custom logic
        return false;
    }
}

// Remember to register this listener class with Bukkit's PluginManager:
// Bukkit.getPluginManager().registerEvents(injector.getInstance(MyGameListener.class), plugin);

```

By utilizing these custom events, you can create plugins that deeply integrate with the Venom game flow and react appropriately to its specific state changes.
