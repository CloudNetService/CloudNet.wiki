# CloudNet v3 - LabyMod module

## What does the "LabyMod module"?

It shows to your LabyMod friends whenever someone plays on your server:
![s6ooKNe](https://user-images.githubusercontent.com/37866812/82153100-bdb38880-9865-11ea-9b92-9ca1badb300b.png)

It adds support for your Discord friends to join/spectate through your rich presence

## Where can I get it?

The module is located in the extras folder in the [CloudNet.zip](https://github.com/CloudNetService/CloudNet-v3/releases/latest/download/CloudNet.zip), you just have to put it into your modules folder and restart CloudNet. It will be automatically installed on your proxies.

## Configuration

The default configuration looks like this:
```json
{
  "config": {
    "enabled": true,
    "discordRPC": {
      "enabled": true,
      "displayType": "SERVICE",
      "format": "Playing on %display%"
    },
    "discordJoinMatch": {
      "enabled": true,
      "excludedGroups": []
    },
    "discordSpectateEnabled": true,
    "excludedSpectateGroups": [
      "Lobby"
    ],
    "gameModeSwitchMessages": {
      "enabled": true,
      "displayType": "SERVICE",
      "format": "§bCloud§fNet §8➢ §e%display%"
    },
    "loginDomain": "mc.example.com"
  }
}
```

The `discordRPC` section is where you can configure the rich presence on Discord. If you disable it, LabyMod will show their default message which would be 
```
DOMAIN
Ingame
```

The `discordJoinMatch` section is where you can configure the `Ask to join` button in the Discord rich presence. If you disable it, the button won't be available.

`discordSpectateEnabled` and `excludedSpectateGroups` are used for the `Spectate` button in the Discord rich presence. If you disable it, the button won't be available. If it is enabled, it will be shown whenever a user plays on a server which is in the INGAME state.

Whenever a Discord user connects using one of those buttons, LabyMod will be started and they will connect to the domain/ip specified at `loginDomain`, after that they will be sent to the server of the user.

The available `displayType`s are the following:<br>
`SERVICE` - display the name of the service<br>
`TASK` - display the name of the task<br>
`FIRST_GROUP` - display the name of the first group of the service<br>
`LAST_GROUP` - display the name of the last group of the service<br>