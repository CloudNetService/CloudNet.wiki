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