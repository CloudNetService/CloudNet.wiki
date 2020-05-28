# CloudNet v3 - MySQL Module

By default, CloudNet uses [H2](https://h2database.com/) to store its data, this module replaces the H2 database with your MySQL database.<br>
Without any modules, CloudNet will only store PermissionData in this database. The default modules extend this by PlayerData, Signs, and NPCs.

# Configuration

The default configuration looks like this:
```json
{
  "database": "mysql",
  "addresses": [
    {
      "useSsl": false,
      "database": "CloudNet",
      "address": {
        "host": "127.0.0.1",
        "port": 3306
      }
    }
  ],
  "username": "root",
  "password": "root",
  "connectionPoolSize": 15,
  "connectionTimeout": 5000,
  "validationTimeout": 5000
}
```

The first `database` parameter doesn't need to be changed, the value of this entry has to be put into your `local/registry` file at `database_provider`. If you don't change this option, CloudNet will persist on H2 even if you put your correct credentials into the config.

You can add as many addresses as you want, on startup, CloudNet will pick one random address. 
`database`, `host`, `port`, `username` and `password` are the basic stuff of your MySQL database. `useSsl` defines whether CloudNet should use SSL to connect to your database or not. 

The three options `connectionPoolSize`, `connectionTimeout` and `validationTimeout` don't need to be changed at all.