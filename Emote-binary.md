**Emote binary format**  

Emote binary format is used for networking and for saving emotes into files  
  
The binary array is a modular format type.  

The order of these bytes is important.

long: 8 bytes
int: 4 bytes
short: 2 bytes
String: int showing the size, then the byte array.
Using Java [ByteBuffer](https://docs.oracle.com/javase/8/docs/api/java/nio/ByteBuffer.html) native endianness, [BIG_ENDIAN](https://en.wikipedia.org/wiki/Endianness)

* int: version format number
* byte: purpose id. see [enum PacketTask](https://github.com/KosmX/emotes/blob/dev/emotesCommon/src/main/java/io/github/kosmx/emotes/common/network/PacketTask.java)
* byte: modules count. without the header (this)
* modules:  
  * byte: module ID. see [package-info.java](https://github.com/KosmX/emotes/blob/dev/emotesCommon/src/main/java/io/github/kosmx/emotes/common/network/package-info.java)
  * byte: module version.
  * int: module size in bytes without the module describer.
  * module bytes[]

Modules are located in [`emotes/emotesCommon/src/main/java/io/github/kosmx/emotes/common/network/objects/`](https://github.com/KosmX/emotes/tree/dev/emotesCommon/src/main/java/io/github/kosmx/emotes/common/network/objects)  
And are published in emtotesAPI `io.github.kosmx.emotes.common.network.objects`  

## Networking  
Emotecraft exchanges data with emote binary packages. The packet task tells the purpose of a message.  
Channel is registered in [`emotes:emote`](https://github.com/KosmX/emotes/blob/7b4a3463638b04d9b5cac189fca02252a3ed4ec9/emotesCommon/src/main/java/io/github/kosmx/emotes/common/CommonData.java#L35) [plugin channel](https://wiki.vg/Plugin_channels).  
The mod does **not** send any extra data in the message, even in [Forge](https://files.minecraftforge.net/net/minecraftforge/forge/) implementations.  

## Writing and Reading with EmotesAPI  
EmotesAPI provides an easy way to write/read emote packets/files.  
For more information, see [kosmx/emotes-proxy-template](https://github.com/KosmX/emotes-proxy-template)  
[`EmotePacket.Builder packetBuilder = new EmotePacket.Builder();`](
https://github.com/KosmX/emotes-proxy-template/blob/a66af81318e86cb663ebcc17f4db7cad6f659db2/src/main/java/io/github/kosmx/example/proxy/serverSideTemplate/ExampleServerNetwork.java#L54)