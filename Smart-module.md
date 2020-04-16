# CloudNet v3 - Smart Module

The Smart module extends the configurations of the tasks, it also needs the [CloudNet Bridge Module](Bridge-module) to work. It can automatically start services depending on the player count on other services.

# Configuration

The basic configuration of the Smart module looks like this:
```
    "smartConfig": {
      "enabled": false,
      "priority": 10,
      "directTemplatesAndInclusionsSetup": true,
      "preparedServices": 0,
      "dynamicMemoryAllocation": false,
      "dynamicMemoryAllocationRange": 256,
      "percentOfPlayersToCheckShouldAutoStopTheServiceInFuture": 0,
      "autoStopTimeByUnusedServiceInSeconds": 180,
      "percentOfPlayersForANewServiceByInstance": 100,
      "forAnewInstanceDelayTimeInSeconds": 300,
      "minNonFullServices": 0,
      "templateInstaller": "INSTALL_ALL",
      "maxServiceCount": -1
    }
```
It can be found in the tasks in the `local/tasks` directory of your Cloud.

If you want to use any of those options, you have to set `enabled` to `true`, now you have plenty of options.