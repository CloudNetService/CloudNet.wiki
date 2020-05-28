# Components of CloudNet v3

CloudNet consists of multiple components, the most important are the following:

## The CloudNet Launcher
The launcher manages the versioning of CloudNet, you can configure whether it will install the latest stable version from our repository, the latest development build, or the fallback files directly out of the launcher.

## The Tasks
Each service is defined by a task. Tasks contain templates, inclusions, max memory, name and much more necessary parameters to start services. They can be managed with the `tasks` command in CloudNet and you can easily create a new one using the `tasks setup` command in your console.

## The Services
Every process that is launched by CloudNet is called a service. It can be a Minecraft proxy or server. They consist of tasks, but the task doesn't have to be permanent. So you can also create a new service without having to create a new permanent task. <br>
To create a service based on a permanent task, use the `create by TASK AMOUNT` command, add `--start` to start the service directly.<br>
To create a service without any permanent task, use the `create new ` command, see the help with `help create` to see every available parameter.

## The Groups
Groups are intended to summarize services and tasks. Each service belongs to one task and it can have several groups. They can add extra settings such as templates to a service. They can be managed with the `groups` command.<br>

As an example, there is a group called "Lobby", the tasks "Lobby" and "PremiumLobby". Both tasks can have the membership of the group "Lobby". The group "Lobby" might have the template `local:Lobby/default` assigned to, which would mean that every service based on the "Lobby" or "PremiumLobby" task will have this template.

Another example would be the group "Global", you can assign this group to every task with the environment `MINECRAFT_SERVER` and then add a template to this group, now every service based on a task with this environment will have the given template.

## The Templates
Every service consists of at least one template. It has to contain a `spigot.jar` or similar so that a service will be able to start. You can assign multiple templates to each service as explained above.<br>
Whenever a new task is created, the template `local:TASK/default` will also be created and assigned to the task automatically.

## The Template Storages
CloudNet allows the usage of multiple TemplateStorages. By default, CloudNet brings the `local`-TemplateStorage. This means that templates are stored in the `local/templates` directory.<br>
With modules, Developers can add their own TemplateStorages such as an FTP Storage. 