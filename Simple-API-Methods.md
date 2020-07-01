# Basics

The Javadocs can be found [here](https://cloudnetservice.eu/cloudnet/docs) or directly in the [Maven repository](Maven)

For making Spigot or Bungee Plugins, you basically only need the [wrapper and bridge dependencies](Maven).
To get the name of the service your plugin is running on, you can always use [Wrapper#getServiceId](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/wrapper/Wrapper.html#getServiceId())

You can also take a look into our [examples](https://github.com/CloudNetService/CloudNet-v3/tree/master/cloudnet-examples/src/main) to get further information for some API methods.

# Creating services

## Version 3.4 Snapshot
You can create new services by using [ServiceConfiguration.builder()]() and [ServiceConfiguration#createNewService()](), the required parameters in the builder can be found in the [Javadocs]()

## Version 3.3 Release
You can create new services by using the methods in [CloudNetDriver#getCloudServiceFactory()](https://cloudnetservice.eu/cloudnet/docs/v3.3.0-RELEASE/de/dytanic/cloudnet/driver/CloudNetDriver.html#getCloudServiceFactory()).