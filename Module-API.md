# Creating modules for the CloudNet node

First of all, you need the [cloudnet dependency](Maven).

To be recognized as a module, your Jar has to contain a `module.json`. 

```json
{
  "group": "de.dytanic.cloudnet.modules.test",
  "name": "CloudNet-TestModule",
  "version": "1.0",
  "main": "de.dytanic.cloudnet.examples.ExampleModule",
  "author": "CloudNetService",                          // optional
  "description": "The example module",                  // optional
  "website": "https://cloudnetservice.eu",              // optional
  "properties": {
    "test_property_for_runtime": "foo bar"              // optional
  },
  "dataFolder": "modules/CloudNet-TestModule",          // optional
  "dependencies": [                                     // optional
    {
      "group": "net.sf.jopt-simple",
      "name": "jopt-simple",
      "version": "5.0.4",
      "repo": "maven"
    }
  ],
  "repos": [                                            // optional
    {
      "name": "maven",
      "url": "https://repo1.maven.org/maven2"
    }
  ]
}
```

Your main class either needs to extend from `DriverModule` or with more functionality `NodeCloudNetModule`.

You can create as many methods as you want to be called when the module is loaded, started, disabled, they should look like this:

```java
@ModuleTask(event = ModuleLifeCycle.STARTED)
public void enable() {
  // ...
}
```

Anything else basically works exactly the same as on the [Wrapper](Simple-API-Methods).