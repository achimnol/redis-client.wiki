We make different client objects that implements different connection management schemes.

redis-py wraps a connection or a connection pool with a high-level client class combined with a command mixin.
For instance, redis-py 5.0.1 has introduce a new API `Redis.from_pool()`, which should be the default.

This design itself sounds, but we need to cleanly separate the options passed to:
- The command mixin
- The connection pool
- The connection socket

There is no final form decided yet, but the connection pool API should be stable from the beginning.

**Example:**
```python
import redis

client = await redis.SentinelClient(
    connection_pool_opts={...},
    socket_opts={...},
    retry_policy=redis.RetryPolicy(...),
)

client = await redis.ClusterClient(
    connection_pool_opts={...},
    socket_opts={...},
    retry_policy=redis.RetryPolicy(...),
)
```