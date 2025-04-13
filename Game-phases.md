# Understanding GamePhases

In Venom, a `GamePhase` represents a distinct state or stage within the overall lifecycle of your game. Think of phases like "Lobby", "Ingame" or "Ending",, etc. The currently active `GamePhase` dictates the rules, available actions, player objectives, and general behavior of the game at that moment.

## The `GamePhase` Interface

The core `GamePhase` interface defines the essential contract for any game phase implementation.

* **`Component displayName(Locale locale)`**: Returns a user-friendly name for the phase, suitable for display in messages, scoreboards, or UIs. It accepts a `Locale` to allow for internationalization (translation).
* **`String internalName()`**: Provides a unique, non-localized, machine-readable identifier for the phase (e.g., "LOBBY", "INGAME"). This is often used in configuration files, logs, or internal logic.
* **`boolean ingamePhase()`**: A simple flag indicating whether this phase is considered the main "gameplay" period. This can influence game logic, such as how joining players are handled (e.g., become spectators if `ingamePhase()` is true).
* **`void onStart()`**: This method is called exactly *once* when the phase becomes active (after the previous phase's `onStop()` has completed). Use this method to set up everything required for this specific phase:
    * Start timers or countdowns.
    * Teleport players. (May already be done by Venom)	
    * Apply game rules (e.g., change gamemodes).
    * Give items or apply effects.
    * Register phase-specific event listeners (see `AbstractGamePhase`).
* **`void onStop()`**: This method is called exactly *once* just before the phase ends and transitions to a new one (before the next phase's `onStart()` begins). Use this for cleanup actions:
    * Stop timers.
    * Save data relevant to the completed phase.
    * Remove effects.
    * Unregister phase-specific listeners.

### `GamePhase` as an Event Listener

Crucially, the `GamePhase` interface extends Bukkit's `org.bukkit.event.Listener`. This means:

* **Direct Event Handling**: You can place `@EventHandler` annotated methods directly inside your `GamePhase` implementation class.
* **Automatic Registration**: When a phase becomes active (via `GameContextManipulator.changePhase`), Venom automatically registers the phase instance itself as a listener with Bukkit's `PluginManager`.
* **Automatic Unregistration**: When the phase stops, Venom automatically unregisters it.

This allows you to conveniently handle events that are only relevant during that specific phase directly within the phase class. For example, you might handle `BlockBreakEvent` differently in an `IngamePhase` compared to a `LobbyPhase`.

## `AbstractGamePhase` Base Class

While you can implement `GamePhase` directly, Venom provides `AbstractGamePhase`, a convenient base class that most custom phases should extend. It offers:

* **Boilerplate Implementation**: Provides standard implementations for `internalName()`, `ingamePhase()`, and `displayName()` (using `InternationalizationContext` for translation).
* **Context Access**: Stores and provides access to the `GameContext` (`context()`) and `InternationalizationContext` (`i18nContext`), typically injected via its constructor.
* **Listener Management (for Organization)**:
    * `registerEventListener(Listener listener)`: Manually registers an instance of another `Listener` class.
    * `registerEventListener(Class<? extends Listener> clazz)`: **This is the recommended approach for better organization.** It takes a `Listener` class, **instantiates it using the Guice `Injector`** (meaning the separate listener class supports Dependency Injection), and registers it.
    * `unregisterListeners()`: Unregisters *all* listeners that were added via the `registerEventListener` methods. This is automatically called in the base `onStop()` implementation.
    * **Benefit**: While you *can* put all `@EventHandler` methods directly in your phase class, it can become large and difficult to manage. Using `registerEventListener` allows you to **separate event handling logic into distinct listener classes**, making your main `GamePhase` class cleaner and focused on the core phase logic (like timers and state transitions).

## Example Phases (from `RoundBasedGameBehaviour`)

Venom includes standard implementations used by `RoundBasedGameBehaviour`:

* **`LobbyPhase`**:
    * **Purpose**: Manages the pre-game waiting period.
    * **`onStart()`**: Initializes the lobby countdown timer, sets up a task to check for minimum players.
    * **`onStop()`**: Cancels timers.
    * **Event Handling (`@EventHandler`s)**: Prevents actions like block breaking/placing, item dropping/pickup, damage, mob spawning, weather changes. Handles `PlayerJoinEvent` (setup player, check start condition) and `PlayerQuitEvent` (check stop condition). Manages player setup (teleport, gamemode, inventory). Triggers map voting if enabled. Handles team balancing via `PartyContext` if applicable.
* **`IngamePhase`**:
    * **Purpose**: Manages the main gameplay period.
    * **`onStart()`**: Sets up players for the game (teleport via `PlayerTeleporter`, clear inventory, give items/kits, set ingame gamemode, potentially set scoreboards).
    * **Event Handling (`@EventHandler`s)**: Handles `PlayerJoinEvent` (usually sets joining players as spectators), `PlayerQuitEvent` (broadcasts leave message, might trigger game end checks). Listens for `GameMapChangedEvent` to teleport players accordingly.
    * **`endGame(...)` Methods**: Provides ways to trigger the transition to the `EndingPhase`, passing winner information (players or teams).
* **`EndingPhase`**:
    * **Purpose**: Manages the post-game period.
    * **`onStart()`**: Initializes the end countdown, sets up players (teleport, gamemode), calls `GameEndingEvent`, broadcasts winner messages and titles.
    * **Event Handling (`@EventHandler`s)**: Prevents damage, hunger loss, weather changes. Handles `PlayerJoinEvent` (sets up joining player for ending screen).
    * **Countdown Logic**: Sends players to a lobby server (defined by `DefaultOptions.LOBBY_SERVER`) when the timer reaches zero and eventually shuts down the server.

## Implementing Custom Phases

To create your own game phase:

1.  **Create a Class**: Best practice is to extend `AbstractGamePhase`.
    ```java
    public class MyCustomPhase extends AbstractGamePhase {
        // Inject dependencies via constructor
        @Inject
        public MyCustomPhase(GameContext context, InternationalizationContext i18nContext /*, other dependencies */) {
            super(i18nContext, context, "MY_CUSTOM_PHASE", true); // Set internalName and ingamePhase flag
        }
        // ... implement methods ...
    }
    ```
2.  **Implement `onStart()`**: Add logic to set up the phase. Register external listeners here if needed:
    ```java
    @Override
    public void onStart() {
        super.onStart(); // Good practice, though base is empty
        // Start timers, teleport players, etc.
        registerEventListener(MyCustomPhaseBlockListener.class); // Register listener via DI
        registerEventListener(new MyCustomPhaseDamageListener(context())); // Register listener manually
    }
    ```
3.  **Implement `onStop()`**: Add cleanup logic. Remember `AbstractGamePhase` automatically unregisters listeners added via `registerEventListener` when `super.onStop()` is called.
    ```java
    @Override
    public void onStop() {
        // Stop timers, save data, etc.
        super.onStop(); // Unregisters listeners added via registerEventListener
    }
    ```
4.  **Add Event Handlers**: Either directly in the phase class using `@EventHandler` or in separate listener classes registered via `registerEventListener`.
5.  **Ensure Injectability**: Make sure Guice can create your phase instance. Usually, this means annotating it with `@Singleton` or ensuring it's bound correctly in a Guice `Module` (often handled by your custom `GameBehaviour`).

By defining custom `GamePhase` implementations and orchestrating transitions between them (often triggered by events within a phase or logic in your `GameBehaviour`), you can build complex and unique game lifecycles using Venom.

