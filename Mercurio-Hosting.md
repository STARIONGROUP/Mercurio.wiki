Mercurio.Hosting provides .NET _BackgroundService_ wrappers around core Mercurio services. It handles background message dispatching, listener auto-recovery on errors, distributed tracing via _ActivitySource_, and _IHealthCheck_ integration.

This page assumes that the [[Dependency Injection|Dependency-Injection]] setup is already in place.

## MessagingBackgroundService

_MessagingBackgroundService_ is an abstract class that extends _BackgroundService_ and implements _IMessagingBackgroundService_ and _IHealthCheck_. Override _InitializeAsync_ to set the _ConnectionName_ and register message listeners. Messages enqueued via _PushMessage_ / _PushMessages_ are dispatched asynchronously in the background loop.

Listeners registered with _RegisterListener_ or _RegisterAsyncListener_ benefit from automatic error recovery: on failure, the subscription is disposed and re-created.

### Code Example

```csharp
public class OrderEventService : MessagingBackgroundService
{
    public OrderEventService(IServiceProvider serviceProvider, ILogger<OrderEventService> logger, IConfiguration configuration) 
        : base(serviceProvider, logger, configuration)
    {
    }

    protected override async Task InitializeAsync()
    {
        this.ConnectionName = "Primary";

        await this.RegisterAsyncListener(
            () => this.MessageClientService.ListenAsync<string>(
                this.ConnectionName, new FanoutExchangeConfiguration("OrderEvents")),
            onReceive: async message =>
            {
                using var scope = this.ServiceProvider.CreateScope();
                var orderProcessor = scope.ServiceProvider.GetRequiredService<IOrderProcessorService>();
                await orderProcessor.ProcessAsync(message);
            },
            onError: ex => this.Logger.LogError(ex, "Listener error"));
    }
}
```

Since the listener callback runs on a separate thread from the background service loop, creating a new _IServiceProvider_ scope ensures that scoped dependencies (e.g. database contexts) are properly isolated.

To push a message from another part of your application, resolve the service and call _PushMessage_:

```csharp
var orderService = serviceProvider.GetRequiredService<OrderEventService>();
orderService.PushMessage("NewOrder-123", new FanoutExchangeConfiguration("OrderEvents"));
```

## RpcServerBackgroundService

_RpcServerBackgroundService_ extends _MessagingBackgroundService_ and provides access to _IRpcServerService_ for handling RPC requests. RPC subscriptions added to the _RpcSubscriptions_ list are disposed automatically when the service stops.

### Code Example

```csharp
public class ValidationRpcService : RpcServerBackgroundService
{
    public ValidationRpcService(IServiceProvider serviceProvider, ILogger<ValidationRpcService> logger, IConfiguration configuration) 
        : base(serviceProvider, logger, configuration)
    {
    }

    protected override async Task InitializeAsync()
    {
        this.ConnectionName = "Primary";

        this.RpcSubscriptions.Add(
            await this.RpcServerService.ListenForRequestAsync<int, bool>(
                this.ConnectionName, "validation_queue", ValidateAsync));
    }

    private static Task<bool> ValidateAsync(int value)
    {
        return Task.FromResult(value > 0);
    }
}
```

## Registration

Register your custom background services as hosted services alongside the required Mercurio services:

```csharp
serviceCollection.AddRabbitMqConnectionProvider()
    .WithRabbitMqConnectionFactory("Primary", _ => new ConnectionFactory { HostName = "localhost", Port = 5672 })
    .WithDefaultJsonMessageSerializer();

serviceCollection.AddScoped<IMessageClientService, MessageClientService>();
serviceCollection.AddScoped<IRpcServerService, RpcServerService>();

serviceCollection.AddHostedService<OrderEventService>();
serviceCollection.AddHostedService<ValidationRpcService>();
```
