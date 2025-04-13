# Built-in Venom Features

Venom includes several helpful utility components designed to simplify common game development tasks, such as managing cooldowns, creating timers, and handling interactive inventory items. These features are often implemented as Singletons, making them easily accessible via Dependency Injection.

---

## `CooldownComponent`

* **Purpose**: Provides a simple, server-wide mechanism for implementing time-based cooldowns or rate limits for actions on a per-player, per-identifier basis. This is useful for player abilities, special commands, or interactions that shouldn't be spammable.
* **Type**: `@Singleton`. Inject it or use its static methods after ensuring an instance exists (which Venom usually handles if component scanning is active).
* **Usage**:
    * **`CooldownComponent.fireCooldown(UUID uuid, String name, long duration)`**: Starts or resets a cooldown for the player specified by `uuid`.
        * `name`: A unique string identifying the specific cooldown (e.g., `"ability.dash"`, `"command.home"`, `"interaction.shop"`).
        * `duration`: The length of the cooldown in **milliseconds**.
    * **`CooldownComponent.hasCooldown(UUID uuid, String name)`**: Checks if the player identified by `uuid` currently has an *active* cooldown associated with the given `name`. Returns `true` if the time since the last `fireCooldown` for this name/uuid is less than or equal to the specified duration; otherwise, returns `false`.

* **Example**: Preventing ability spam.

```java
@Inject CooldownComponent cooldownComponent;
@Inject InternationalizationContext i18n;

// Inside an event handler or command executor...
Player player = event.getPlayer();
UUID playerUUID = player.getUniqueId();
String abilityName = "special_attack";
long cooldownDuration = 5000; // 5 seconds in milliseconds

if (CooldownComponent.hasCooldown(playerUUID, abilityName)) {
    // Player is still on cooldown
    i18n.sendMessage(player, "Messages.ability.onCooldown", decorator -> {
       decorator.setDefaultMessage(() -> "<red>Ability is still on cooldown!");
       // Could potentially calculate remaining time and add as argument
    });
    return; // Stop processing
}

// Player can use the ability
performSpecialAttack(player);

// Put the ability on cooldown
CooldownComponent.fireCooldown(playerUUID, abilityName, cooldownDuration);

i18n.sendMessage(player, "Messages.ability.used", decorator -> {
    decorator.setDefaultMessage(() -> "<green>Special attack used!");
});

```

----------

## `Countdown`

-   **Purpose**: A reusable class for creating simple countdown timers that execute actions every second and perform a final action when reaching zero. Uses the Bukkit scheduler.
    
-   **Type**: Standard Java class. You create instances (`new Countdown()`) where needed. It is _not_ a singleton.
    
-   **Usage**:
    
    -   **Instantiation**: `Countdown myTimer = new Countdown();`
    -   **Adding Actions (`addConsumer`)**: Register actions to be performed each second. The lambda receives the remaining seconds.
        
        ```java
        myTimer.addConsumer(secondsLeft -> {
            if (secondsLeft > 0 && secondsLeft % 10 == 0) {
                Bukkit.broadcast(Component.text(secondsLeft + " seconds remaining!"));
            }
        });
        
        ```
        
    -   **Starting (`startCountdown`)**: Begins the countdown. Requires your `JavaPlugin` instance and the starting value in seconds.
        
        ```java
        myTimer.startCountdown(myPluginInstance, 60); // Start a 60-second timer
        
        ```
        
    -   **Stopping (`stopCountdown`)**: Manually cancels the countdown task. It also stops automatically upon reaching 0.
        
        ```java
        myTimer.stopCountdown();
        
        ```
        
    -   **Getting/Setting Value (`countdownValue()`, `countdownValue(int)`)**: Access or modify the current countdown value.
    -   **Custom Tick Logic (`onTick()`)**: This method is called every second _after_ all consumers have run. You can **override** this method in a subclass of `Countdown` for more complex per-tick logic that doesn't fit neatly into a simple consumer (e.g., complex visual updates). The base implementation does nothing.
-   **Example**: A simple lobby countdown timer.
    

```java
import de.exceptionflug.projectvenom.game.feature.countdown.Countdown;
// ... other imports

public class LobbyManager {
    private final JavaPlugin plugin;
    private final InternationalizationContext i18n;
    private Countdown lobbyCountdown;

    @Inject
    public LobbyManager(JavaPlugin plugin, InternationalizationContext i18n) {
        this.plugin = plugin;
        this.i18n = i18n;
    }

    public void startLobbyTimer(int durationSeconds) {
        if (lobbyCountdown != null && lobbyCountdown.countdownValue() > 0) {
            lobbyCountdown.stopCountdown(); // Stop previous if running
        }

        lobbyCountdown = new Countdown() {
            // Example overriding onTick to update XP bars
            @Override
            public void onTick() {
                int currentValue = countdownValue();
                float totalDuration = (float) durationSeconds; // Need original duration
                float exp = currentValue > 0 ? (float) currentValue / totalDuration : 0f;
                exp = Math.max(0f, Math.min(1f, exp)); // Clamp between 0 and 1

                for (Player p : Bukkit.getOnlinePlayers()) {
                    p.setLevel(currentValue);
                    p.setExp(exp);
                }
            }
        };

        // Add a consumer for broadcasting messages
        lobbyCountdown.addConsumer(secondsLeft -> {
            if (secondsLeft == 0) {
                i18n.broadcast(Bukkit.getOnlinePlayers(), "Messages.lobby.start", d -> d.setDefaultMessage(() -> "<green>Game starting!"));
                // Trigger phase change here...
            } else if (secondsLeft <= 5 || secondsLeft % 10 == 0) {
                 i18n.broadcast(Bukkit.getOnlinePlayers(), "Messages.lobby.countdown", d -> {
                    d.setDefaultMessage(() -> "Game starts in <yellow>%seconds% seconds");
                    d.setArgument("seconds", Integer.toString(secondsLeft));
                    d.setCount(secondsLeft); // For potential pluralization
                 });
            }
        });

        lobbyCountdown.startCountdown(plugin, durationSeconds);
    }

    public void cancelLobbyTimer() {
        if (lobbyCountdown != null) {
            lobbyCountdown.stopCountdown();
            // Reset player XP/Level if desired
             for (Player p : Bukkit.getOnlinePlayers()) {
                 p.setLevel(0);
                 p.setExp(0f);
             }
        }
    }
}

```

----------

## `HotbarItemComponent`

-   **Purpose**: A utility for creating interactive `ItemStack`s, usually placed in the player's hotbar. Clicking these items triggers custom code via a handler, and the component automatically cancels default interactions (like item use or inventory movement). Ideal for lobby selectors, ability activation items, profile viewers, etc.
    
-   **Type**: `@Singleton` and `Listener`. It registers its own event handlers automatically to manage the interactions.
    
-   **Usage**:
    
    -   **`HotbarItemComponent.addItem(Player player, int slot, ItemStack stack, HotbarItemClickHandler clickHandler)`**: Places the item in a specific inventory `slot`.
    -   **`HotbarItemComponent.addItem(Player player, ItemStack stack, HotbarItemClickHandler clickHandler)`**: Places the item in the first available empty slot in the inventory.
    -   **Item Setup**: Before calling `addItem`, you create a standard `ItemStack`. The component will automatically add a hidden Persistent Data Container tag with a unique ID to track the item.
    -   **`HotbarItemClickHandler`**: This is a functional interface (`void handle(Player player, PlayerInteractEvent event)`). You provide an implementation (usually a lambda) defining the action to perform when the corresponding item is right-clicked or left-clicked (but not on a specific entity/block, generally air or block interaction).
-   **Behavior**: The component listens for `PlayerInteractEvent` and `InventoryClickEvent`.
    
    -   On `PlayerInteractEvent`: If the interacted item is one managed by the component, it cancels the event and executes the associated `HotbarItemClickHandler`.
    -   On `InventoryClickEvent`: If the clicked item (in the inventory or via hotbar number key) is managed by the component, it cancels the event to prevent players from moving or dropping these special items.
-   **Example**: Creating a "Return to Hub" item in the lobby.
    

```java
import de.exceptionflug.projectvenom.game.feature.hotbar.HotbarItemComponent;
import de.exceptionflug.projectvenom.game.feature.hotbar.HotbarItemClickHandler;
// ... other imports

public class LobbyItemManager {

    public void giveLobbyItems(Player player) {
        ItemStack hubItem = new ItemStack(Material.NETHER_STAR);
        ItemMeta meta = hubItem.getItemMeta();
        meta.displayName(Component.text("Return to Hub", NamedTextColor.GREEN));
        meta.lore(List.of(Component.text("Click to go back to the main lobby!", NamedTextColor.GRAY)));
        hubItem.setItemMeta(meta);

        // Define what happens when the item is clicked
        HotbarItemClickHandler hubClickHandler = (clickedPlayer, interactEvent) -> {
            clickedPlayer.sendMessage(Component.text("Connecting you to the Hub...", NamedTextColor.YELLOW));
            // Example: Use BungeeCord plugin messaging channel
            ConnectUtil.connectToBungeeServer(clickedPlayer, "hub");
        };

        // Add the item to the player's 9th hotbar slot (index 8)
        HotbarItemComponent.addItem(player, 8, hubItem, hubClickHandler);
    }
}

```
