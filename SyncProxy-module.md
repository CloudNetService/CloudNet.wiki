# CloudNet v3 - SyncProxy Module

The SyncProxy module manages the MOTD and tab list header and footer to synchronize proxy services within a group. It also has a maintenance mode with a whitelist or a permission (Due to missing features in BungeeCord, the permission only works in combination with [CloudNet CloudPerms](CloudPerms-module)). 

![image](https://user-images.githubusercontent.com/37866812/82154131-2bfb4980-986c-11ea-97f6-78a985ae1006.png)
![image](https://user-images.githubusercontent.com/37866812/82154308-35d17c80-986d-11ea-83d6-83f97d70172a.png)
![image](https://user-images.githubusercontent.com/37866812/82154333-66b1b180-986d-11ea-9b59-f73b2632aa1a.png)


All placeholders for the tab list header/footer:
```
%proxy% ---------------------- The name of the proxy the player is connected to
%proxy_uniqueId% ------------- The UUID of the proxy the player is connected to
%server% --------------------- The name of the server the player is connected to
%online_players% ------------- The current amount of online players on the network
%max_players% ---------------- The current amount of max players on the network
%proxy_task_name% ------------ The name of the task of the proxy the player is connected to
%name% ----------------------- The name of the player
%ping% ----------------------- The current ping of the player
%time% ----------------------- The current time - Format: Hour:Minute:Second (Only with the CloudPerms module)
%group% ---------------------- The name of the players highest permission group (Only with the CloudPerms module)
%prefix% --------------------- The prefix of the players highest permission group (Only with the CloudPerms module)
%suffix% --------------------- The suffix of the players highest permission group (Only with the CloudPerms module)
%display% -------------------- The display of the players highest permission group (Only with the CloudPerms module)
%color% ---------------------- The color of the players highest permission group (Only with the CloudPerms module)
```

All placeholders for the MOTD:
```
%proxy% ---------------------- The name of the proxy the MOTD has been sent from
%proxy_uniqueId% ------------- The uniqueId of the proxy the MOTD has been sent from
%task% ----------------------- The name of the task of the proxy the MOTD has been sent from
%node% ----------------------- The node of the proxy the MOTD has been sent from is running on
%online_players% ------------- The current amount of online players on the network
%max_players% ---------------- The current amount of max players on the network
```