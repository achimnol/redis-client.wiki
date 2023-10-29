## Difficulties

* How do we distinguish user-specified intended timeouts in blocking commands and server-side timeouts (e.g., due to overloads)?
* Depending on the exceptions, we may need to perform additional actions or skip backoffs when retrying:
  - `ServerResponseTimeout` (due to blocking command): skip backoff
  - Recycle the connection object in the connection pool (close the current one, add a new one, and grab the created one)
    - If possible, we should reuse the connection object and the underlying socket to reduce the kernel context switching overhead.

## API

The form of API is similar to [`tenacity.AsyncRetrying`](https://tenacity.readthedocs.io/en/latest/index.html#retrying-code-block), with some customization to control differences of actions after retries.

```python
class RetryPolicy:
    backoff: ...
    exceptions_to_apply_backoff: list[type[Exception]]
    exceptions_to_immediately_retry: list[type[Exception]]


# similar to tenacity
async for attempt in client.retry():
    async with attempt:
        await client.execute(...)
```