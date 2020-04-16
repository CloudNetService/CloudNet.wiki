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
- The priority defines which task should be handled first
- `directTemplatesAndInclusionsSetup`: if enabled, templates and inclusions will be installed onto the service after it has been prepared, if disabled, they will be installed directly before the service is being started
- `preparedServices`: This will always keep the specified amount of services created in the `PREPARED` state so that they can directly be started without having to copy the templates (if directTemplatesAndInclusionsSetup is enabled)
- 