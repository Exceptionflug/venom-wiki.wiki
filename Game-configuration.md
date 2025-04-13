
# Understanding the game.yml Configuration

The `game.yml` file, typically located in your plugin's data folder (`/plugins/YourPluginName/game.yml`), serves as the central configuration hub for your Venom game. It defines various parameters controlling game flow, player limits, lobby settings, map selection, and more. Venom reads these settings when the `GameContext` is created.

Here's a breakdown of the sections and options from the example:

---

### 1. `ending` Section

This section contains settings related to the phase *after* the main gameplay concludes (often referred to as the post-game or ending phase).

* **`timer.start`**: `15`
    * **Purpose**: Defines the duration (in seconds) of the ending phase. After this timer expires, actions like sending players back to a main lobby server might occur.
* **`lobbyServer`**: `lobby`
    * **Purpose**: Specifies the name of the BungeeCord server to which players should be sent after the ending phase timer completes. This requires a BungeeCord setup and the server name `lobby` to exist in the BungeeCord configuration.

---

### 2. `game` Section

This section holds general settings that apply to the overall game experience.

* **`saveStats`**: `false`
    * **Purpose**: Determines whether player statistics gathered during the game should be saved persistently. Setting this to `true` usually requires additional setup or integration with a database or file storage system, which is not part of the core Venom framework itself but rather implemented in your specific game plugin or a separate statistics handling plugin.
* **`maxPlayers`**: `20`
    * **Purpose**: Sets the maximum number of players allowed to be simultaneously connected to this game server/instance. This often corresponds to the server's slot count.
* **`spectatorPrefix`**: `<gray>`
    * **Purpose**: Defines a prefix (using standard Minecraft/MiniMessage color/format codes) that is added to the display names of players who are in spectator mode. This helps distinguish them in chat or the player list.
* **`name`**: `MyGame`
    * **Purpose**: A human-readable name for the game mode. This might be used in display messages, scoreboards, or server lists.
* **`kickWhenFull`**: `true`
    * **Purpose**: If set to `true`, when the server is at `maxPlayers` and not ingame yet, it will kick a player that does not have the `venom.joinkickfull` permission, if the joining player has it instead.
* **`replay`**: `false`
    * **Purpose**: Indicates whether a replay system is enabled for this game. Similar to `saveStats`, enabling this (`true`) requires integration with a separate replay recording plugin or system.
* **`gamemode`**: `SURVIVAL`
    * **Purpose**: Specifies the default Bukkit `GameMode` (e.g., `SURVIVAL`, `CREATIVE`, `ADVENTURE`, `SPECTATOR`) that players will be set to during the main gameplay phase.
* **`handleChat`**: `true`
    * **Purpose**: If `true`, Venom (or the specific game implementation) may take control of chat formatting, potentially adding prefixes, handling team chat, or applying other modifications. If `false`, chat handling is likely left to Bukkit defaults or other chat management plugins.
* **`handleDisplay`**: `true`
	* **Purpose**: If `true`, Venom (or the specific game implementation) may take control of player list and nametag formatting, potentially adding prefixes, or applying other modifications. If `false`, player list and name tag handling is likely left to Bukkit defaults or other chat management plugins.
---

### 3. `lobby` Section

This section configures the pre-game phase where players gather before the match starts.

* **`mapVoting.enabled`**: `false`
    * **Purpose**: If set to `true`, enables a map voting system during the lobby phase, allowing players to choose the next map to be played. Requires corresponding map voting logic to be implemented or configured.
* **`timer.start`**: `60`
    * **Purpose**: Defines the initial duration (in seconds) of the lobby countdown timer. This timer typically starts or continues once the `minPlayers` requirement is met.
* **`spawn`**: (Location object)
    * `x: 0.5`, `y: 0.0`, `z: 0.5`: The coordinates for the lobby spawn point.
    * `pitch: 0.0`: The vertical viewing angle (up/down).
    * `world: world`: The name of the world where the lobby spawn point is located.
    * `yaw: 0.0`: The horizontal viewing angle (left/right).
    * **Purpose**: Defines the exact location where players appear when they join the server or the lobby phase begins.
* **`minPlayers`**: `2`
    * **Purpose**: Specifies the minimum number of players required to be present in the lobby for the countdown (`lobby.timer.start`) to begin or continue.

---

### 4. `maps` Section

This section lists the maps that are available to be played in this game mode.

* **`- default`**:
    * **Purpose**: This is a list entry. Each item in the list represents the *internal name* of a map. Venom's `MapPool` (by default) uses these names to identify and load map configurations. Typically, there would be corresponding configuration files (e.g., `/plugins/YourPluginName/maps/default.yml`) or data associated with each map listed here. In this simple example, only one map named "default" is declared. You would add more entries (e.g., `- map_desert`, `- map_winter`) to make other maps available.

---

### Custom Options

Remember that developers can define their own custom options using Venom's `Configurator` and `Option` system (like the `BuildItOptions` mentioned in the code example). These custom options would also appear in the `game.yml` file, typically under the relevant section or potentially a new top-level section, depending on how they are defined in the code.
