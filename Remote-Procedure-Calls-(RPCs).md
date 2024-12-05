# Remote Procedure Calls (RPCs)

RPCs are the method of communication in Owl Tree. RPCs must be public, non-static, virtual, methods with no return type on a NetworkObject class. RPCs are marked with the `Rpc` method attribute.

```cs
[Rpc(RpcCaller.Server, InvokeOnCaller = true, RpcProtocol = Protocol.Tcp)]
public virtual void MyRpc(int arg)
{
    ...
}
```

- `RpcCaller`: What type of connection is allowed to call the RPC. This can be `Client`, `Server`, or `Any`. By default, this is set to `Any`, which means both client and server connections can call the RPC.
- `InvokeOnCaller`: Whether or not the RPC should also be run on the connection that called it. By default, this is set to false. Is set to true, the RPC will be locally executed immediately.
- `RpcProtocol`: Specify whether the RPC should be set via TCP or UDP. Sending via TCP will ensure delivery, and execution order. Sending via UDP means the RPC may not be delivered, and could be executed out of order. By default, RPCs are set via TCP.

## RPC Caller and Callee
RPCs may have special arguments, marked with the `RpcCaller` or `RpcCallee` parameter attributes. The `RpcCaller` attribute can be used to expose the ClientId of the connection that sent the RPC. If the caller is a server, then the id will be `ClientId.None`. `RpcCaller` parameters must be given a default value.

```cs
[Rpc(RpcCaller.Client)]
public virtual void PingServer([RpcCaller] ClientId caller = default)
{
    Console.WriteLine("received ping from " + caller);
}
```

The `RpcCallee` attribute can be used to target a specific client to receive the RPC. This will exclude all other clients from receiving the RPC. This can only be used by servers, as clients are not allowed to directly send messages to each other.

```cs
[Rpc(RpcCaller.Server)]
public virtual void PingClient([RpcCallee] ClientId callee)
{
    Console.WriteLine("received ping from server");
}
```

## RPC Arguments

RPCs cannot accept just any type of argument. By default, these types are accepted RPC arguments:

- byte
- bool
- short & ushort
- int & uint
- long & ulong
- float
- double
- string (UTF8 encoded)

Owl Tree provided types:
- ClientId
- NetworkId
- NetworkVec2
- NetworkVec3
- NetworkVec4
- NetworkString (UTF8 encoded)
- NetworkList
- NetworkDict
- NetworkBitSet

You can make new accepted RPC argument types by implementing the `IEncodable` interface, which you can read more about [here](https://github.com/CaptainToTo/owl-tree/wiki/Encodable-Types).

An important note is that RPCs cannot pass references. When arguments are received, objects of those types are newly created, and filled based on their received values.

## Calling Scheme

RPC protocols (byte layouts) are generated at compile time, and stored in a `RpcProtocols` implementation created by the Owl Tree source generator. You can view the generated protocols by adding the [`RpcProtocols` logging flag](https://github.com/CaptainToTo/owl-tree/wiki/Connection-Configuration#logging) when configuring your connection.

When you invoke an RPC, you are actually invoking a proxy created by the Owl Tree source generator that will handle network logic. The proxy will pass the RPC to the connection for encoding and sending. Below is a diagram showing the lifetime of an RPC.

![rpc-lifetime](https://github.com/user-attachments/assets/66a34c9a-26b6-4ad6-8c29-bd6f6dd47b01)
