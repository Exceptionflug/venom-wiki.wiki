# Understanding Map Configuration Files

Besides the main `game.yml`, each map available for your game typically has its own configuration file, usually located in a `maps/` subdirectory within your plugin's data folder (e.g., `/plugins/YourPluginName/maps/default.yml`, corresponding to the map named `default` in `game.yml`).
The map worlds are located in a seperate `maps` folder inside the root of the game server.

These files define specific details and locations for that particular map. Let's break down the structure using the example provided:

```yaml
Map:
   builders: 'Wunderkiste von Eptix' # Example builder credit
   spectatorSpawn:
      x: -28.5
      y: 10.0
      z: 0.5
      yaw: -90.0
      pitch: 0.0
      world: default # Often the map's specific world name
Spawns:
   # Spawn definitions depend on the PlayerTeleporter being used
   # Example for PerPlayerTeleporter:
   0:
      x: -28.5
      y: 10.0
      z: 0.5
      yaw: -90.0
      pitch: 0.0
      world: default
   1:
      x: -20.5
      y: 10.0
      z: 10.5
      yaw: -180.0
      pitch: 0.0
      world: default
   # Example for PerTeamTeleporter (assuming RED and BLUE teams):
   # RED:
   #    x: -50.0
   #    y: 12.0
   #    z: 0.0
   #    yaw: 90.0
   #    pitch: 0.0
   #    world: default
   # BLUE:
   #    x: 50.0
   #    y: 12.0
   #    z: 0.0
   #    yaw: -90.0
   #    pitch: 0.0
   #    world: default

```

----------

### 1. `Map` Section

This section contains general metadata about the map.

-   **`builders`**: `'Wunderkiste von Eptix'`
    -   **Purpose**: A string field to credit the creator(s) or builder(s) of the map. This is often displayed in-game.
-   **`spectatorSpawn`**: (Location Object)
    -   **Purpose**: Defines the location where players are teleported when they become spectators _after_ the game has started on this specific map. This is distinct from the main lobby spawn.
    -   **Structure**: Contains `x`, `y`, `z` coordinates, `yaw` (horizontal rotation), `pitch` (vertical rotation), and the `world` name where the spectator spawn is located. The world name usually corresponds to the world containing the map's playable area.

----------

### 2. `Spawns` Section

This crucial section defines the starting locations for players or teams when the game begins on this map. **The way this section needs to be configured depends entirely on the type of Player Teleporter being used.** Venom automatically selects the appropriate teleporter based on whether the game is team-based (i.e., if a `GameTeamFactory` was provided to the `GameContextBuilder`).

#### How `Spawns` Works with `PerPlayerTeleporter`

-   **Use Case**: Typically used for non-team games like Free-for-All (FFA), solo modes, or any game where each player needs an individual starting point.
-   **Configuration**: Expects **numeric keys** starting from `0`. Each key (`0`, `1`, `2`, ...) represents a distinct spawn location.
    
    ```yaml
    Spawns:
      0:
         x: -28.5
         y: 10.0
         # ... other location details
      1:
         x: -20.5
         y: 10.0
         z: 10.5
         # ... other location details
      2:
         x: -15.0
         y: 10.0
         z: -5.0
         # ... other location details
      # Add as many spawns as needed (e.g., up to maxPlayers)
    
    ```
    
-   **Behavior**: When teleporting players, the `PerPlayerTeleporter` iterates through these numeric spawns (`Spawns.0`, `Spawns.1`, `Spawns.2`, ...), assigning one location to each player. If there are more players than defined spawn points, it wraps around and starts assigning from `Spawns.0` again.

#### How `Spawns` Works with `PerTeamTeleporter`

-   **Use Case**: Used for team-based games (e.g., Team Deathmatch, Capture the Flag).
-   **Configuration**: Expects **keys that match the names of the Team Colors** defined in your game's `TeamColorProvider` (which is often based on standard Minecraft color names like `RED`, `BLUE`, `GREEN`, `YELLOW`, etc.). Each key represents the single spawn location for _all_ players on that team.
    
    ```yaml
    Spawns:
      # Key names MUST match TeamColor enum/provider names
      RED:
         x: -50.0
         y: 12.0
         z: 0.0
         yaw: 90.0
         pitch: 0.0
         world: default
      BLUE:
         x: 50.0
         y: 12.0
         z: 0.0
         yaw: -90.0
         pitch: 0.0
         world: default
      # Add entries for other possible teams (e.g., GREEN, YELLOW) if applicable
      # GREEN:
      #   x: 0.0
      #   y: 12.0
      #   z: -50.0
      #   # ... other location details
    
    ```
    
-   **Behavior**: When teleporting players, the `PerTeamTeleporter` looks up the spawn location corresponding to each player's team color (e.g., all players on the RED team get teleported to the location defined under `Spawns.RED`).

----------

### Custom values

You can use the configuration object in your own `AbstractMap` implementation to add own game related config values. You can also use the predefined `locationFromConfig(path)` Method to easily get locations from the map config.
