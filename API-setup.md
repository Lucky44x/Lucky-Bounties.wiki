# LuckyBounties-API

Since I have no idea how I can set up a maven repository for the API, I just included it in the plugin jar file. The API features a bunch of methods to interface and extend the plugin. It should also be backwards compatible, since the only part of the API which is directly linked to the plugin, is the calling of events, which isn't scheduled to change anytime soon

# Adding the API to your Project
To use the API, you have to use LuckyBounties 2.5 or above. Otherwise you will not be able to use Events and some other features  

To integrate the API in your maven project, you have to add the LuckyBounties.jar file in some folder in your project files. You can then add the LuckyBounties.jar as a local dependency. _(NOTE: It will not be included in your package, but rather will take the plugin jar when running on the server. I'm 100% certain this is bad practice, but I don't know another method, if any of you know one, please tell me)_
```xml
<!-- Adds LuckyBounties as a dependency -->  
<dependency>  
   <groupId>de.lucky44.api.luckybounties</groupId>  
   <artifactId>LuckyBounties</artifactId>  
   <version>2.5</version>  
   <scope>system</scope>  
   <systemPath>${basedir}/lib/LuckyBounties.jar</systemPath>  
</dependency>
```

Now, We have to make sure we add LuckyBounties as a dependency or soft-dependency for out plugin in the `plugin.yml` file
```yaml
depend: [LuckyBounties]
```

# Connecting the API

The API automatically connects to LuckyBounties, when a LuckyBountiesAPI Object is created. You should create this Instance in your `onEnbale` Method, to make sure the LuckyBounties-plugin has already loaded
```java
public class bountiesAPIExample extends JavaPlugin{
    LuckyBountiesAPI api;

    @Override
    public void onEnable(){
        api = new LuckyBountiesAPI(this);
    }
}
```