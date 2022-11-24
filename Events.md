# Events
Events in the LuckyBounties-API behave just like Bukkit-Events. They are contained in a class which implements `Bukkit.Events.Listener`
and are marked by the `@BountiesEventHandler`

# Creating Event-Methods
Event-Methods (or subscribers) can only be created in classes that implement Bukkit's EventListener, and are created like a bukkit eventHandler:
They are Methods that have one Parameter of type `BountiesEvent` and are annotated with the `@BountiesEventHandler` Annotation   

```java
import org.bukkit.event.Listener;
import de.lucky44.api.luckybounties.events.BountiesEventHandler;

public class bountiesEventExample implements Listener{

   @BountiesEventHandler
   public void onBountySet(BountySetEvent event){
       event.setter.sendMessage(ChatColor.RED + "This action is blocked!");
       event.setCancelled(true);
   }
}
```
Then you can register the EventHandlers through the LuckyBountiesAPI-Instance by calling the Method `registerEvents(Listener listener)`
```java
    @Override
    public void onEnable(){
        api = new LuckyBountiesAPI(this);
        api.registerEvents(new bountiesEventExample());
    }
```

## Deregister Events
To "deregister" Events from the API, you can simply call `LuckyBountiesAPI.deregisterEvents(Listener listener)`
```java
api.deregisterEvents(bountiesEventExampleInstance);
``` 

# Events
## BountiesEvent
The `BountiesEvent` is the base-class of all bounty events. It only has one Variable: `boolean cancelled` and it's setter `setCancelled()` and getter `isCancelled()` This works like it's Bukkit counterpart, and will cancel an event when true.   

***
   
## BountySetEvent and EcoBountySetEvent
_Will be called when a bounty is set through commands or GUI_
The BounytSet- and EcoBountySet- Events are almost identical, except for their payment:   
   
BounytSetEvent:
* `public final Player setter`      The Player who set the bounty
* `public final Player setOn`       The Player who the bounty was set on
* `public final BountyData bounty`  The bounty that was set on the Player   
   
EcoBountySetEvent
* `setter`
* `setOn`
* `public final EcoBountyData bounty`   The bounty that was set on the Player   
   
**Notice, that "Eco-Events" return a EcoBountyData while normal Events return BounytData. This will be the case in every Event that starts with the prefix "Eco" so from here on, I will not bother to include two lists of attributes in every Event**

***

## BountyRemoveEvent and EcoBountyRemoveEvent 
_Will be called when a bounty is removed through the GUI or through commands_

* `public final Player remover`                     The Player who removed the bounty
* `public final Player target`                      The Player who the removed bounty was originally set on
* `public final BountyData | EcoBountyData bounty`  The removed bounty

***

## BountyCollectEvent
_Will be called when a player kills another player with a bounty on their head_   

* `public final Player collector`               The Player who killed the other Player and will now collect the bounties
* `public final Player killed`                  The killed Player
* `public final EcoBountyData ecoBounty`        The Eco-Bounty on the killed Player's head (If there is none: null)
* `public final BountyData[] droppedBounties`   The Bounties the killed Player will drop
