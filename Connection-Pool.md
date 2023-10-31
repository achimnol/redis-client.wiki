Connection pools keeps a set of connections that can be reused over time.

## Reference Study

### redis-py

redis-py wraps a connection or a connection pool with a high-level client class combined with a command mixin.

- To use a single connection: `Redis(host=..., port=...)`
- To use (implicit) connection pool: `Redis.from_url()`
- To use (explicit) connection pool: redis-py 5.0.1 has introduced a new API `Redis.from_pool()`, which should be the default.
  - The default connection pool implementation is not a pool actually (with `max_connections=2147483647`)...
  - A separate `BlockingConnectionPool` has many bugs, particularly for the asyncio usecase.

### Lettuce (Java)

```java
RedisClient client = RedisClient.create("redis://localhost");
StatefulRedisConnection<String, String> connection = client.connect();
RedisStringCommands sync = connection.sync();
String value = sync.get("key");

StatefulRedisConnection<String, String> connection = client.connect();
RedisStringAsyncCommands<String, String> async = connection.async();
RedisFuture<String> set = async.set("key", "value")
RedisFuture<String> get = async.get("key")
LettuceFutures.awaitAll(set, get) == true
set.get() == "OK"
get.get() == "value"
```

### redis-rs (Rust)

```rust
use redis::cluster::ClusterClient;
use redis::AsyncCommands;

async fn fetch_an_integer() -> String {
    let nodes = vec!["redis://127.0.0.1/"];
    let client = ClusterClient::new(nodes).unwrap();
    let mut connection = client.get_async_connection().await.unwrap();
    let _: () = connection.set("test", "test_data").await.unwrap();
    let rv: String = connection.get("test").await.unwrap();
    return rv;
}
```

### NRedisStack (C#)

```csharp
using NRedisStack;
using NRedisStack.RedisStackCommands;
using StackExchange.Redis;
//...
ConnectionMultiplexer redis = ConnectionMultiplexer.Connect("localhost");
IDatabase db = redis.GetDatabase();
```

## Our approach

The redis-py's design itself sounds, but we need to cleanly separate the options passed to:
- The command mixin
- The connection pool
- The connection socket

There is no final form decided yet, but the connection pool API should be stable from the beginning.
### Potential approaches

1. Make different client objects that implements different connection management schemes.
1. Use the redis-py way: `Client.from_pool()`, `Client.from_url()`, but with clearer semantics: pool vs. single connection.

### Initial connection setup

We will by default issue the [`HELLO`](https://redis.io/commands/hello/) command to ensure:

- RESP3 mode
- set the username/password credentials if configured
- client name (either auto-generated or explicitly configured)

and also run a user-defined callback to issue additional commands like `CLIENT NO-EVICT`, etc.

Any connection failures during this initial setup is regarded as a `redis.ClientConnectionError` so that the retry subsystem could recycle the connection.

## Proposed look of daily used APIs

```python
import redis

client = await redis.Client(
    connection_pool_opts={  # using TypedDict
        "max_wait": ...,
        ...,
    },
    socket_opts={  # using TypedDict
        "connect_timeout": ...,
        "keepalive_interval": ...,
        ...,
    },
    ssl_options={...},
    retry_policy=redis.RetryPolicy(  # (TODO) Backoff policys may differ by exception types.
        backoff=...,
        exceptions=[
            redis.ClientConnectionError,  # incl. ConnectionPoolTimeout, SocketTimeout
            redis.ServerBusyLoadingError,
            redis.ServerNoReplicaError,
            redis.ServerResposneTimeout,  # (TODO) In this case, we shouldn't apply backoff.
        ],
    ),
)

async with client:
    pipe = client.pipeline()
    pipe.execute("set", "myvar", "asdf")
    pipe.execute("push", "mylist", "zxcv")
    async for attempt in client.retry():
        async with attempt:
            await client.execute(pipe)

async with client:
    async for attempt in client.retry(redis.RetryPolicy(...)):  # locally overridable
        async with attempt:
            response = await client.execute_blocking("xread", ...)
```

### Some analogy

```python
import aiohttp

async with aiohttp.ClientSession() as client:
    async with client.get('http://python.org') as resp:
        assert resp.status == 200
        print(await resp.text())
```

### Helpers

For one-off firing of a single command or a pipeline, we could provide a shorthand API to wrap above multiple `async with` blocks and the `async for` block.