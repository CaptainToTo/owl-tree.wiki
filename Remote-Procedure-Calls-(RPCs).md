# Remote Procedure Calls (RPCs)

RPCs are the method of communication in OwlTree. RPCs must be public, non-static, virtual, methods with no return type on a NetworkObject class. RPCs are marked with the `Rpc` method attribute.

```cs
[Rpc(RpcPerms.AnyToAll, InvokeOnCaller = true, RpcProtocol = Protocol.Tcp)]
public virtual void MyRpc(int arg)
{
    ...
}
```

- `RpcPerms`: What type of connection is allowed to call the RPC, and who it can be sent to. 
    - `AuthorityToClients` will only allow the session authority (either server or host) to call it, and it will send to all clients. 
    - `ClientsToAuthority` allows only clients to call it, and it will be sent to the authority. 
    - `ClientsToClients` allows only clients to call it, and will be sent to all other clients and exclude the authority. 
    - `ClientsToAll` allows only clients to call it, and will send to both other clients and the authority.
    - `AnyToAll` allows either clients or authority to call it, and send it to everyone else.
- `InvokeOnCaller`: Whether or not the RPC should also be run on the connection that called it. By default, this is set to false. If set to true, the RPC will be locally executed immediately.
- `RpcProtocol`: Specify whether the RPC should be sent via TCP or UDP. Sending via TCP will ensure delivery, and execution order. Sending via UDP means the RPC may not be delivered, and could be executed out of order. UDP RPCs are managed with reliable UDP (RUDP) which will improve the reliability of execution order and delivery. By default, RPCs are sent via TCP.

## Caller and Callee Id
RPCs may have special arguments, marked with the `CallerId` or `CalleeId` parameter attributes. The `CallerId` attribute can be used to expose the ClientId of the connection that sent the RPC. If the caller is a server, then the id will be `ClientId.None`. `CallerId` parameters must be given a default value.

```cs
[Rpc(RpcCaller.ClientsToAuthority)]
public virtual void PingServer([CallerId] ClientId caller = default)
{
    Console.WriteLine("received ping from " + caller);
}
```

The `CalleeId` attribute can be used to target a specific client to receive the RPC. This will exclude all other clients from receiving the RPC. This cannot be used if the `RpcPerms` is set to `ClientsToAuthority`, as there can only be one possible callee, the authority.

```cs
[Rpc(RpcCaller.AuthorityToClients)]
public virtual void PingClient([CalleeId] ClientId callee)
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
- Tick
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

RPC protocols (byte layouts) are generated at compile time, and stored in a `RpcProtocols` implementation created by the OwlTree source generator. You can view the generated protocols by adding the [`RpcProtocols` logging flag](https://github.com/CaptainToTo/owl-tree/wiki/Connection-Configuration#logging) when configuring your connection.

When you invoke an RPC, you are actually invoking a proxy created by the source generator that will handle network logic. The proxy will pass the RPC to the connection for encoding and sending. Below is a diagram showing the lifetime of an RPC.

![rpc-lifetime](https://github.com/user-attachments/assets/66a34c9a-26b6-4ad6-8c29-bd6f6dd47b01)
