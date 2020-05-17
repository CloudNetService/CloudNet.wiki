# CloudNet v3 - Signs Module

![image](https://user-images.githubusercontent.com/37866812/82153992-31a45f80-986b-11ea-8440-fce6210bf95b.png)

The sign system has a sorted, animated live-updating sign system, depending on the order of occupation. The tags can even be targeted to specific groups with a template path limitation, which will then only show services with the specified template. Every service behind the signs themselves needs the [CloudNet Bridge module](Bridge-module), so that the information for the presentation on the signs is available. Otherwise, the signs will only show the server in the starting phase.
The signs can be managed using the /cloudsign command, which is available on Bukkit or Nukkit servers.

These are all placeholders that can be used in the SignLayout:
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

