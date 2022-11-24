# Command-System
The API uses the normal Bukkit command system, to give you the possibility to directly add functionality into the /bounties command
## Creating custom "sub"-commands and completers
To create a new "sub-command" to the main /bounties command, you can simply use a `CommandExecutor` and a `TabCompleter`
_(NOTE: in the onCommand Method, it doesn't really matter what you return, the /bounties command logic will still be executed after)_

```java
public class LBcmdExtension implements CommandExecutor, TabCompleter {

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String s, String[] args) {
        
        if(args[0].equalsIgnoreCase("testExtension")){
            Bukkit.getLogger().info("Custom command worked");
        }

        return true;
    }


    @Override
    public List<String> onTabComplete(CommandSender sender, Command cmd, String s, String[] args) {
       List<String> autoComplete = new ArrayList<>();
       if(args.length == 1)
           autoComplete.add("testExtension");

       return autoComplete;
    }
}
```

## register commands and completers
To register a commandExtension, we call `LuckyBountiesAPI.registerCommand(CommandExecutor executor)`,   
to register a completionExtension, we call `LuckyBountiesAPI.registerAutoCompleter(TabCompleter completer)`   
```java
@Override
public void onEnable(){
   LBcmdExtension extension = new LBcmdExtension();
   api.registerCommand(extension);
   api.registerAutoCompleter(extension);
}
```
Now, when we type `/bounties` or `/b` in-game, we will be presented with the auto completion "testExtension" and when we use this "sub-command", we will print "Custom command working" into the console

## deregister commands and completers
To deregister commands we use `LuckyBountiesAPI.deregisterCommand(CommandExecutor executor)`   
To deregister completers we use `LuckyBountiesAPI.deregisterAutoCompleter(TabCompleter completer)`

