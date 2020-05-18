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
infoLine ---------------- The hologram which is shown above the NPC
rightClickAction -------- The action which will be executed when a player right-clicks the NPC
leftClickAction --------- The action which will be executed when a player left-clicks the NPC

Available actions are OPEN_INVENTORY, DIRECT_CONNECT_HIGHEST_PLAYERS, DIRECT_CONNECT_LOWEST_PLAYERS, DIRECT_CONNECT_RANDOM and NOTHING
```

Placeholders for the InfoLine:
```
%group% | %g% -------------- The targetGroup of the NPC
%online_players% | %o_p& --- The total amount of players which are only on services of the NPC targetGroup
%max_players% | %m_p& ------ The total amount of max players from all services of the NPC targetGroup
%online_servers% | %o_s% --- The amount of servers of the NPC targetGroup which are online
```

## NPC Inventory

![](https://user-images.githubusercontent.com/42209193/82231192-17cb5100-992d-11ea-9376-9b22ac1728f6.png)

Placeholders for items in the inventory:
``` 
%task% ----------------------- The name of the task of the server
%task_id% -------------------- The id of the service (example: Lobby-1 -> 1)
%group% ---------------------- The target group of the NPC
%name% ----------------------- The name of the service 
%uuid% ----------------------- The UUID of the service
%node% ----------------------- The name of the node the service is running on
%environment% ---------------- The environment of the service
%life_cycle% ----------------- The current life cycle of the service
%runtime% -------------------- The runtime of the service (Normally "jvm")
%port% ----------------------- The port of the service
%cpu_usage% ------------------ The current CPU usage of the service
%threads% -------------------- The current amount of threads of the service
%online% --------------------- "Online" or "Offline"
%online_players% ------------- The current amount of online players of the service
%max_players% ---------------- The current amount of max players of the service
%motd% ----------------------- The current motd of the service
%extra% ---------------------- The current extra of the service (can only be set with the API)
%state% ---------------------- The current state of the service (can only be set with the API)
%version% -------------------- The server version of the service
%whitelist% ------------------ "Enabled" or "Disabled" - Spigots whitelist
```

## LabyMod emotes

The module does also offer the possibility to play emotes on the NPCs for LabyMod users.
This can be configured in the config of the NPC module.

```json
"labyModEmotes": {
    "emoteIds": [
        2,
	3,
	49
    ],
    "minEmoteDelayTicks": 400,
    "maxEmoteDelayTicks": 600,
    "onJoinEmoteIds": [
	4,
	20
    ],
    "playEmotesSynchronous": false
}
```

```
emoteIds ---------------- A list of LabyMod emote ids which will be played randomly
minEmoteDelayTicks ------ The minimum amount of time (in ticks) between the emote-play-sequenzes
maxEmoteDelayTicks ------ The maximum amount of time (in ticks) between the emote-play-sequenzes
onJoinEmoteIds ---------- A list of LabyMod emote ids which will be played randomly only when the players joins
playEmotesSynchronous --- If all NPCs should play the same emote
```
For a list of all emote ids, see the ![LabyMod developer docs](https://docs.labymod.net/pages/server/emote_api/)
