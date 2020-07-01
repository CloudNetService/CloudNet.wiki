# Basics

The Javadocs can be found [here](https://cloudnetservice.eu/cloudnet/docs) or directly in the [Maven repository](Maven)

For making Spigot or Bungee Plugins, you basically only need the [wrapper and bridge dependencies](Maven).
To get the name of the service your plugin is running on, you can always use [Wrapper#getServiceId](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/wrapper/Wrapper.html#getServiceId())

You can also take a look into our [examples](https://github.com/CloudNetService/CloudNet-v3/tree/master/cloudnet-examples/src/main) to get further information for some API methods.

# Creating services

## Version 3.3 Release
You can create new services by using the methods in [CloudNetDriver#getCloudServiceFactory()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/CloudNetDriver.html#getCloudServiceFactory()).

## Version 3.4 Snapshot
You can create new services by using [ServiceConfiguration.builder()]() and [ServiceConfiguration#createNewService()](), the required parameters in the builder can be found in the [Javadocs]().

After they have been created (the method doesn't matter), you can start the new service by using [ServiceInfoSnapshot#provider#start()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/provider/service/SpecificCloudServiceProvider.html#start()). Just make sure to check whether they could be created (null-check).

# Permission management

Every method is accessible through the PermissionManagement, you can get an instance by using [CloudNetDriver#getPermissionManagement()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/CloudNetDriver.html#getPermissionManagement()).

If you want to modify a user, you can either use the new method [PermissionManagement#modifyUser()]() (since 3.4) or get the user, modify it and then update it by using [PermissionManagement#updateUser()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/permission/IPermissionManagement.html#updateUser(de.dytanic.cloudnet.driver.permission.IPermissionUser)).

# ServiceTask management

Every method is accessible through the ServiceTaskProvider, you can get an instance by using [CloudNetDriver#getServiceTaskProvider()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/CloudNetDriver.html#getServiceTaskProvider()).

If you want to modify a task, you have to call [ServiceTaskProvider#addPermanentServiceTask()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/provider/ServiceTaskProvider.html#addPermanentServiceTask(de.dytanic.cloudnet.driver.service.ServiceTask)) to update it.

# Group management

Every method is accessible through the GroupConfigurationProvider, you can get an instance by using [CloudNetDriver#getGroupConfigurationProvider()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/CloudNetDriver.html#getGroupConfigurationProvider()).

If you want to modify a task, you have to call [ServiceTaskProvider#addGroupConfiguration()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/provider/GroupConfigurationProvider.html#addGroupConfiguration(de.dytanic.cloudnet.driver.service.GroupConfiguration))) to update it.