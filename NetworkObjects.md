# NetworkObjects

The `NetworkObject` class is the primary way state is managed on connections. Inherit from `NetworkObject` to create classes that can implement RPCs. Currently, the only way to communicate between client and server is through RPCs. You can read more about RPCs [here](https://github.com/CaptainToTo/owl-tree/wiki/Remote-Procedure-Calls-(RPCs)).

Spawned NetworkObjects are each assigned a `NetworkId`, which is a unique identifier per connection. This means a NetworkObject and its network id value are only associated with each other on the connection that object belongs to.

The object's network id is accessible through the `Id` member, and the connection that manages it is accessible through the `Connection` member.

In the below example, a `PlayerManager` network object is used to spawn new `Players` that can move around.

```cs
PlayerManager.cs
--------------
using OwlTree;

public class PlayerManager : NetworkObject
{
    public override void OnSpawn()
    {
        Connection.OnClientConnected += AddPlayer
        Connection.OnClientDisconnected += RemovePlayer
    }
    
    // relates client ids to the network ids of the player objects
    private NetworkDict<Capacity8, ClientId, NetworkId> _playerDict = new();
   
    public Player GetPlayer(ClientId id) => (Player)Connection.GetNetworkObject(_playerDict[id]);
    
    // spawn new player objects when a client connects
    private void AddPlayer(ClientId id)
    {
        // only spawn player objects if this is on the server
        if (Connection.NetRole == Connection.Role.Server)
        {
            var newPlayer = Connection.Spawn<Player>();
            CachePlayer(id, newPlayer.id);
            SendState(id, _playerDict);
        }
    }
    
    // send full player manager state to the new player to get them up-to-date
    [Rpc(RpcCaller.Server)]
    public virtual void SendState([RpcCallee] ClientId newPlayer, NetworkDict<Capacity8, ClientId, NetworkId> dict)
    {
        _playerDict = dict;
        foreach (var pair in _playerDict)
            GetPlayer(pair.Value).SetClientId(pair.Key);
    }
    
    // add the new player object to the player manager on all clients
    [Rpc(RpcCaller.Server, InvokeOnCaller = true)]
    public virtual void CachePlayer(ClientId client, NetworkId id)
    {
         _playerDict.Add(client, id);
         GetPlayer(client).SetClientId(pair.Key);
    }
    
    // remove the player object from the game
    private void RemovePlayer(ClientId id)
    {
        // only server can despawn the player object
        if (Connection.NetRole == Connection.Role.Server)
            Connection.Despawn(GetPlayer(id));
        _playerDict.Remove(id);
    }
}
```

```cs
Player.cs
--------------
using OwlTree;

public class Player : NetworkObject
{
    public NetworkVec2 Pos { get; private set; }
    public ClientId Client { get; private set; }
    public bool IsLocal { get { return Client != ClientId.None && Client == Connection.LocalId; } }
    
    public void SetClientId(ClientId client) => Client = client;
    
    // simulation update loop: collect input, and apply movement
    public void Update(float delta)
    {
        // do not apply input to non-local player
        if (!IsLocal || !IsActive) return;

        NetworkVec2 inputDir = /* collect player input here */;
        ApplyPosition(Pos + (inputDir * delta)); // send new position to server
    }
    
    // deliver player input to server for authentication, and dispersal to other clients
    // also invoked locally to provide client-side prediction
    // sent through UDP since this RPC will be made many times per second, and delivery is not critical
    [Rpc(RpcCaller.Client, InvokeOnCaller = true, RpcProtocol = Protocol.Udp)]
    public virtual void ApplyPosition(NetworkVec2 newPos, [RpcCaller] ClientId caller)
    {
        // verify on server
        if (Connection.NetRole == Connection.Role.Server)
        {
           // if invalid move, rollback position
           if (caller != Client || (newPos - Pos).Magnitude() > 2)
           {
               foreach (var client in Connection.Clients)
                   EncforcePosition(client, Pos);
           }
           // otherwise send the new position to all other players
           // skip client who sent the update to prevent rubber-banding
           else
           {
               Pos = newPos;
               foreach (var client in Connection.Clients)
               {
                   if (client != Client)
                       EncforcePosition(client, Pos);
               }
           }
        }
        // if this is the caller client, apply movement for client-side prediction
        else
        {
            Pos = newPos;
        }
    }
    
    // called by server to send updated position to clients
    [Rpc(RpcCaller.Server, RpcProtocol = Protocol.Udp)]
    public virtual void EnforcePosition([RpcCallee] ClientId callee, NetworkVec2 newPos)
    {
        Pos = newPos;
    }
}
```

## Dealing With Proxies

When you create a new NetworkObject with `Spawn()`, you actually receive a proxy created by the Owl Tree source generator. This proxy is used to handle network logic for RPCs. Using `GetType()` on a NetworkObject will return your created NetworkObject type. To get the type of the proxy, use `GetProxyType()`.

```cs
Player player = connection.Spawn<Player>();
player.GetType(); // returns "Player"
player.GetProxyType(); // return "PlayerProxy"
```

![proxy-factory](https://github.com/user-attachments/assets/c49e20fb-a17f-477a-85b6-b385455fa423)
