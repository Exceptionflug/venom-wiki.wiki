# Understanding GamePlayer

The `GamePlayer` class is Venom's enhanced wrapper around Bukkit's standard `Player` object. It provides a way to associate game-specific data and states with each player participating in your Venom game instance. Instead of directly managing player states with HashMaps or similar structures tied to UUIDs, `GamePlayer` encapsulates this information cleanly.

You typically obtain `GamePlayer` instances from the `GameContext` using `context.player(bukkitPlayer)` or `context.player(uuid)`. These instances are created behind the scenes by a `GamePlayerFactory` when a player joins (the default factory creates base `GamePlayer` objects, but you can provide a custom factory for custom `GamePlayer` subclasses).

## Core Properties and Methods

* **`Player handle()`**: Retrieves the underlying Bukkit `Player` object, allowing you to call standard Bukkit API methods.
* **`GameContext context()`**: Gets the `GameContext` instance this player is associated with.

### Spectator State

* **`boolean spectator()`**: Returns `true` if the player is currently marked as a spectator within the game logic, `false` otherwise.
* **`void setSpectator(boolean teleport)`**: Transitions the player into spectator mode. This performs several actions:
    * Sets the `spectator` flag to `true`.
    * Sets Bukkit GameMode to `SURVIVAL` (common practice for custom spectator modes to allow flight without potential creative mode exploits, actual visibility/interaction handled separately).
    * Enables flight (`setAllowFlight(true)`) and makes the player fly (`setFlying(true)`).
    * Clears the player's inventory and armor slots.
    * Calls the `giveSpectatorItems()` method (a hook for custom items).
    * Disables entity collision (`setCollidable(false)`).
    * Hides the player from all other non-spectating players using `player.hidePlayer()`.
    * Applies the spectator prefix (from `DefaultOptions.SPECTATOR_PREFIX`).
    * Optionally (`teleport = true`), teleports the player to the current map's spectator spawn point (`map.spectatorSpawn()`).
* **`void setAlive(boolean teleport)`**: Transitions the player out of spectator mode back into a playing state. This reverses many `setSpectator` actions:
    * Sets the `spectator` flag to `false`.
    * Sets the Bukkit GameMode (often back to `SURVIVAL` or the default ingame mode).
    * Disables flight.
    * Clears inventory and armor.
    * Calls `giveIngameItems()` (a hook for kits/starting gear).
    * Shows the player to all other players using `player.showPlayer()`.
    * Restores the player's team/default prefix.
    * Optionally (`teleport = true`), teleports the player to their appropriate map spawn point (`map.playerTeleporter().location(this)`).

### Team Association

* **`<T extends GameTeam> T team()`**: Returns the `GameTeam` instance the player currently belongs to. Returns `null` if the game is not team-based or the player is unassigned.
* **`void team(GameTeam team)`**: (Internal use) Sets the player's team. Usually called by team balancing or joining logic.

### Display Names, Prefixes, and Suffixes

* **`Component coloredName()`**: Returns the player's name as an Adventure `Component` styled with the appropriate color. If in a team (and not spectator), it uses the team's color. Otherwise, it uses the color from the player's custom `prefix`. If no team or prefix applies, it returns the plain name. This is often the preferred way to display player names.
* **`Component prefixedName()`**: Returns the player's `prefix` component prepended to their `coloredName`.
* **`Component prefix()`**: Gets the raw custom prefix `Component` assigned to this player (may be overridden by team prefix).
* **`void prefix(Component prefix)`**: Sets a custom prefix `Component` for the player. Fires a `PlayerPrefixChangedEvent`. Note: Team prefixes often take precedence for non-spectators.
* **`Component suffix()`**: Gets the `Component` intended for use as the player's suffix in the tab list (player list). Defaults to `Component.empty()`.
* **`void suffix(Component suffix)`**: Sets the tab list suffix `Component`.

### Tab List Sorting

* **`int playerListWeight()`**: Returns the weight used for sorting this player in the tab list. If the player is in a team, it typically returns the team's weight. Otherwise, it returns the player's custom weight (defaulting to 0). Spectators often ignore this. Higher weights usually appear lower in the list.
* **`void playerListWeight(int playerListWeight)`**: Sets a custom sorting weight for the player. Fires a `PlayerPrefixChangedEvent`.
* **`void prefixAndWeight(Component prefix, int playerListWeight)`**: A convenience method to set both the custom prefix and weight simultaneously. Fires one `PlayerPrefixChangedEvent`.

### Skin Management

* **`UUID skinUniqueId()`**: Returns the UUID used to fetch this player's skin textures. By default, it's the player's own UUID.
* **`void skinUniqueId(UUID skinUniqueId)`**: Sets a *different* UUID to fetch skin data from. This is useful for implementing NPC appearances or disguise systems where you want the player object to visually look like another player or account.

### Statistics

* **`Statistics statistics()`**: Retrieves the `Statistics` object for this player from the `GameContext`. This allows you to get or update game stats tracked for this player during the match (e.g., `statistics().increment(MyStats.KILLS)`).

## Lifecycle Hooks for Customization

`GamePlayer` includes several methods designed to be overridden in your custom subclasses. These act as hooks triggered at specific points in the game lifecycle, allowing you to inject game-specific logic:

* **`void giveSpectatorItems()`**: Called by `setSpectator(true)`. Override this to give spectators specific items (e.g., player compass, leave item).
* **`void giveLobbyItems()`**: Called when a player joins during the `LobbyPhase` (or potentially `setAlive` in lobby). Override to give lobby-specific items (e.g., profile viewer, voting compass, cosmetic selectors).
* **`void giveIngameItems()`**: Called by `setAlive(true)` and typically at the start of the `IngamePhase`. Override to give players their starting kits, weapons, tools, or class-specific items.
* **`void giveEndingItems()`**: Called at the start of the `EndingPhase`. Override to give end-screen items (e.g., play again compass, return to lobby item).
* **`void setIngameScoreboard()`**: Called at the start of the `IngamePhase`. Override to set up and display the player's main game scoreboard.

## Customizing `GamePlayer`

If you need to store additional data per player (e.g., mana, energy, custom stats, class selection) or want to implement the item/scoreboard hooks, you must create a custom `GamePlayer` implementation:

1.  **Create Subclass**:
    ```java
    public class MyGamePlayer extends GamePlayer {
        private int mana;

        // Constructor MUST match expected factory signature
        protected MyGamePlayer(Player handle, GameContext context) {
            super(handle, context);
            this.mana = 100; // Example initial value
        }

        public int getMana() { return mana; }
        public void setMana(int mana) { this.mana = mana; }

        @Override
        public void giveLobbyItems() {
            super.giveLobbyItems(); // Keep default behavior if needed
            handle().getInventory().setItem(8, new ItemStack(Material.COMPASS)); // Example item
            handle().sendMessage("You received lobby items!");
        }

        @Override
        public void giveIngameItems() {
           // Give specific kit based on a selection or role
        }
        // Override other methods as needed...
    }
    ```
2.  **Create Factory**: Implement `GamePlayerFactory` to create instances of your subclass.
    ```java
    import de.exceptionflug.projectvenom.game.player.GamePlayerFactory;
    // ... other imports

    public class MyGamePlayerFactory implements GamePlayerFactory {
        @Override
        public GamePlayer create(Player player, GameContext context) {
            return new MyGamePlayer(player, context); // Return instance of your custom class
        }

        // Optional: Static factory method if preferred
        public static MyGamePlayerFactory createFactory() {
            return new MyGamePlayerFactory();
        }
    }
    ```
3.  **Register Factory**: Tell Venom to use your factory in the `GameContextBuilder`.
    ```java
    GameContextBuilder.create(this)
        .gamePlayerFactory(MyGamePlayerFactory.createFactory()) // Use your factory
        // ... other builder settings ...
        .createGameContext();
    ```

Now, whenever you get a player using `context.player(...)`, you can cast it to your custom type (`MyGamePlayer`) to access your added fields/methods, and your overridden hook methods will be called automatically at the appropriate times.
