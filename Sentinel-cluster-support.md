## Prerequisite

* [[Connection Pool]]

## API Idea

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