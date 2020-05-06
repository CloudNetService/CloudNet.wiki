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
- `priority`: This defines which task should be handled first
- `directTemplatesAndInclusionsSetup`: If enabled, templates and inclusions will be installed onto the service after it has been prepared, if disabled, they will be installed directly before the service is being started
- `preparedServices`: This will always keep the specified amount of services created in the `PREPARED` state so that they can directly be started without having to copy the templates (if directTemplatesAndInclusionsSetup is enabled)
- `dynamicMemoryAllocation`: We don't recommend you to use this, but it will use the free memory of the current Node in percent, if it is more than 50 %, it will remove the range in percentage of the calculated percent from the max memory of the task, otherwise it will add them
- `percentOfPlayersToCheckShouldAutoStopTheServiceInFuture`: If this is not set to `-1`, it will check whether the specified amount of players in percent is online on a service of that task and if not, it will start a countdown starting at `autoStopTimeByUnusedServiceInSeconds`, when the counter is at 0, the service will be stopped
- `forAnewInstanceDelayTimeInSeconds`: This is the delay between every newly created and started service with the option `percentOfPlayersForANewServiceByInstance`, after a service because of this option has been created, a countdown will start until the specified percentage is no more reached, when at 0 and the percentage is still reached, a new service will be created and started. We don't recommend this option, instead we recommend `minNonFullServices` and set the `forAnewInstanceDelayTimeInSeconds` to `-1`
- `minNonFullServices`: This option will always keep a minimal count of services of this task with less than `percentOfPlayersForANewServiceByInstance` players on each of them running, it works just like the `minServiceCount` in the task, but also uses the player count
- `templateInstaller`: This will always install all templates of the group, it only affects the way task templates are chosen (by default CloudNet uses all of them). The possible options for this feature are `INSTALL_ALL`, which is the default value and will install every template of the task, `INSTALL_RANDOM`, which will install a random amount of templates of the task, `INSTALL_RANDOM_ONCE`, which will install one random template of the task and `INSTALL_BALANCED`, which will install one template on each service, but every template will have the same amount of servers running
- `maxServiceCount`: This is pretty self-explaining, it will cancel every creation of a service which would exceed the specified value of max services of this task. -1 will disable it.