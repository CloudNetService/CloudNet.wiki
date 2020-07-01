# Permission management for CloudNet Web

CloudNet has internal user management to secure certain operations, for example via the REST API.
With the `perms` command, the permissions of each user or role can be managed individually.
If you want to, you can also manage the groups in the permissions configuration file, it is located at `local/permissions.json`.

## Users

You can create and remove users with the `perms` command. For the creation with the command, a password and potency are required.
Through the [API](Developer-API) you can create users without a password.

You can create a new user by using the following command:
```
perms create user Dytanic pw1234 100
```

## Groups

A group can be assigned to multiple users to aggregate their permissions.

You can create a new group by using the following command:
```
perms create group Admin 100
```

Groups can inherit permissions from other groups by using the following command:
```
perms group ParentGroup add group ChildGroup
```
