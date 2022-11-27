# API-Plugin-Access
Currently the API is mostly focused on the addition of Functionality through Commands and Events, but the general Functionality has been somewhat lacking behind. However: Integrating new "General-Functions" into the API is really easy, since it doesn't require an Update to the Plugin itself, but rather only to the API, so there will be frequent updates to it. **NOTE:** Neither the set nor the remove methods will trigger the API's Events

## Getting Bounties
Since there is no way to specifically select one singular bounty except for indexes, I decided to only implement getBounties : BountyData[] which returns all bounties on a Player, and getEcoBounty : EcoBountyData which returns the Eco-Bounty of a Player   
to get all Bounties on a Player call `LuckyBountiesAPI.getBounties(Player/UUID target)`      (will return null when the player has no bounties)
to get the Eco-Bounty of a Player call `LuckyBountiesAPI.getEcoBounty(Player/UUID target)`   (will return null when the player has no eco-bounty)

## Setting Bounties
There are 3 ways to add a bounty, each of which has 2 methods, one with a UUID-Object target, and one with a Player-Object as the target:   
* To add an existing bounty call `LuckyBountiesAPI.addBounty(Player/UUID target, BountyData bounty)` this will add the bounty to the given target
* To add a new Item-Bounty call `LuckyBountiesAPI.addBounty(Player/UUID target, ItemStack item)` this will set a new item-bounty on the target
* To add a new Eco-Bounty call `LuckyBountiesAPI.addBounty(Player/UUID target, float moneyAmount)` this will add the amount to the player's eco-bounty

## Removing Bounties
To Remove bounties, first you have to get a BountyData-Object which represents a bounty in the System. This can be done thorugh Events, or through the getBounty methods.

You can then call `LuckyBountiesAPI.removeBounty(BountyData bounty)` to remove the bounty (BountyData contains the actual bounty and it's target)

To remove EcoBounties, or rather subtract an amount from the bounty, you can call `LuckyBountiesAPI.removeBounty(Player/UUID target, float moneyAmount)` this will subtract the given amount from the target's bounty

## Random
The API gives you the option, to select a random bounty from a Player (NOTE: The parameter "chance" works like this: To select a random bounty, the API loops over every bounty on a Player's head, and generates random doubles, and then checks if this random double is smaller than the double "chance")
* `LuckyBountiesAPI.getRandomBounty(double chance)`                        returns a random bounty from a random Player
* `LuckyBountiesAPI.getRandomBounty(Player player, double chance)`         returns a random bounty from the given Player
* `LuckyBountiesAPI.getRandomBounty(UUID playerUUID, double chance)`       returns a random bounty from the given Player

## Other small stuff
You can check wether or not the Vault-Integration is enabled, by calling `LuckyBountiesAPI.isVaultEnabled()` which will return true or false   
The same also goes for the PlaceHolderAPI: `LuckyBountiesAPI.isPlaceHolderAPIEnabled()` will return true or false