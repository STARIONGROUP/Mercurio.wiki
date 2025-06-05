## Exchange Explanation 

Fanout exchanges route a copy of every message published to them to every queue, stream or exchange bound to it. The message's routing key is competely ignored.

## Code Example
### Micro Service A (Acts like consumer)
```csharp
var messageClientService = serviceProvider.GetRequiredService<IMessageClientBaseService>();
var exchangeConfiguration = new FanoutExchangeConfiguration("Fanout", "RoutingKey");
var messageObservable = await messageClientService.ListenAsync<string>("Primary", exchangeConfiguration);
messageObservable.Subscribe(message => Console.WriteLine(message));
```
### Micro Service B (Acts like producer and consumer)
```csharp
var messageClientService = serviceProvider.GetRequiredService<IMessageClientBaseService>();
var exchangeConfiguration = new FanoutExchangeConfiguration("Fanout", "RoutingKey");
var messageObservable = await messageClientService.ListenAsync<string>("Primary", exchangeConfiguration);
messageObservable.Subscribe(message => Console.WriteLine(message));
await messageClientService.PushAsync("Primary", "A message to be sent", exchangeConfiguration);
```


**Results:**  
When the Micro Service B pushes the message, a new line will be written in the Console of Micro Service A and of Micro Service B with the content as "A message to be sent"
