Mercurio provides couple of extension methods for the _IServiceCollection_ interface to ease the registration of required services.

* AddRabbitMqConnectionProvider: Registers the _IRabbitMqConnectionProvider_, need to resolve registered _ConnectionFactory_
* WithRabbitMqConnectionFactory: Provides possibility to register _ConnectionFactory_(s) via action, distinct by name
* WithRabbitMqConnectionFactoryAsync: Provides possibility to register _ConnectionFactory_(s) via async action, distinct by name
* WithDefaultJsonMessageSerializer: Registers the _JsonMessageSerializerService_ as _IMessageSerializerService_ and _IMessageDeserializerService_

### Code Example

The following example show how to use extension methods for the _IServiceCollection_. It registers the _IRabbitMqConnectionProvider_ with 2 differents _ConnnectionFactory_. It also register the default _JsonMessageSerializerService_ to be use for message (de)serialization.

```csharp
var serviceCollection = new ServiceCollection();

serviceCollection.AddRabbitMqConnectionProvider()
    .WithRabbitMqConnectionFactoryAsync("Primary", _ =>
    {
        var connectionFactory = new ConnectionFactory()
        {
            HostName = "localhost",
            Port =  5432
        };

        return Task.FromResult(connectionFactory);
    })
    .WithRabbitMqConnectionFactory("Secondary", _ =>
    {
        var connectionFactory = new ConnectionFactory()
        {
            HostName = "localhost",
            Port =  5433
        };

        return connectionFactory;
    })
    .WithDefaultJsonMessageSerializer();

var serviceProvider = serviceCollection.BuildServiceProvider();
var connectionProvider = serviceProvider.GetRequiredService<IRabbitMqConnectionProvider>();
var primaryConnection = await  connectionProvider.GetConnectionAsync("Primary");
```