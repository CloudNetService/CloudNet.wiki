# This page is only for Developers who want to use the CloudNet API

## Choose your repository
```xml
<!--  Maven repository for releases -->
<repository>
    <id>releases</id>
    <url>https://repo.cloudnetservice.eu/repository/releases/</url>
</repository>

<!--  Maven repository for snapshots -->
<repository>
    <id>snapshots</id>
    <url>https://repo.cloudnetservice.eu/repository/snapshots/</url>
</repository>
```

## Here you can find all official dependencies

You have to replace `VERSION` with the version which you want to use.

Usually, you don't need every dependency, for regular spigot or bungee plugins, the bridge and wrapper dependencies should be enough.
You can also take a look into our [examples](https://github.com/CloudNetService/CloudNet-v3/tree/master/cloudnet-examples/src/main) to get further information for some API methods.

```xml
<!-- Modules and plugins -->

<!--  cloudnet application for modules (NOT AVAILABLE FOR PLUGINS!) -->
<dependency>
    <groupId>de.dytanic.cloudnet</groupId>
    <artifactId>cloudnet</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>

<!--  cloudnet driver for plugins and modules -->
<dependency>
    <groupId>de.dytanic.cloudnet</groupId>
    <artifactId>cloudnet-driver</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>

<!--  cloudnet wrapper for plugins -->
<dependency>
    <groupId>de.dytanic.cloudnet</groupId>
    <artifactId>cloudnet-wrapper-jvm</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>

<!--  cloudnet bridge module for plugins and modules -->
<dependency>
    <groupId>de.dytanic.cloudnet</groupId>
    <artifactId>cloudnet-bridge</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>

<!--  cloudnet cloudperms module for plugins and modules -->
<dependency>
    <groupId>de.dytanic.cloudnet</groupId>
    <artifactId>cloudnet-cloudperms</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>

<!--  cloudnet syncproxy module for plugins (proxy) and modules -->
<dependency>
    <groupId>de.dytanic.cloudnet</groupId>
    <artifactId>cloudnet-syncproxy</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>

<!--  cloudnet signs module for plugins and modules -->
<dependency>
    <groupId>de.dytanic.cloudnet</groupId>
    <artifactId>cloudnet-signs</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>

<!--  cloudnet npcs module for plugins and modules -->
<dependency>
    <groupId>de.dytanic.cloudnet</groupId>
    <artifactId>cloudnet-npcs</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>
```