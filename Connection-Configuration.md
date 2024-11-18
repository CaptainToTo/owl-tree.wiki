# Connection.Args

Connections are configurable through the `Connection.Args` struct, passed to the constructor.

```cs
var client = new Connection(new Connection.Args{
    role = Connection.Role.Client,
    serverAddr = "123.123.123.123", // the server's address to connect to
    appId = "MyAppId"
});
```

The connection's role will determine how the connection will behave, and what RPCs will be allowed to be called on it. Your app id is a max 64 ASCII character string, and is used for simple client verification. If a client tries to connect to a server without a matching app id, it will be rejected. Support for proper Auth systems are planned for future versions.

## Configuring Sockets

Along with the server address, you can also assign the port numbers used for the TCP and UDP sockets the connection will use. Support for auto-assigning port numbers is planned for future versions. The buffer size used for sending and receiving can also be configured. This will impact the maximum amount of data that can be sent with a single RPC call.

```cs
new Connection.Args{
    tcpPort = 8000, // the tcp port the server is bound to
    serverUdpPort = 9000, // the udp port the server uses for receiving packets
    clientUdpPort = 9001, // the udp port clients use for receiving packets
    bufferSize = 2048 // buffer is 2Kb
}
```

## Managing Connection Requests

Besides the app id, you can also choose to reject clients that don't match a minimum version number, of either OwlTree, or your application. You can also specify a maximum number of clients a server can have connected at a time. If that max is hit, then any subsequent connection requests will be rejected until clients disconnect.

```cs
new Connection.Args{
    minOwlTreeVersion = 0, // 0 means all versions are accepted
    appVersion = 10, // the current version of you app
    minAppVersion = 5 // if clients' app versions aren't this at a minimum, they will be rejected
    maxClients = 4 // only 4 clients can be connected at a time
}
```

On the client side, you can configure the frequency of connection requests, and number of attempts clients will make before giving up.

```cs
new Connection.Args{
    connectionRequestRate = 5000, // milliseconds between each connection request attempt
    connectionRequestLimit = 10 // the client will make 10 attempts to connect before giving up
}
```

If the client connection fails all of its requests, then it will become inactive, and a new connection will have to be made to try again.

## Threading

By default, connections handle sending and receiving packets in a separate thread. This can be disabled to make the connection single-threaded. You can also change the thread's update speed to send and receive packets slower, or faster.

```cs
new Connection.Args{
    threaded = true, // set to false to make connection single-threaded
    threadUpdateDelta = 40 // millisecond send & receive timing on threaded connections
}
```

## Packet Transformers

Connections expose the underlying packets through `Transformer`s. These are ordered procedure calls that can used for diagnostics, or for augmenting packets. There are two sets of transforms for each connection, `readSteps`, applied to all incoming packets, and `sendSteps`, applied to all outgoing packets. A compression transform is already provided to you, and is enabled by default.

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
    .SpawnEvents() // output logs for any network object spawning/despawning events.
    .ClientEvents() // output logs for any client events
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
    .LogSeparators() // add visual separators between logs
    .LogTimestamps() // add UTC timestamps to all logs
    .All() // enable all of the above
```