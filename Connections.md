# Connections
The `Connection` class is the main interface for using OwlTree. Connections are configurable through the `Connection.Args` object passed to the constructor. Once a connection is created, its configurations can't be changed. In order to change any configurations, you'll have to create a new connection. The most important arguments are the connection's role, the server IP address and port numbers, your app's id, and a session id.

```cs
var client = new Connection(new Connection.Args{
    role = NetRole.Client,
    serverAddr = "123.123.123.123", // the server's address to connect to
    tcpPort = 8000, // the TCP port the server is bound to
    udpPort = 9000, // the UDP port the server is bound to
    appId = "MyAppId",
    sessionId = "MyAppSession"
});
```

The connection's role will determine how the connection will behave, and what RPCs will be allowed to be called on it. You can check what role a connection has through the `NetRole` member: 

```cs
switch (connection.NetRole)
{
    // connection is hosting a server authoritative session
    // it has authority over objects, and will manage clients
    case NetRole.Server:
        break;

    // connection is hosting a relayed peer-to-peer session
    // it will manage clients, but will only relay messages back-and-forth between clients
    case NetRole.Relay:
        break;

    // connection is a host-client with authority over a relayed peer-to-peer session
    // it can spawn and despawn objects, and give instructions to the relay server managing the session
    case NetRole.Host:
        break;

    // connection is a client that has joined a session, it has no authority
    case NetRole.Client:
        break;
}
```

The server IP and port numbers are needed by servers to know what endpoints to bind to, and are needed by clients to know what to connect to. By default, the IP address will be `127.0.0.1`, the TCP port will be `8000`, and the UDP port will be `9000`. To auto assign port numbers, use a value of 0 when creating the server.

Your app and session id are a max 64 ASCII character strings that are used for simple client verification. If a client tries to connect to a server without a matching app and session id, it will be rejected. Support for proper Auth systems are planned for a future version.

You can read more about Connection Configuration [here](https://github.com/CaptainToTo/owl-tree/wiki/Connection-Configuration).

## Sessions

Sessions represent isolated instances of your app. Your app id distinguishes your program from others, and session ids distinguish individual instances of your app from each other. A server or relay connection can host one session. If you want to be running multiple sessions, you'll need to run multiple server/relay connections. A good resource to reference is the [monolith relay service](https://github.com/CaptainToTo/owl-tree/tree/main/Addons/MonolithRelayService) provided by OwlTree.

You can access both app id and session id of a connection through the corresponding members:

```cs
Console.WriteLine($"AppId: {connection.AppId}, SessionId: {connection.SessionId}");
```

## Authority

OwlTree uses a single authority architecture. This means that one connection is treated as the "single source of truth", which other connections will be required to match. In a server authoritative session, the server connection is the authority, and in a relayed peer-to-peer session, one of clients is designated as the "host-client" authority. Being an authority of a session means that you control what objects are spawned and despawned synchronously, and can disconnect clients.

To check if a connection is the authority, you can use the `IsAuthority` member.

```cs
if (connection.IsAuthority)
    // this connection is the session authority

if (clientId == connection.Authority)
   // this client is the authority, a server authoritative session will always have an authority of ClientId.None
```

In a relayed peer-to-peer session, the host may choose to migrate authority off of themselves, and give it to another client.

```cs
host.MigrateHost(clientId); // assign the specified client as the new authority

// invoked when the host is reassigned
connection.OnHostMigration += (newHost) => Console.WriteLine(newHost.ToString());
```

This can only be done if the `migratable` flag is enabled for the session. If host migration is enabled, then authority will automatically be reassigned to a different client if the host disconnects. If this happens, `OnHostMigration` will be invoked before `OnClientDisconnect`.

## Joining A Session

As soon as a client connection is created, it will begin attempting to connect to the server. While it is connecting, it naturally won't have access to session data like client ids, and spawned objects. The connection will invoke the `OnReady` event when it has successfully joined the session.

```cs
client.OnReady += (id) => Console.WriteLine($"Local Id: {id}");

if (client.IsReady)
    // true once the client has joined the session, will be true until disconnected
```

Whether or not a connection has joined a session can be observed by the `IsReady` member. Once the connection is disconnected, `IsReady`, and `IsActive` will become false. Use `IsReady` to determine if a connection has joined a session, and `IsActive` to determine if a connection has shutdown.

## Accessing & Managing Clients

Connections expose the clients connected to it through `ClientId`s. You can access all of the currently connected clients through the `Clients` member:

```cs
foreach (ClientId client in connection.Clients)
    Console.WriteLine(client);
```

Client ids are assigned when clients connect to a server. The local connection's client id can be gotten with `connection.LocalId`. The local id of the server will always be `ClientId.None`.

Connections will also invoke events that you can subscribe to. Each passes the client id of the related client:

- `OnClientConnection`: Invoked when a remote client joins the connection. Invoked on the server when their connection request is accepted, and invoked on all other currently connected clients when they receive the new client id.
- `OnClientDisconnected`: Invoked when a remote client leaves the connection. This is invoked on both server and client, whether the client closed their connection themselves, or the server closed their connection for them.
- `OnReady`: Invoked on clients once their connection request has been accepted, and the server has assigned its client id. The passed client id will be the local id. Invoke on servers at creation.
- `OnHostMigration`: Invoked when a relayed peer-to-peer session migrates authority to another client. The passed client id will be the new client authority (a.k.a. host).

To disconnect, clients may call `Disconnect()` to leave the server. If the server or host-client wants to remove a client, it may call the override `Disconnect(ClientId)`, and provide the client id of the client it wishes to disconnect.

```cs
client.Disconnect(); // leave the server
client.Disconnect(clientId); // ERROR! clients cannot disconnect other clients

server.Disconnect(); // disconnect all clients, and shut down the server
server.Disconnect(clientId); // disconnect the specified client

host.Disconnect(); // leave the server, by default session shuts down when authority leaves
host.Disconnect(clientId); // tell the relay server to disconnect the specified client
```

Connections can get the round-trip time to other connections in the session using the `Ping()` method.

```cs
PingRequest request = client.Ping(ClientId.None); // ping the server

// subscribe to request completion event
request.OnResolved += (r) => Console.WriteLine(r.Ping);

// or wait for ping to be resolved
while (!request.Resolved) { ... }

if (request.Failed)
    Console.WriteLine("ping failed");
else
    Console.WriteLine("time to server: " + request.TimeToTarget + ", time back: " + request.TimeToResponse);
```

Clients can ping other clients, in which case the ping will be relayed through the server between the source and the target.

## Managing NetworkObjects

NetworkObjects are the primary way networked state is managed. NetworkObjects are created using the `Spawn()` method. This will instantiate the new object on all clients. Clients that join a connection will have all existing NetworkObjects spawned for them locally to match the authority. However, their internal state will not be synchronized, so RPCs will need to be sent to the new client to make sure they are accurately reflecting the authority state.

```cs
// create a new network object, the spawn instruction will be sent to all connected clients
var myObj = server.Spawn<MyNetworkObject>(); 
var myObj = host.Spawn<MyNetworkObject>();

client.Spawn<MyNetworkObject>(); // ERROR! clients cannot spawn objects
relay.Spawn<MyNetworkObject>(); // ERROR! relays cannot spawn objects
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
// remove the network object for all clients
server.Despawn(myObj); 
host.Despawn(myObj);

client.Despawn(myObj); // ERROR! clients cannot despawn network objects
relay.Despawn(myObj); // ERROR! relays cannot despawn network objects
```

Similar to client events, object management also has its own set of events:

```cs
connection.OnObjectSpawn += (NetworkObject obj) => {...};
connection.OnObjectDespawn += (NetworkObject obj) => {...};
```

These events are invoked on both the authority and clients, and after the NetworkObject's `OnSpawn()` and `OnDespawn()` methods are called.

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
    role = NetRole.Client,
    serverAddr = "123.123.123.123", // the server's address to connect to
    appId = "MyAppId",
    sessionId = "MyAppSession",
    threaded = false // connection will now be single-threaded
});
```

In a single-threaded connection, you'll have to call the `Recv()` and `Send()` operations yourself.

```cs
void UpdateLoop()
{
    connection.AwaitConnection(); // optionally block until the connection is ready

    while (connection.IsActive) // loop until disconnected
    {
        connection.Recv(); // receive any packets
        connection.ExecuteQueue(); // invoke all received RPCs
        connection.Send(); // send any RPC calls that were made locally
        Thread.Sleep(100);
    }
}
```

The methods `Recv()`, `Send()`, and `AwaitConnection()` can only be used in a single-threaded connection, and will throw errors if called on a threaded connection.

## Simulation Control

If you've enabled a simulation control system, RPCs will be separated by simulation `Tick`. You can access 2 simulation tick values.

The `LocalTick` is the simulation tick RPCs sent from the local connection will be assigned to. The `PresentTick` is the simulation tick RPCs received and currently being run belong to.

```cs
obj.SendMessage("hello world", connection.LocalTick);

...

[Rpc]
public virtual void SendMessage(string m, Tick t)
{
    if (Connection.PresentTick == t)
        Console.WriteLine(m);
}
```

## Generic Object Maps

Each connection contains generic object maps, accessible through the `Maps` member, that can be used to associate objects to each other, per connection. For example, the Unity add-on uses this to map `GameObjectId`s to `NetworkGameObject`s. 

```cs
GameObjectId id = new GameObjectId(1);
NetworkGameObject obj = connection.Maps.Get(id);
```

This allows OwlTree to be extended with your own object mappings, similar to the `NetworkId` - `NetworkObject` relationship. Maps are not synchronized between clients. In order to keep them synchronized, you will need to have a NetworkObject that will manage that relationship.

Maps are distinguished by their key and value types. Create a new map with `AddMap<K, V>()`, add new pairs with `Add()`, and remove them with `Remove()`.

```cs
public class PlayerManager : NetworkObject
{
    public override void OnSpawn()
    {
        Connection.Maps.AddMap<ClientId, Player>();
        Connection.OnClientConnected += (id) => Connection.Maps.Add(id, new Player(id));
        Connection.OnClientDisconnect += (id) => Connection.Maps.Remove(id);
    }
}
```

This map is then accessible through the connection.

```cs
public class Enemy : NetworkObject
{
    // player this enemy with focus on for attacking
    private Player _target;

    public override void OnSpawn()
    {
        float closestDist = float.MaxValue;
        // GetValues returns an iterable of the values of a map
        foreach (Player player in Connection.Maps.GetValues<ClientId, Player>())
        {
             if (player.DistanceTo(this) < closestDist)
             {
                 _target = player;
                 closestDist = player.DistanceTo(this);
             }
        }

        Connection.OnClientConnected += CheckForTargetSwitch;
    }

    private void CheckForTargetSwitch(ClientId id)
    {
        Player player = Connection.Maps.Get(id);
        if (player.DistanceTo(this) < _target.DistanceTo(this))
             _target = player;
    }
}
```

In your program, there may not be a way to guarantee that objects will be mapped by the time it will be searched for. In the above example, there's no guarantee that the player manager will add the new player object before the enemy looks for that object. If this happens, then `Connection.Maps.Get(id)` in `CheckForTargetSwitch` will throw an error because the id key doesn't exist yet. To handle this, you can use `WaitForObject()`.

```cs
private void CheckForTargetSwitch(ClientId id)
{
    Connection.WaitForObject<ClientId, Player>(id, (player) => {
        if (player.DistanceTo(this) < _target.DistanceTo(this))
            _target = player;
    });
}
```

This will wait for the given key to exist, then invokes the callback.