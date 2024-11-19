# IEncodable

To make a type a valid RPC argument, you'll need to implement the `IEncodable` interface. This will require three methods:

- `ByteLength()`: Returns a fixed number of bytes the encodable will require.
- `InsertBytes()`: Encodes data into a given span of bytes, which will have the number of bytes given by `ByteLength()`.
- `FromBytes()`: Decodes data from a span of bytes, which will have the number of bytes given by `ByteLength()`. This will be used to fill an empty version of the object.

Below is an example of int vector that's implemented IEncodable:

```cs
using OwlTree;
using System;

public struct IntVector2 : IEncodable
{
    public int x;
    public int y;

    public IntVector2()
    {
        x = 0;
        y = 0;
    }

    public IntVector2(int x, int y)
    {
        this.x = x;
        this.y = y;
    }

    public int ByteLength() => 8;

    public void InsertBytes(Span<byte> bytes)
    {
        BitConverter.TryWriteBytes(bytes, x);
        BitConverter.TryWriteBytes(bytes.Slice(4), y);
    }

    public void FromBytes(ReadOnlySpan<byte> bytes)
    {
        x = BitConverter.ToInt32(bytes);
        y = BitConverter.ToInt32(bytes.Slice(4));
    }
}
```

An auto implementation of the interface is planned for future versions.

## IVariableLength

You may have a type that can vary in size. In which case, you must implement the `IVariableLength` interface. This will allow you to return different values in `ByteLength()`, and will add another method to implement, `MaxLength()`. This should return the absolute max number of bytes the encodable can require. If that size is ever exceeded, then an error will be thrown, and the RPC will not be sent. Similarly, if that size is exceeded on a receiving RPC argument, an error will be thrown, and the RPC will not be invoked.

Below is an example of an auto-scaling uint. It will minimize the number of bytes it requires based on its value:

```cs
using OwlTree;
using System;

public struct AutoUInt : IEncodable, IVariableLength
{
    uint value;
    
    public AutoUInt(uint value)
    {
        this.value = value;
    }
  
    public int ByteLength()
    {
        if (value <= byte.MaxValue)
            return 1;
        if (value <= ushort.MaxValue)
            return 2;
        return 4;
    }

    public int MaxLength() => 4;

    public void InsertBytes(Span<byte> bytes)
    {
        if (value <= byte.MaxValue)
            bytes[0] = (byte)value;
        if (value <= ushort.MaxValue)
            BitConverter.TryWriteBytes(bytes, (ushort)value);
        else
            BitConverter.TryWriteBytes(bytes, value);
    }

    public void FromBytes(ReadOnlySpan<byte> bytes)
    {
        if (value <= byte.MaxValue)
            value = bytes[0];
        if (value <= ushort.MaxValue)
            value = BitConverter.ToUInt16(bytes);
        else
            value = BitConverter.ToUInt32(bytes);
    }
}
```

Variable length encodables are sent with their length encoded as a 32 bit integer. This means this example isn't practical, since it will always take more bytes than just the 4 a normal uint would require.

## Provided Encodables

Owl Tree provides some encodable types out of the box.

Float vectors:
- `NetworkVec2`
- `NetworkVec3`
- `NetworkVec4`

Collections:
- `NetworkList`
- `NetworkDict`
- `NetworkBitSet`

Strings:
- `NetworkString`