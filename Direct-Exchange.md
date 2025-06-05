## Exchange Explanation 

Direct exchanges route to one or more bound queues, streams or exchanges using an exact equivalence of a binding's routing key.  
For example, a binding (routing) key of "abc" will match "abc" and "abc" only.

## Code Example
### Micro Service A (Acts like consumer)
```csharp
var messageClientService = serviceProvider.GetRequiredService<IMessageClientBaseService>();
var exchangeConfiguration = new DirectExchangeConfiguration("DirectQueue", "AnExchange", "SomeRouting");
var messageObservable = await messageClientService.ListenAsync<string>("Primary", exchangeConfiguration);
messageObservable.Subscribe(message => Console.WriteLine(message));
```
### Micro Service B (Acts like producer)
```csharp
var messageClientService = serviceProvider.GetRequiredService<IMessageClientBaseService>();
var exchangeConfiguration = new DirectExchangeConfiguration("DirectQueue", "AnExchange", "SomeRouting");
await messageClientService.PushAsync("Primary", "A message to be sent", exchangeConfiguration);
```


**Results:**  
When the Micro Service B pushes the message, a new line will be written in the Console of Micro Service A with the content as "A message to be sent"
