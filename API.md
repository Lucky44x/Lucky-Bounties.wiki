# LuckyBounties-API

Since I have no idea how I can set up a maven repository for the API, I just included it in the plugin jar file. The API features a bunch of methods to interface and extend the plugin. It should also be backwards compatible, since the only part of the API which is directly linked to the plugin, is the calling of events, which isn't scheduled to change anytime soon

## How to activate the API
To use the API, you have to use LuckyBounties 2.5 or above. Otherwise you will not be able to use Events and some other features
