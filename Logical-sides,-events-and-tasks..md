# This is just a list of the mod events.  

## Common on any platform
1. Implement [EmoteInstance](https://github.com/KosmX/emotes/blob/dev/executor/src/main/java/io/github/kosmx/emotes/executor/EmoteInstance.java) interface
2. Register JSON serializer.
3. Create a new [Config](https://github.com/KosmX/emotes/blob/dev/emotesCommon/src/main/java/io/github/kosmx/emotes/common/SerializableConfig.java) and load saved data.
4. Load emotes client and server-side

## Server-side
### on load:
* register network listeners:
  * New [`INetworkInstance`](https://github.com/KosmX/emotes/blob/dev/emotesCommon/src/main/java/io/github/kosmx/emotes/api/proxy/INetworkInstance.java) for every player. can be Mixin
  * receive [emote packet](https://github.com/KosmX/emotes/wiki/Emote-binary)
  * register [GeyserMC](https://geysermc.org/) integration `//TODO`
* register commands `//TODO`
### misc:
* open emote channel for new players

## Client-side
### on load:
* Bind emotes to keys from the config
* Register mod config screen
* Register mod keybindings:
* Register network:
  * Register packet receiver
  * When server opens the channel, send config packet
  * Close INetworkInstance on server disconnect
* Register commands `//TODO`

**And a lot more in emotesMain. Luckily that is a common module**