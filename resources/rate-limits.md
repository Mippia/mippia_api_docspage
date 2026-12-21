# Rate Limits

Every account can send up to **1,000 requests per minute**, on every plan (Free, Pay-as-you-go and Enterprise). The window slides: it counts the requests of the last 60 seconds.

A request over the limit gets `429 Too Many Requests`:

```json
{
  "detail": "Rate limit exceeded. Try again in 12 seconds.",
  "request_id": "..."
}
```

## Best Practices

- When you get `429`, wait for the number of seconds in `detail`, then retry
- Implement request queuing for high volumes
- Distribute requests evenly over time
- Use webhooks instead of polling

:::{note}
Enterprise customers can request custom rate limits. Contact [mippia@mippia.com](mailto:mippia@mippia.com).
:::
