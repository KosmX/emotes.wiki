If you want to add or mess up emotes with a custom Emotecraft plugin, you should know this 

an Emote is stored in an [EmoteData](https://github.com/KosmX/emotes/blob/master/src/main/java/com/kosmx/emotecraftCommon/EmoteData.java) object.

When the game starts or the config screen loads, some code is called, what calls the [EmoteSerializer](https://github.com/KosmX/emotes/blob/master/src/main/java/com/kosmx/emotecraft/config/SerializableConfig.java) to every emote, including builtin and external emotes.
Then a config method is called, to assign keybindings and fast choose wheel to some emotes.
Emotes are stored in a list inside of an [EmoteHolder](https://github.com/KosmX/emotes/blob/master/src/main/java/com/kosmx/emotecraft/config/EmoteHolder.java)object.  
Its purpose is to store the emote's name, description, and other client-related information.  
<br>
When an emote is played, the mod first calls the clientStartEmote function inside the [ClientNetwork] 
 (https://github.com/KosmX/emotes/blob/master/src/main/java/com/kosmx/emotecraft/network/ClientNetwork.java) class.  
This method invoke the [startPlayClientEmote](https://github.com/KosmX/emotes/blob/master/src/main/java/com/kosmx/emotecraft/EmotecraftCallbacks.java) Callback with 4 arguments: (EmoteData the_emote_itself, PlayerEntity the_player, EmoteHolder the_emote_holder, boolean has_the_server_emotecraft_installed)
<br>If the callback returns with Fail, it will cancel the emote to be streamed and played.  
<br>
Then the EmoteData will be sent to the server after being serialized into a network packet with [EmotePacket](https://github.com/KosmX/emotes/blob/master/src/main/java/com/kosmx/emotecraftCommon/network/EmotePacket.java).   
If everything is done, the emote will be 'converted' into an [EmotePlayer](https://github.com/KosmX/emotes/blob/master/src/main/java/com/kosmx/emotecraft/model/EmotePlayer.java) object and will be played on the Client.  
<br>
But what about the other players?
After the server streams the packets (more about it here), the client will receive the packet.  
When it receives that packet, it will serialize it back into an EmoteData object.  
Another callback will be invoked there, and the EmoteData object will be converted into an EmotePlayer as the client plays it.  
<br>
EmotePlayer is directly assigned to a player and helps the EmoteData to become alive, you shouldn't do anything with it.