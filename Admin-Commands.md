All commands require the permission node `united.dungeons.admin`.

The main command is `/uniteddungeonsadmin`. This guide uses the alias `/uda` for brevity.

## General admin commands

* `/uda reload [-all]` — Reloads plugin config data. If the `-all` flag is added, also reloads all dungeon data from files.
* `/uda toggledisplay <on|off>` — Renders particles for dungeon elements, room edges etc.

## Dungeon Commands

* `/uda dungeon ...`
    * `create <dungeon_name>` — Creates a new dungeon file and starts an edit session for it. The dungeon name must be unique. **Attention: use underscores (_) for spaces.**
    * `edit <dungeon_name>` — Starts an edit session for this dungeon. **All dungeon, room and room item commands below will apply to the user's current edit session.**
    * `delete` — Deletes the dungeon file.
    * `start` — Resets and starts the dungeon. If the dungeon is set to public, will also send a broadcast about the opening.
    * `start` — Resets and stops the dungeon.
    * `info` — Displays the current values of the various internal dungeon fields.
    * `set ...`
        * `name <new_name>` — Sets the name to a new one. The new name must be unique. *Attention: use underscores (_) for spaces.**
        * `description <a long description...>` — Sets the description that will be dispayed to players in the dungeon information screen.
        * `location` — Sets the location of the dungeon to the player's position, and moves all rooms and room contents to their new relative positions.
        * `warp` — Sets the location of the dungeon warp. This location is where players will be teleported when using the dungeon warp command, the entrance command, or when they get auto-teleported out due to cooldowns or other effects. **Must be outside of a dungeon room.**
        * `playerDetectionRange <number_in_blocks>` — How close a player needs to get to the dungeon in order for detailed checks (e.g. mob spawing conditions) to start
        * `ticksBeforeSleep <number_in_ticks>` — How many ticks need to pass without a player being in the detection range before the dungeon will stop detailed checks and go to sleep mode.
        * `isPublic <true|false>` — If true, the dungeon can be seen in the public dungeon list, and opening and completion of the dungeon will be publicly broadcasted.
        * `isLockable <true|false>` — If true, the dungeon can locked by player parties.
        * `locktime <number_in_seconds>` — How long a dungeon will stay locked to a player party when the lock command is used, before opening up again.
        * `cooldownTime <number_in_seconds>` — How long the dungeon will stay in cooldown after completion before it resets and opens up again.
        * `pulloutTime <number_in_seconds>` — How long players will have after completing the dungeon before they get auto-teleported back to the entrance.
        * `disableElytra <true|false>` — Disables the use of Elytras in the dungeon
        * `disableEnderpearls <true|false>` — Disables the use of Ender pearls in the dungeon
        * `disableWindcharges <true|false>` — Disables the use of wind charges in the dungeon

## Room commands

All room commands (except for `create`) require the editing player to be inside of the room they want to change.

* `/uda room ...`
    * `create <room_name> [width] [length]` — Creates a new room with default size 8, 8, 8. Use the optional arguments for width and length to create rooms with odd edge lengths. **Attention: use underscores (_) for spaces in the name.**
    * `delete` — Deletes the room and all contents.
    * `info` — Displays the current values of the various internal room fields.
    * `expand <x|y|z> <number>` — Expands the room along the chosen axis by the given number of blocks **on both sides**. The number can be negative to shrink.
    * `move <x|y|z> <number>` — Moves the room along the chosen axis by the given number of blocks. The number can be negative.
    * `state <edit|reset|complete>` — Sets the room to one of the three states:
        * Edit — Despawn all room elements.
        * Reset — Spawns barriers and lock chests, despawn rewards chest (simulates room reset)
        * Complete — Despawns barriers and lock chests, spawns reward chests (simulates room completion)
    * `set ...`
        * `name <new_name>` — Sets a new name for this room. **Attention: use underscores (_) for spaces.**
        * `showTitle <true|false>` — If true, players entering the room will see a title screen with the dungeon and room name.
        * `enableLocking <true|false>` — If true, this room can be used to start a dungeon party / lock the dungeon.
        * `mustBeCompleted <true|false>` — If true, the room must be solved (e.g. all lock chests and all spawners completed). A dungeon as a whole is only considered complete when **all rooms** with `mustBeCompleted = true` have been solved. _Rooms without solvable elements (like spawners) are considered solved by default._
        * `needsOtherRoomCompleted <room_name>` — If set to a room name, the provided room **must have been solved** before players are allowed to enter this room. (This is a measure against cheating, e.g. players skipping rooms by glitching through walls etc.)

## Loot Chest commands

Loot chests are spawned when a room is completed. All commands except `create` require the player to stand at the location of a loot chest.

* `/uda lootchest ...`
    * `create` — Creates a loot chest location at the player's position.
    * `remove` — Removes a loot chest location.
    * `info` — Displays the current values of the various internal loot chest fields.
    * `set ...`
        * `material <material_name>` — A Bukkit material to represent the loot chest. _Default: CHEST_
        * `facing <NORTH|SOUTH|EAST|WEST|UP|DOWN>` — Sets the direction the block will be facing on spawn, if supported by the block type. _Default: NORTH_
        * `loot <loot_string>` — Sets the fixed item loot table of this chest (see **Loot String Formatting** below).
        * `randomLoot <loot_string>` — sets the random item loot table of this chest (see **Loot String Formatting** below). The number of picks from this loot table is determined by `randomLootCount`.
        * `randomLootCount` — Sets how many times loot is picked from the `randomLoot` when the chest spawns.

### Loot String Formatting

The loot strings must adhere to the following format:

`<percentage>%<material_name>#<min_amount>[-<max_amount>];<percentage>%<material_name>#<min_amount>[-<max_amount>];...`

`<percentage>%` may be omitted, which will count as 100%.

For example:

`25%OAK_LOG#16-32;50%STONE#32-64;25%customitems:myitem#1`

A pick from this table will have
* 25% chance to return between 16 and 32 oak logs,
* 50% chance to return between 32 and 32 stone blocks,
* 25% chance to return 1 custom ItemsAdder item _myitem_ in the namespace _customitem_

If all combined chances are below 100%, the remaining percentages will return nothing. If all combined chances exceed 100%, they will be normalized to add up to 100% (e.g. 50% + 50% + 50% + 50% = 200% will effectively result in 25% + 25% + 25% + 25% = 100%) 

## Lock Chest Commands

Lock chests are chests that serve as "locks" for a room and need to be solved by placing required items into them. A room is only considered complete if **all** lock chests inside of it are solved (alongside other mechanics like spawners).

* `/uda lockchest ...`
    * `create` — Creates a lock chest location at the player's position.
    * `remove` — Removes a lock chest location.
    * `info` — Displays the current values of the various internal lock chest fields.
    * `set ...`
        * `facing <NORTH|SOUTH|EAST|WEST>` — Sets the direction the chest will be facing on spawn.
        * `requiredItems <required_item_string>` — Sets the items and amounts that players need to place into this chest to solve it.

### Required Item String Formatting

The required items strings must adhere to the following format:

`<material_name>#<amount>;<material_name>#<amount>;<material_name>#<amount>...`

For example:

`OAK_LOG#16;STONE#32;customitems:myitem#1`

This will require a player to place **exactly** 16 oak logs, 32 stone blocks and 1 custom ItemsAdder item _myitem_ into the chest.

## Supply Chest commands

Supply chests are spawned / refilled when a dungeon is reset / starts. They can contain helpful items that players can collect while venturing through the dungeon. All commands except `create` require the player to stand at the location of a supply chest.

* `/uda supplychest ...`
    * `create` — Creates a supply chest location at the player's position.
    * `remove` — Removes a supply chest location.
    * `info` — Displays the current values of the various internal supply chest fields.
    * `set ...`
        * `facing <NORTH|SOUTH|EAST|WEST|UP|DOWN>` — Sets the direction the chest will be facing on spawn. _Default: NORTH_
        * `items <loot_string>` — Sets the fixed item table of this chest (see **Loot String Formatting** above).

## Barrier commands

Barriers are blocks that either spawn or despawn when a room is reset ot completed. By default, a barrier will spawn on reset of a dungeon and despawn when a room is completed (e.g. to allow players to progress through a door when a room is finished), but can also be set to behave the other way around (e.g. to spawn a new bridge when a room completes).

* `/uda barrier ...`
    * `create` — Creates a barrier location at the player's position.
    * `remove` — Removes a barrier location.
    * `info` — Displays the current values of the various internal barrier fields.
    * `set ...`
        * `material <material_name>` — Sets the block material used (Bukkit or custom), e.g. SMOOTH_SANDSTONE
        * `height <number_in_blocks>` — Sets the height of the barrier
        * `facing <NORTH|SOUTH|EAST|WEST|UP|DOWN>` — Sets the direction the block will be facing on spawn, if supported by the block type.
        * `triggerChance <decimal_number>` — The chance of the barrier spawning / despawning, in a range of 0.0 - 1.0
        * `inverse <true|false>` — If inverse is true, the barrier will **despawn on reset and spawn on room completion**. If inverse is false, it will spawn on reset and despawn on room completion.

## Spawner Commands

Spawners (surprisingly) spawn dungeon mobs when players get within their activation radius. Spawners count as completed when the `killsToComplete` number of killed mobs is reached, after which they will stop spawning. A room only counts as completed if **all spawners in it are completed** (alongside other mechanics like lock chests). 

* `/uda spawner ...`
    * `create` — Creates a spawner location at the player's position.
    * `remove` — Removes a reward chest location.
    * `info` — Displays the current values of the various internal chest fields.
    * `set ...`
        * `mobType <mob_type_name>` — Sets the mob type to spawn. Can be either a Bukkit mob type (e.g. ZOMBIE), or a MythicMobs mob (e.g. SkeletalWarrior)
        * `maxMobs <number>` — The number to which the spawner will spawn mobs before waiting. When players kill those mobs, the spawner will resume spawning until the maxMobs number is reached again.
        * `isGroupSpawn <true|false>` — If true, the spawner will spawn as many mobs as necessary to reach `maxMobs` in one execution. If false, it will spawn the mobs individually (adhering to the `spawnFrequency`).
        * `spawnFrequency <number_in_milliseconds>` — The minimum time that needs to pass between spawn attempts.
        * `killToComplete <number>` — The number of mobs players have to kill to complete this spawner.
        * `radius <number_in_blocks>` — How close a player has to get to this spawner to trigger spawning.

