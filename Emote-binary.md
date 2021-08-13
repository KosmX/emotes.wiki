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
