# CloudNet v3 - FTP Module

The FTP module adds a new TemplateStorage to CloudNet. Using this module, you can store your templates on any FTP, FTPS or SFTP server. 

# Configuration
The default configuration of the FTP module looks like this:
```json
{
  "type": "FTP",
  "address": {
    "host": "127.0.0.1",
    "port": 21
  },
  "storage": "ftp",
  "username": "root",
  "password": "password",
  "baseDirectory": "/home/cloudnet"
}
```

As the `type`, you can define `FTP`, `FTPS`, or `SFTP`.<br>
The `address` part is the address of your FTP server.<br>
CloudNet will use the `username` and `password` to log in to your FTP server.
The `storage` parameter doesn't need to be changed at all, but it can be whatever you want. It is necessary when you create a template, this will be the `storage` part of a template.<br>
The `baseDirectory` is where CloudNet will store templates on your FTP server, the templates will be stored in `baseDirectory/PREFIX/NAME`.