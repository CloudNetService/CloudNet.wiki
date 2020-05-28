# CloudNet v3 - Bridge Module

The bridge module is the core of the modules. It connects the servers with the proxies and manages callbacks. It does also serve the ingame /cloud and /hub commands.

The bridge module also contains "only proxy join", which prevents users from bypassing the proxy, which leads to direct access to the Minecraft servers. This is more of a protection for inexperienced users. Unwanted problems can occur when using this feature, we highly recommend to disable it entirely and to use a firewall instead. A tutorial for Firewalls can be found on [SpigotMC](https://www.spigotmc.org/wiki/firewall-guide/).