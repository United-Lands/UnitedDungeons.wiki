The main player command is `/uniteddungeons`. This guide uses the alias `/ud` for brevity.

## General commands

These commands can be used anywhere.

* `/ud list` — Lists all active and public dungeons on the server. For players with permission `united.dungeon.admin`, this list also includes closed and non-public dungeons.
* `/ud info <dungeon_name>` — Displays information on the provided dungeon, like name, description, status and timers.
* `/ud highscores <dungeon_name>`  — Displays the high scores of the provided dungeon (the top 5 fastest completion times).

## Dungeon commands

These commands can only be used inside of dungeons.

* `/ud start` — Requires the player to be in a room that allows dungeon locking. Will lock the dungeon, add everyone that is currently in it into a dungeon party, and set the start time for the high scores counter. No player outside of the party will be allowed to enter the dungeon until the lock time expires, unless they're invited.
* `/ud invite <player_name>` — Adds the selected player to the current dungeon party, allowing them to enter the dungeon. **Note: once invited, players can't be kicked from the party unless they leave voluntarily.**
* `/ud leave` — Removes the player from the current dungeon party
* `/ud entrance` — Teleports the player to the entrance warp point of the dungeon.