We make different client objects that implements different connection management schemes.

`redis-py` wraps connection pools with a high-level client class combined with a command mixin.
This design itself sounds, but we need to cleanly separate the options passed to:
- The command mixin
- The connection pool
- The connection socket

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