## Prerequisite

* [[Connection Pool]]

## Reference Study

### Lettuce

```java
RedisURI redisUri = RedisURI.create("redis://sentinelhost1:26379");
RedisClient client = new RedisClient(redisUri);

RedisSentinelAsyncConnection<String, String>  connection = client.connectSentinelAsync();

Map<String, String> map = connection.master("mymaster").get();
Example 2. Redis master discovery
RedisURI redisUri = RedisURI.Builder.sentinel("sentinelhost1", "mymaster").withSentinel("sentinelhost2").build();
RedisClient client = RedisClient.create(redisUri);

RedisConnection<String, String> connection = client.connect();
```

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