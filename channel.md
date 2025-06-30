# 📨 Channel Leasing

This document explains the **channel leasing mechanism** introduced in `IRabbitMqConnectionProvider` to handle RabbitMQ channel pooling in a more robust and maintainable way.

---

## ✅ Overview

Rather than explicitly acquiring and releasing channels using `GetChannelAsync()` and `ReleaseChannel()`/`ReleaseChannelAsync()`, the new approach uses a **RAII-style lease object**—`ChannelLease`—that ensures proper disposal of channels even in the presence of exceptions or early returns.

The typical usage pattern is now:

```csharp
await using var lease = await LeaseChannelAsync(ct);

var channel = lease.Channel;

// Use the channel here...
```

When the `lease` goes out of scope, the channel is automatically:

* **Returned to the pool** if still open
* **Disposed** if closed or faulted

---

## 🧱 Components

### `ChannelLease`

```csharp
public readonly record struct ChannelLease(IChannel Channel, ICanReleaseChannel Owner)
    : IAsyncDisposable, IDisposable
```

* A lightweight struct used to **manage channel lifecycle**
* Implements both `IDisposable` and `IAsyncDisposable`
* Automatically returns the `Channel` to the pool when disposed

### `ICanReleaseChannel`

```csharp
internal interface ICanReleaseChannel
{
    void ReleaseChannel(IChannel channel);
    Task ReleaseChannelAsync(IChannel channel);
}
```

* Interface implemented by any object that manages a channel pool
* Provides both sync and async mechanisms for returning a channel

### `RabbitMqConnectionProvider: ICanReleaseChannel`

Implements `LeaseChannelAsync` and returns a `ChannelLease` instance:

```csharp
public async ValueTask<ChannelLease> LeaseChannelAsync(CancellationToken cancellationToken = default)
    => new(await GetChannelAsync(cancellationToken), this);
```

Explicitly implements `ICanReleaseChannel` methods:

```csharp
void ICanReleaseChannel.ReleaseChannel(IChannel channel) { ... }
Task ICanReleaseChannel.ReleaseChannelAsync(IChannel channel) { ... }
```

---

## 💡 Benefits

* **Automatic cleanup**: Consumers no longer need to remember to release channels.
* **Reduced errors**: Prevents leaks from forgotten `ReleaseChannel()` calls.
* **Encourages safe usage**: Promotes use of `await using`, similar to `SemaphoreSlim`, `DbContext`, etc.
* **Decouples pooling logic**: `ChannelLease` delegates cleanup responsibility to the pool owner via `ICanReleaseChannel`.

---

## 🧪 Best Practices

### 👍 Do:

```csharp
await using var lease = await LeaseChannelAsync(ct);
var channel = lease.Channel;

// Use the channel here
```

### 🚫 Don’t:

* Call `ReleaseChannel()` manually
* Cache or store `ChannelLease` outside the scope of its intended use

---

## 🧼 Clean-up Behavior

| Condition         | What happens?           |
| ----------------- | ----------------------- |
| Channel is open   | Enqueued back into pool |
| Channel is closed | Disposed                |
| Channel is null   | Ignored (no-op)         |

---

## 🛠️ Internals Summary

* `ChannelLease.Dispose()` → `ReleaseChannel()`
* `ChannelLease.DisposeAsync()` → `ReleaseChannelAsync()`
* Release is delegated to the `owner` (the `RabbitMqConnectionProvider`)
* `MessageClientBaseService` no longer accesses `currentChannel.Value` inside its `Release*` methods—this removes tight coupling to internal async-local context.

