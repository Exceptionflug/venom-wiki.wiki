# Internationalization (i18n) in Venom

Venom includes a robust system for internationalization (i18n), allowing your game messages, UI text, and other player-facing strings to be translated into multiple languages based on each player's locale settings. This system utilizes message keys, locale-specific configuration files, placeholder replacement, and the powerful MiniMessage format for styling.

## Core Component: `InternationalizationContext`

The central piece of the i18n system is the `InternationalizationContext` interface. You typically get an instance of this via Guice Dependency Injection in your classes (like `GamePhase`s, command executors, listeners, etc.).

```java
import com.google.inject.Inject;
// ... other imports

public class MyGameListener implements Listener {

    private final InternationalizationContext i18n;
    private final GameContext context;

    @Inject
    public MyGameListener(InternationalizationContext i18n, GameContext context) {
        this.i18n = i18n;
        this.context = context;
    }

    // ... listener methods using i18n ...
}

```

Key methods (prefer these over deprecated ones):

-   **`getLocale(UUID uuid)`**: Retrieves the `java.util.Locale` detected for the player with the given UUID.
-   **`sendMessage(Player player, String messageKey, Consumer<MessageDecorator> decoratorConsumer)`**: Sends a localized message directly to the specified player. This is the primary method for sending chat messages.
-   **`getMessage(Player player, String messageKey, Consumer<MessageDecorator> decoratorConsumer)`**: Retrieves the localized message as an Adventure `Component` for the player's locale. Useful for scoreboards, titles, item names, etc.
-   **`getMessage(Locale locale, String messageKey, Consumer<MessageDecorator> decoratorConsumer)`**: Retrieves the localized message as an Adventure `Component` for a specific `Locale`. Useful when you don't have a `Player` object or need a message for a fixed locale.
-   **`broadcast(Collection<? extends Player> receivers, String messageKey, Consumer<MessageDecorator> decoratorConsumer)`**: Sends a localized message to a collection of players, resolving the correct translation for each player's individual locale.

The `Consumer<MessageDecorator>` (often provided as a lambda expression `decorator -> { ... }`) is used to configure the message retrieval, providing default values and arguments (placeholders).

## Message Configuration (`messages.yml`)

Translations are typically defined in a YAML file, often located at `plugins/Venom/messages.yml`.

**Structure:**

-   Messages are organized using nested keys (e.g., `Messages.lobby.countdown`).
-   Under each message key, translations are provided for specific locale codes (e.g., `de_DE`, `en_US`, `fr_FR`).
-   The translated string uses the **MiniMessage** format for colors and styling (e.g., `<green>`, `<gold>`, `<hover>`, `<click>`).
-   Placeholders are defined within the translation strings using the format `%placeholder_name%`.

**Example Snippet (`messages.yml`):**

```yaml
Messages:
  lobby:
    countdown:
      # German translation using MiniMessage for color
      de_DE: Das Spiel beginnt in <yellow>%seconds% Sekunden
      # English translation (example)
      en_US: The game starts in <yellow>%seconds% seconds
    playerJoined:
      de_DE: <gold>%player% </gold><gray>hat das Spiel betreten [</gray><yellow>%players% </yellow><gray>/ </gray><yellow>%maxPlayers%</yellow><gray>]
      en_US: <gold>%player% </gold><gray>joined the game [</gray><yellow>%players% </yellow><gray>/ </gray><yellow>%maxPlayers%</yellow><gray>]
  # Example with pluralization potential (key structure might vary based on backend)
  secondsRemaining:
    singular:
      de_DE: <yellow>eine Sekunde</yellow> verbleibend
      en_US: <yellow>one second</yellow> remaining
    plural:
      de_DE: <yellow>%count% Sekunden</yellow> verbleibend
      en_US: <yellow>%count% seconds</yellow> remaining


```

## Configuring Messages with `MessageDecorator`

When using the modern `sendMessage` or `getMessage` methods, you provide a `Consumer<MessageDecorator>` lambda to configure how the message is processed:

-   **`setDefaultMessage(Supplier<String> supplier)`**: Provides a fallback message (as a MiniMessage OR legacy string) if no translation is found for the requested key and locale. The `Supplier` is used for lazy evaluation.
    
    ```java
    decorator -> decorator.setDefaultMessage(() -> "<red>Error: Message not found!")
    
    ```
    
-   **`setArgument(String argumentName, String value)`**: Replaces a placeholder (`%argumentName%` in the YAML) with a plain string value. Venom automatically converts the placeholder name to a MiniMessage tag (`<argumentName>`).
    
    ```java
    decorator -> decorator.setArgument("player", player.getName())
    
    ```
    
-   **`setArgument(String argumentName, Component value)`**: Replaces a placeholder with an Adventure `Component`. This allows embedding complex, pre-formatted components within your localized messages.
    
    ```java
    Component coloredName = gamePlayer.coloredName();
    decorator -> decorator.setArgument("player", coloredName)
    
    ```
    
-   **`setCount(int count)`**: **Crucial for pluralization.** You provide the numerical value relevant to the message. The underlying i18n engine _can_ use this count to select the appropriate plural form (e.g., singular vs. plural keys like `Messages.secondsRemaining.singular` vs `Messages.secondsRemaining.plural`, although the exact key structure depends on the i18n backend). Usually the count placeholder to use in the plural message form is `%count%` or `<count>`
    
    ```java
    int seconds = 5;
    // Tells the system the count is 5, potentially triggering plural forms
    decorator -> decorator.setCount(seconds)
    
    ```
    
-   **`setDefaultPluralMessage(Supplier<String> supplier)`**: Provides a fallback specifically for plural cases when `setCount` indicates a plural form is needed, but a specific plural translation key is missing.
-   **`setTranslatableComponent(boolean value)`**: Advanced setting, usually `false`. Set to `true` if the `messageKey` refers to a key used by Adventure's built-in translation system (for vanilla Minecraft translations). This is only used internally by the `VenomTranslator` implementation for supporting `TranslatableComponent`s

## Usage Examples

**1. Sending a simple message with a player name placeholder:**

```java
Player joiningPlayer = event.getPlayer();
int currentPlayers = Bukkit.getOnlinePlayers().size();
int maxPlayers = gameContext.optionValue(DefaultOptions.MAX_PLAYERS); // Get max players from config

i18n.broadcast(Bukkit.getOnlinePlayers(), "Messages.lobby.playerJoined", decorator -> {
    // Provide a default message in case the key is missing
    decorator.setDefaultMessage(() -> "<gold>%player%</gold> <gray>joined!</gray>");
    // Set the arguments (placeholders defined in messages.yml)
    decorator.setArgument("player", joiningPlayer.getName()); // Simple string replacement
    decorator.setArgument("players", Integer.toString(currentPlayers));
    decorator.setArgument("maxPlayers", Integer.toString(maxPlayers));
});

```

**2. Sending a countdown message with pluralization for "second" / "seconds":**

```java
int secondsLeft = 5; // Or 1, or any other number

i18n.broadcast(Bukkit.getOnlinePlayers(), "Messages.lobby.countdown", decorator -> {
    // Provide default messages for singular and plural
    decorator.setDefaultPluralMessage(() -> "Game starts in <yellow>%count% seconds</yellow>");
    decorator.setDefaultMessage(() -> "Game starts in <yellow>one second</yellow>");

    // Set the count - this allows the i18n system to choose
    // between singular/plural translation keys based on the value of secondsLeft.
    decorator.setCount(secondsLeft);
    // It is not necessary to set arguments. The i18n engine will do this for you.
});

// If secondsLeft was 1, and the i18n backend supports it, it might look for a key like
// 'Messages.lobby.countdown.singular' or use specific plural rules for the locale.
// If secondsLeft was 5, it would look for 'Messages.lobby.countdown.plural' or the base key.

```


**3. Getting a Component for a Title:**

```java
Player winner = ...;
Locale playerLocale = i18n.getLocale(winner.getUniqueId()); // Get player's locale or just pass the player

Component mainTitle = i18n.getMessage(playerLocale, "Titles.ending.winner.main", decorator -> {
    decorator.setDefaultMessage(() -> "<gold>Victory!");
});

Component subTitle = i18n.getMessage(playerLocale, "Titles.ending.winner.sub", decorator -> {
    decorator.setDefaultMessage(() -> "<gray>%winner% has won the game!");
    decorator.setArgument("winner", winner.getName());
});

winner.showTitle(Title.title(mainTitle, subTitle));

```
