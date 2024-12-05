# Class: Connection
The `Connection` class is the main interface for using Owl Tree. Connections are configurable through the `Connection.Args` struct passed to the constructor. Once a connection is created, its configurations can't be changed. In order to change any configurations, you'll have to create a new connection. The three most important arguments are the connection's role, the server IPv4 address, and your app's id.

```cs
var client = new Connection(new Connection.Args{
    role = Connection.Role.Client,
    serverAddr = "123.123.123.123", // the server's address to connect to
    appId = "MyAppId"
});
```

The connection's role will determine how the connection will behave, and what RPCs will be allowed to be called on it. You can check what role a connection has through the `NetRole` member: 

```cs
if (connection.NetRole == Connection.Role.Server)
    Console.WriteLine("this is a server");
else if (connection.NetRole == Connection.Role.Client)
    Console.WriteLine("this is a client");
```

Your app id is a max 64 ASCII character string, and is used for simple client verification. If a client tries to connect to a server without a matching app id, it will be rejected. Support for proper Auth systems are planned for future versions.

You can read more about Connection Configuration [here](https://github.com/CaptainToTo/owl-tree/wiki/Connection-Configuration).

## Accessing & Managing Clients

Connections expose the clients connected to it through `ClientId`s. You can access all of the currently connected clients through the `Clients` member:

```cs
foreach (ClientId client in connection.Clients)
    Console.WriteLine(client);
```

Client ids are assigned when clients connect to a server. The local connection's client id can be gotten with `connection.LocalId`. The local id of the server will be `ClientId.None`.

Connections will also invoke events that you can subscribe to. Each passes the client id of the related client:

- `OnClientConnection`: Invoked when a remote client joins the connection. Invoked on the server when their connection request is accepted, and invoked on all other currently connected clients when they receive the new client id.
- `OnClientDisconnected`: Invoked when a remote client leaves the connection. This is invoked on both server and client, whether the client closed their connection themselves, or the server closed their connection for them.
- `OnReady`: Invoked on clients once their connection request has been accepted, and the server has assigned its client id. The passed client id will be the local id. Invoke on servers at creation.

To disconnect, clients may call `Disconnect()` to leave the server. If the server wants to remove a client, it may call the override `Disconnect(ClientId)`, and provide the client id of the client it wishes to disconnect.

```cs
client.Disconnect(); // leave the server
client.Disconnect(clientId); // ERROR! clients cannot disconnect other clients

server.Disconnect(); // disconnect all clients, and shut down the server
server.Disconnect(clientId); // disconnect the specified client
```

## Managing NetworkObjects

NetworkObjects are the primary way networked state is managed. NetworkObjects are created using the `Spawn()` method. This will instantiate the new object on all clients. Clients that join a connection will have all existing NetworkObjects spawned for them locally to match the server. However, their internal state will not match the server, so RPCs will need to be sent to the new client to make sure they are accurately reflecting the server state.

```cs
var myObj = server.Spawn<MyNetworkObject>(); // create a new network object, the spawn instruction will be sent to all connected clients
client.Spawn<MyNetworkObject>(); // ERROR! clients cannot spawn objects.
```

NetworkObjects are uniquely identified with `NetworkId`s. You can get NetworkObjects from a connection by using that object's network id:

```cs
var myObj = (MyNetworkObject)connection.GetNetworkObject(netId);

...

if (connection.TryGetObject(netId, out NetworkObject myObj)
{
    ...
}
```

NetworkObjects can be removed using the `Despawn()` method. Just like `Spawn()`, despawning will be synchronized to all connected clients.

```cs
server.Despawn(myObj); // remove the network object for all clients
client.Despawn(myObj); // ERROR! clients cannot despawn network objects
```

Similar to client events, object management also has its own set of events:

```cs
connection.OnObjectSpawn += (NetworkObject obj) => {...};
connection.OnObjectDespawn += (NetworkObject obj) => {...};
```

These events are invoked on both the server and the client, and after the NetworkObject's `OnSpawn()` and `OnDespawn()` methods are called.

You can read more about NetworkObjects [here](https://github.com/CaptainToTo/owl-tree/wiki/NetworkObjects).

## Simulation Loop

By default, connections will handle sending and receiving asynchronously from your main program thread. As RPC calls are received, they will be placed into a queue which can be empty by calling `ExecuteQueue()` in your main update loop. This will invoke all of the RPCs in the queue.

```cs
void UpdateLoop()
{
    while (connection.IsActive) // loop until disconnected
    {
        connection.ExecuteQueue(); // invoke all received RPCs
        Thread.Sleep(100);
    }
}
```

If you would like to keep the connection single-threaded, you can set the `threaded` argument to `false` when configuring the connection:

```cs
var client = new Connection(new Connection.Args{
    role = Connection.Role.Client,
    serverAddr = "123.123.123.123", // the server's address to connect to
    appId = "MyAppId",
    threaded = false // connection will now be single-threaded
});
```

In a single-threaded connection, you'll have to call the `Read()` and `Send()` operations yourself.

```cs
void UpdateLoop()
{
    connection.AwaitConnection(); // optionally block until the connection is ready

    while (connection.IsActive) // loop until disconnected
    {
        connection.Read(); // receive any packets
        connection.ExecuteQueue(); // invoke all received RPCs
        connection.Send(); // send any RPC calls that were made locally
        Thread.Sleep(100);
    }
}
```

The methods `Read()`, `Send()`, and `AwaitConnection()` can only be used in a single-threaded connection, and will throw errors if called on a threaded connection.