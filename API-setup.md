# LuckyBounties-API

Since I have no idea how I can set up a maven repository for the API, I just included it in the plugin jar file. The API features a bunch of methods to interface and extend the plugin. It should also be backwards compatible, since the only part of the API which is directly linked to the plugin, is the calling of events, which isn't scheduled to change anytime soon

# Adding the API to your Project (IntelliJ)
go to ```File/ProjectStructure/libraries```, add a new library of type Java and select LuckyBounties.jar

Now, We have to make sure we add LuckyBounties as a dependency or soft-dependency for our plugin in the `plugin.yml` file
```yaml
depend: [LuckyBounties]
```

# Adding the API to your Project (Maven)
you can add the API as a maven dependency by adding it as a local dependency:
```xml
<dependency>
    <groupId>de.lucky44.api.luckybounties</groupId>
    <artifactId>LuckyBountiesAPI</artifactId>
    <version>2.5</version>
    <scope>system</scope>
    <systemPath>${basedir}/lib/LuckyBounties.jar</systemPath>
</dependency>
```
BUT: I'm 100% sure that this is bad practice and should be avoided

Now, We have to make sure we add LuckyBounties as a dependency or soft-dependency for our plugin in the `plugin.yml` file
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