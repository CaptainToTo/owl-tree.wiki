## Network Collections

RPCs can accept collections as long as they implement the [`IEncodable` and `IVariableLength` interfaces](https://github.com/CaptainToTo/owl-tree/wiki/Encodable-Types). Owl Tree provides several for you to use. They all require a special Capacity type, which will determine their max size.

```cs
NetworkList<Capacity32, int> myList; // can hold a maximum of 32 elements
```

The capacities provided are 8, 16, 32, 64, 128, 256, and 512.

### NetworkList<C, T>

NetworkLists are a thin wrapper around the standard generic List<T> type. The element type of the network list must be encodable, since NetworkList itself is an encodable type, recursive structures are possible:

```cs
NetworkList<Capacity8, NetworkList<Capacity8, float>> matrix;
```

### NetworkDict<C, K, V>

A thin wrapper around the standard generic Dictionary<K, V> type. Both the key and value types must be encodable. The capacity type specifies the maximum number of key-value pairs that can exist in the collection.

```cs
NetworkDict<Capacity16, NetworkId, NetworkVec3> npcPositions;

npcPositions.Add(npc.Id, NetworkVec3.Zero);

var curPos = npcPositions[npc.Id];
```

### NetworkBitSet<C>

Implements a simple bit set. The capacity type specifies the number of flags that will be available in the bit set. Flags are accessible through indexing:

```cs
NetworkBitSet<Capacity64> bitSet;

bitSet[50] = true;

bool state = bitSet[10];

foreach (bool bit in bitSet)
    ...
```

## Network Vectors

There are three types of float vectors provided: `NetworkVec2`, `NetworkVec3`, and `NetworkVec4`. Each provide basic operator overrides, and some math utilities.

## NetworkString<C>

NetworkStrings are a more robust option for passing strings as RPC arguments over simply using standard strings. NetworkStrings provide a capacity type, which specifies the maximum number of characters the string can hold. Exceeding this value will result in the remaining characters being cut off, and will not be sent. Unlike normal strings, NetworkStrings can also pass more data. String length is encoded as a single byte, whereas NetworkString length is encoded as a 32 bit integer.