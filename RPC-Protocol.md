## Protocol Explanation
Request/reply, often called RPC, is a popular pattern to implement with a messaging broker like RabbitMQ. One of the popular use cases is a microservices based architecture where one service requests data from another service.

A complete documentation is available [here](https://www.rabbitmq.com/docs/local-random-exchange).  
Note that RabbitMQ version 4.0 is the minimal version that supports the RPC protocol.

## Code Example
On following example, _IRpcServerService_ and _IRpcCleintService<T>_ will be used. No extension method for the _IServiceCollection_ is available so it will be required to register them at startup.

### Micro Service A (Acts like RPC Server)
```csharp
var rpcServerService = serviceProvider.GetRequiredService<IRpcServerService>();
var disposable = await this.rpcServerService.ListenForRequestAsync<int, string>("Primary", "rpc_request", OnReceiveAsync);

....

private static Task<string> OnReceiveAsync(int arg)
{
   return Task.FromResult(arg.ToString(CultureInfo.InvariantCulture));
}
```

### Micro Service B (Acts like RPC Client)
```csharp
var rpcServerService = serviceProvider.GetRequiredService<IRpcClientService<string>>();
var observable = await rpcClientService.SendRequestAsync("Primary", "rpc_request", 41);
observable.Subscribe(response => Console.WriteLine(response));
```

**Results:**  
When the Micro Service B pushes the message, the RPC server will apply a "ToString()" operation on the received _int_ value and response to the client with the _string_ representation. A new line will be written in the Console of Micro Service B with the content as "41".
