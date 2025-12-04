All commands require the permission node `united.dungeons.admin`.

The main command is `/uniteddungeonsadmin`. This guide uses the alias `/uda` for brevity.

## General admin commands

* `/uda reload [-all]` — Reloads plugin config data. If the `-all` flag is added, also reloads all dungeon data from files.
* `/uda toggledisplay <on|off>` — Renders particles for dungeon elements, room edges etc.

## Dungeon Commands

* `/uda dungeon ...`
    * `create <dungeon_name>` — Creates a new dungeon file and starts an edit session for it. The dungeon name must be unique. **Attention: use underscores (_) for spaces.**
    * `edit <dungeon_name>` — Starts an edit session for this dungeon. All dungeon, room and room item commands below will apply to the user's current edit session.
    * `delete` — Deletes the dungeon file.
    * `start` — Resets and starts the dungeon. If the dungeon is set to public, will also send a broadcast about the opening.
    * `start` — Resets and stops the dungeon.
    * `info` — Displays the current values of the various internal dungeon fields.
    * `set ...`
        * `name <new_name>` — Sets the name to a new one. The new name must be unique. *Attention: use underscores (_) for spaces.**
        * `description <a long description...>` — Sets the description that will be dispayed to players in the dungeon information screen.
        * `name <new_name>` — Sets the name to a new one. The new name must be unique. *Attention: use underscores (_) for spaces.**
