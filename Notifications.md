Administrators can have Retroxide report what it does, under **Notifications** on the Profile & settings page. Each webhook has a name, a format, an address and the events it wants. **Send test** tries it at once.

| Format | Address |
|---|---|
| **Discord** | a channel's webhook URL (Server Settings → Integrations → Webhooks) |
| **ntfy** | the topic's address, such as `https://ntfy.sh/my-topic`, and a token if it is protected |
| **Gotify** | the server's address and an application token |
| **JSON (signed)** | anything that takes a JSON `POST` |

Set `RETROXIDE_PUBLIC_URL` for messages to link to the ROM they are about.

## Events

| Event | When | On by default |
|---|---|---|
| `upload.identified` | an upload became a ROM | yes |
| `upload.duplicate` | an upload was already in the library | yes |
| `job.failed` | identifying or fetching metadata failed for good | yes |
| `rom.scrape_no_match` | a metadata fetch found nothing | no |
| `rom.bad_dump` | a file matched a known bad dump, or a disc only partly matched | yes |
| `disc.compressed` | a disc was compressed | yes |
| `disc.compression_failed` | a compression failed | yes |
| `storage.low_space` | free space fell below `RETROXIDE_LOW_SPACE_WARNING` | yes |
| `storage.volume_offline` | a storage went offline | yes |
| `storage.volume_online` | a storage came back | yes |
| `storage.drain_finished` | a storage was emptied | no |
| `auth.login_failed` | someone failed to sign in | no |

Low space is checked every 10 minutes and reported once, then again only after recovering past 110% of the limit or after a day still below it.

## Delivery

- Failed attempts are retried up to 8 times, with growing waits. After that you can retry by hand.
- Each webhook gets its events in order. Redirects count as failures.
- Recent deliveries are listed for 14 days.

Addresses and tokens are stored encrypted with a key made from `RETROXIDE_JWT_SECRET`. If that secret changes, webhooks are marked **Needs re-entering** and stop until you enter the address again.

## Checking a JSON webhook

The body is `{id, event, at, actor, target, details, title, text, link}`, with these headers:

| Header | Value |
|---|---|
| `X-Retroxide-Event` | the event |
| `X-Retroxide-Delivery` | an ID, the same for every attempt |
| `X-Retroxide-Timestamp` | Unix seconds |
| `X-Retroxide-Signature` | `sha256=<hex>` |

The signature is HMAC-SHA256 over the timestamp, a dot and the raw body, keyed with the signing secret. The secret is shown once, when you add the webhook or give it a new one.

```python
import hashlib, hmac, time

def verify(secret: str, headers, body: bytes) -> bool:
    timestamp = headers["X-Retroxide-Timestamp"]
    expected = "sha256=" + hmac.new(secret.encode(), timestamp.encode() + b"." + body, hashlib.sha256).hexdigest()
    fresh = abs(time.time() - int(timestamp)) < 300  # refuse replays
    return fresh and hmac.compare_digest(expected, headers["X-Retroxide-Signature"])
```
