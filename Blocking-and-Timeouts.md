## Blocking commands

Since several Redis commands work differently, such as blocking commands, we need a special care for them when implementing acquire/release semantics.

An excerpt from the official Redis docs([`XREADGROUP`](https://redis.io/commands/xreadgroup/), [`BLPOP`](https://redis.io/commands/blpop/)) shows that blocking commands may return an empty result depending the command option.

```
WHILE true
    entries = XREADGROUP GROUP $GroupName $ConsumerName BLOCK 2000 COUNT 10 STREAMS mystream >
    if entries == nil
        puts "Timeout... try again"
        CONTINUE
    end

    FOREACH entries AS stream_entries
        FOREACH stream_entries as message
            process_message(message.id,message.fields)

            # ACK the message as processed
            XACK mystream $GroupName message.id
        END
    END
END
```
This command-level timeout should be added to the response timeout.

> **Note**
> We should also take care of the unit difference of timeouts by commands (e.g., XREADGROUP → milliseconds in integer, BLPOP → seconds in double floating point number).

## Streaming commands

(TODO)

`SUBSCRIBE` in RESP2 changes the connection "state" so that it can no longer issue commands other than a few limited ones like `UNSUBSCRIBE`, `PING`, `RESET`, etc.

In this project, we are going to support only RESP3.

## Timeouts

### Reference: [aiohttp](https://docs.aiohttp.org/en/stable/client_reference.html#aiohttp.ClientTimeout)

```python
class aiohttp.ClientTimeout(
    *,
    total=None,
    connect=None,
    sock_connect=None,
    sock_read=None,
)
```

We need to distinguish the timeout sources like aiohttp.

### Timeout exception hierarchy

* `redis.ClientError`
  - `redis.ClientConnectionError`
    - `redis.ClientConnectionTimeout`
      - `redis.ClientConnectionPoolTimeout`
      - `redis.ClientSocketConnectionTimeout`
    - ...
  - ...
* `redis.ServerError`
  - `redis.ServerReadTimeout`
  - ...