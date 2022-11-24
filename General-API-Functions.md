# API-Plugin-Access
Currently the API is mostly focused on the addition of Functionality through Commands and Events, but the general Functionality has been somewhat lacking behind. However: Integrating new "General-Functions" into the API is really easy, since it doesn't require an Update to the Plugin itself, but rather only to the API, so there will be frequent updates to it.

## Getting Bounties
Not yet Implemented, will be shortly

## Setting Bounties
Not yet implemented, will be shortly

## Removing Bounties
Not yet implemented, will be shortly

## Random
The API gives you the option, to select a random bounty from a Player (NOTE: The parameter "chance" works like this: To select a random bounty, the API loops over every bounty on a Player's head, and generates random doubles, and then checks if this random double is smaller than the double "chance")
* `LuckyBountiesAPI.getRandomBounty(double chance)`                        returns a random bounty from a random Player
* `LuckyBountiesAPI.getRandomBounty(Player player, double chance)`         returns a random bounty from the given Player
* `LuckyBountiesAPI.getRandomBounty(UUID playerUUID, double chance)`       returns a random bounty from the given Player