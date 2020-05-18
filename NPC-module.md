# CloudNet v3 - NPC module

The CloudNet NPC module allows spawning of fake-players for server selection.

![](https://user-images.githubusercontent.com/42209193/82227389-f9af2200-9927-11ea-9891-dcef5b4bbc7c.png)

Every NPC provides server connect methods either trough an inventory or through direct connect.
NPCs can be managed with the ``/cloudnpc`` command.

## NPC properties

Every NPC consists of the following properties, which can either be set on creation, or can be edited with the ``/cloudnpc edit`` command.
``` 
targetGroup ------------- The group services must have to make joining over the NPC possible
skinOwnerName ----------- The name of the minecraft profile the NPCs' textures will be fetched from (this is only done once, the skin won't change)
itemInHand -------------- The name of the  Bukkit Material the NPC will hold in his main hand
shouldLookAtPlayer ------ If the NPC should look at the player
shouldImitatePlayer ----- If the NPC should imitate the player (attack animation and sneaking)
rightClickAction -------- The action which will be executed when a player right-clicks an NPC
leftClickAction --------- The action which will be executed when a player left-clicks an NPC

Available actions are OPEN_INVENTORY, DIRECT_CONNECT_HIGHEST_PLAYERS, DIRECT_CONNECT_LOWEST_PLAYERS, DIRECT_CONNECT_RANDOM and NOTHING
```




``` 
%task% ----------------------- The name of the task of the server on the sign
%task_id% -------------------- The id of the service (example: Lobby-1 -> 1)
%group% ---------------------- The target group of the sign
%name% ----------------------- The name of the service on the sign
%uuid% ----------------------- The UUID of the service on the sign
%node% ----------------------- The name of the node the service on the sign is running on
%environment% ---------------- The environment of the service on the sign
%life_cycle% ----------------- The current life cycle of the service on the sign
%runtime% -------------------- The runtime of the service on the sign (Normally "jvm")
%port% ----------------------- The port of the service on the sign
%cpu_usage% ------------------ The current CPU usage of the service on the sign
%threads% -------------------- The current amount of threads of the service on the sign
%online% --------------------- "Online" or "Offline"
%online_players% ------------- The current amount of online players of the service on the sign
%max_players% ---------------- The current amount of max players of the service on the sign
%motd% ----------------------- The current motd of the service on the sign
%extra% ---------------------- The current extra of the service on the sign (can only be set with the API)
%state% ---------------------- The current state of the service on the sign (can only be set with the API)
%version% -------------------- The server version of the service on the sign
%whitelist% ------------------ "Enabled" or "Disabled" - Spigots whitelist```