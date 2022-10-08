In this section you will learn how to make [Brigadier](https://github.com/Mojang/brigadier) commands using LirandAPI.
You can see all the code [here](https://github.com/dyam0/LirandAPI/tree/main/src/main/kotlin/lirand/api/dsl/command).

# Command structure
The way commands are built: you create a root node that defines command name,
then you add child notes to define command structure.

```kt
plugin.command("mycommand") { // root node
	
}
```


## Node structure
You can add execution logic to the node. Execution builder functions pass 
[BrigadierCommandContext](https://github.com/dyam0/LirandAPI/blob/main/src/main/kotlin/lirand/api/dsl/command/builders/BrigadierCommandContext.kt)
to their lambda parameters when calling.
This allows you to get some information about command execution
such as execution `source` and passed arguments (`getArgument`).
```kt
plugin.command("mycommand") {
    executesPlayer { // this: BrigadierCommandContext<Player>
        source.sendMessage("Executed by player")
    }
    executesConsole { // this: BrigadierCommandContext<ConsoleCommandSender>
        source.sendMessage("Executed by console")
    }
    executes { // this: BrigadierCommandContext<CommandSender>
        source.sendMessage("Executed by player or console")
    }
}
```
You can also set some requirements for running the node:
```kt
plugin.command("mycommand") { 
    requiresPermissions("myplugin.perm1", "myplugin.perm2")
    requires { sender -> sender is Player && sender.name.startsWith("a") }
    
    executesPlayer {
        source.sendMessage("Executed only if requirements are met")
    }
}
```

## Nodes hierarchy
In the cases when you need to construct more complex command you can create 
node hierarchy. Each node can have children that define next parameters in the command.
You can add child node by calling relevant node builder inside the parent node builder.

Each previous parameter must be successfully parsed to let current parameter's logic work.

There are 2 types of parameters: **literals** and **arguments**.


### Literals
Literals are parameters of the command that require provided literal string
at the relevant node position to be successfully parsed. 
Node can have multiple child literal nodes.

```kt
plugin.command("time") { 
    literal("set") {
        // ...
    }
    literal("add") {
        // ...
    }
    literal("query") {
        // ...
    }
}
```
In this example there are 3 parallel literals, only one of which may be parsed.


### Arguments
Arguments are parameters of the command that require string that meets requirements
of the provided ArgumentType's parser and is at the relevant node position.
Node can have **only one** child argument node.

We will talk about argument types a little later, but for now you need to know that
they provide you a parser of the string parameter and suggestions for their input.
The type is necessary for argument declaration.

```kt
plugin.command("time") { 
    literal("set") {
        argument("time", IntType(min = 0)) { timeArgument -> // ArgumentDefinition<Int>
            executes {
                server.mainWorld.setFullTime(timeArgument.get())
            }
        }
    }
}
```
Argument node builder provides you ArgumentDefinition. It lets you get already parsed argument value 
inside and only inside the BrigadierCommandContext.