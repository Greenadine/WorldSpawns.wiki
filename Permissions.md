| **Node**                       | **Description**                                                                 | **Default** |
|--------------------------------|---------------------------------------------------------------------------------|-------------|
| worldspawns.admin              | Gives access to all WorldSpawns commands.                                       | Op          |
| worldspawns.spawn.*            | Gives access to all spawn commands.                                             | Op          |
| worldspawns.hub.*              | Gives access to all hub commands.                                               | Op          |
| worldspawns.spawn              | Allows the player to teleport to spawn with '/spawn'.                           | True        |
| worldspawns.spawn.world.[name] | Allows players to teleport to a specific world's spawn.                         | Op          |
| worldspawns.spawn.world.*      | Allows players to teleport to any world's spawn.                                | Op          |
| worldspawns.spawn.manage       | Allows the player to set and clear spawns with '/spawn set' and '/spawn clear'. | Op          |
| worldspawns.hub                | Allows the player to teleport to the hub with '/hub'.                           | True        |
| worldspawns.hub.manage         | Allows the player to set and clear the hub with '/hub set' and '/hub clear'.    | Op          |
| worldspawns.newbie             | Allows the player to manage the spawn location for new players with '/newbie'.  | Op          |
| worldspawns.force              | Allows the player to skip teleport delays with e.g. '/spawn -force'.            | Op          |