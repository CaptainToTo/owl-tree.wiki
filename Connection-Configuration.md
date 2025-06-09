# Connection.Args

Connections are configurable through a `Connection.Args` object, passed to the constructor.

```cs
var client = new Connection(new Connection.Args{
    role = NetRole.Client,
    serverAddr = "123.123.123.123", // the server's address to connect to
    appId = "MyAppId",
    SessionId = "MyAppSession"
});
```

The connection's role will determine how the connection will behave, and what RPCs will be allowed to be called on it. Your app and session ids are max 64 ASCII character strings used for simple client verification. If a client tries to connect to a server without a matching app and session id, it will be rejected. Support for proper Auth systems are planned for future versions.

## Configuring Sockets

Along with the server IP address, you can also assign the port numbers used for the TCP and UDP sockets the connection will use. These port number will be used for the server. Client port numbers are automatically assigned. Providing a port number of 0, will automatically assign the port on the server. The buffer size used for sending and receiving can also be configured. This will impact the maximum amount of data that can be sent with a single RPC call.

```cs
new Connection.Args{
    tcpPort = 8000, // the tcp port the server is bound to
    udpPort = 9000, // the udp port the server uses for receiving packets
    bufferSize = 2048 // buffer is 2KB
}
```

## Simulation Control

Sessions can use different simulation control systems. The system selected must be the same across all clients and the server. There are 4 options available:

- **Rollback:** RPCs are separated into simulation ticks. Each `ExecuteQueue()` will only execute RPCs that were originally sent on the current simulation tick. With rollback, RPCs received from previous ticks (which may happen regularly due to latency) will trigger a resimulation. A resimulation will rewind the simulation back to that old tick, and re-execute all RPCs up to the current tick. This is best for games that need low latency, and can afford higher memory usage.
- **Lockstep:** RPCs are separated into simulation ticks. Each `ExecuteQueue()` will only execute RPCs that were originally sent on the current simulation tick. The next tick is only executed once all RPCs from all clients/the server from the next tick are received. This is best for games that can afford potentially high input delay, as the time between invoking an RPC and having it execute is reliant on clients' latencies.
- **Snapshot:** RPCs are separated into simulation ticks. Each `ExecuteQueue()` will only execute RPCs that were originally sent on the current simulation tick. RPCs received from previously ticks will simply be executed with the next tick. This is best for games where simulation ticks have a regular frequency, but would benefit from reduced memory usage.
- **None:** No simulation control will be used, all RPCs currently received will be immediately executed upon calling `ExecuteQueue()`. There will be no simulation tick. This is best for games will irregular simulation tick frequencies, such as turn-based games.

When using a simulation control system, it's important to call `ExecuteQueue()` at a regular frequency. The frequency it is called at needs to be passed to the connection through the `simulationTickRate` arg.

```cs
new Connection.Args{
    simulationControl = SimulationBufferControl.None, // default simulation system is none
    simulationTickRate = 20 // millisecond frequency of simulation ticks, default is 20 (50 ticks/sec)
}
```

## Managing Connection Requests

Besides the app and session ids, you can also choose to reject clients that don't match a minimum version number of either OwlTree, or your application. You can also specify a maximum number of clients a session can have connected at a time. If that max is hit, then any subsequent connection requests will be rejected until clients disconnect. In a relayed peer-to-peer session, you may also specify the IP address of a pre-assigned host client. If this is specified, then connection requests from any other client will be rejected until the assigned host has joined. Similarly, a whitelist of `IPAdress`'s can be provided to restrict the session to only the designated clients.

```cs
new Connection.Args{
    minOwlTreeVersion = 0, // 0 means all versions are accepted
    appVersion = 10, // the current version of you app
    minAppVersion = 5, // if clients' app versions aren't this at a minimum, they will be rejected
    maxClients = 4, // only 4 clients can be connected at a time
    hostAddr = "123.123.123.123", // if specified, the host must connect first
    whitelist = [addr1, addr2, addr3, addr4] // only these clients can join the session.
}
```

On the client side, you can configure the frequency of connection requests, and the number of attempts clients will make before giving up.

```cs
new Connection.Args{
    connectionRequestRate = 5000, // milliseconds between each connection request attempt
    connectionRequestLimit = 10, // the client will make 10 attempts to connect before giving up
    connectionRequestTimeout = 20000 // duration of time server will wait for clients after accepting their connection request
}
```

Once a client's connection request is accepted, the server will require it to form a TCP handshake within a timeout period. Otherwise, the connection request will be dropped. If the client connection fails all of its requests, then it will become inactive, and a new connection will have to be made to try again.

## Relay Behavior

Relay sessions can be configured to allow host migration, meaning the host can reassign authority to a different client. Relays can also be configured to remain active, even after all clients have disconnected. By default, relays do not allow host migration, and will shut down when empty.

```cs
new Connection.Args{
    migratable = true, // host role can be migrated to another client
    shutdownWhenEmpty = false // relay will remain open even when empty
}
```

If a relay is configured to remain open when empty, it must also allow host migration.

## Threading

By default, connections handle sending and receiving packets in a separate thread. This can be disabled to make the connection single-threaded. You can also change the thread's update speed to send and receive packets slower, or faster.

```cs
new Connection.Args{
    threaded = true, // set to false to make connection single-threaded
    threadUpdateDelta = 40 // millisecond send & receive timing on threaded connections
}
```

## Packet Transformers

Connections expose the underlying packets it sends and receives through `Transformer`s. These are ordered procedure calls that can be used for diagnostics, or for augmenting packets. There are two sets of transforms for each connection, `readSteps`, applied to all incoming packets, and `sendSteps`, applied to all outgoing packets. A compression transform is already provided to you, and is enabled by default. 

```cs
new Connection.Args{
    useCompression = true, // already enabled by default, adds compression to send and read steps with a priority of 100
    readSteps = [ // applied to all incoming TCP and UDP packets
        new NetworkBuffer.Transformer{
            priority = 50,
            step = CheckForFlag
        }
    ],
    sendSteps = [ // applied to all outgoing TCP and UDP packets
        new NetworkBuffer.Transformer{
            priority = 50,
            step = SetFlag
        }
    ]
};

void CheckForFlag(Packet packet)
{
    if (packet.header.flag1)
        Console.WriteLine("flag enabled");
}

void SetFlag(Packet packet)
{
    packet.header.flag1 = true;
}

...

// observe bandwidth usage through the Bandwidth member of the connection
Console.WriteLine($"Recv: {connection.Bandwidth.IncomingKbPerSecond()}");
Console.WriteLine($"Send: {connection.Bandwidth.OutgoingKbPerSecond()}");
```

Transformers are ordered by their `Priority`, in ascending order. You can read more about transformers and packets [here]().

## Logging

Connections have an internal logging system that you can configure to output specific message types. You can also inject the function called to write logs.

```cs
new Connection.Args{
    printer = Console.WriteLine, // inject a function to use to write logs
    verbosity = Logger.Includes().All() // output all log types
}
```

The available log types are enabled with:

```cs
Logger.Includes()
    .SpawnEvents() // output logs for any network object spawning/despawning events
    .ClientEvents() // output logs for any client events
    .SimulationEvents() // output logs for simulation control events
    .ConnectionAttempts() // output any connection attempts
    .AllTypeIds() // output all know NetworkObject types to the connection when created
    .AllRpcProtocols() // output all know RPC protocols to the connection when created
    .RpcCalls() // output sent RPCs
    .RpcReceives() // output received RPCs
    .RpcCallEncodings() // output a summary of the byte encodings for sent RPCs
    .RpcReceiveEncodings() // output a summary of the byte encodings for received RPCs
    .TcpPreTransform() // output full TCP packets, before applying send/read steps
    .TcpPostTransform() // output full TCP packets, after applying send/read steps
    .UdpPreTransform() // output full UDP packets, before applying send/read steps
    .UdpPostTransform() // output full UDP packets, after applying send/read steps
    .Pings() // output ping send, receives, and resolves.
    .Exceptions() // output caught errors thrown during the runtime of this connection
    .LogSeparators() // add visual separators between logs
    .LogTimestamps() // add UTC timestamps to all logs
    .All() // enable all of the above
```

You may also enable bandwidth measurement, which will record the amount data being sent and received. Bandwidth measurement is disabled by default.

When you have bandwidth measurement enabled, you can access a `Bandwidth` object on the connection where you can access bandwidth usage data for that connection.

```cs
new Connection.Args{
    measureBandwidth = true, // bandwidth will now be measured
    bandwidthReporter = (bandwidth) => Console.WriteLine($"Send Rate: {bandwidth.OutgoingKbPerSecond()}, Recv Rate: {bandwidth.IncomingKbPerSecond()}") 
}
```