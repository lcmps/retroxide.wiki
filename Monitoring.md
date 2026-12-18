Set `RETROXIDE_METRICS_TOKEN` (at least 16 characters) to serve Prometheus metrics at `/metrics`. Without it, the path serves nothing.

```yaml
scrape_configs:
  - job_name: retroxide
    authorization:
      credentials: <token>
    static_configs:
      - targets: ["retroxide.local:3000"]
```

Metrics cover uploads, downloads, metadata fetches, HTTP responses, ROM and user counts, stored bytes, jobs, free space and Go runtime figures. Database figures are cached for 30 seconds.

| Metric | Meaning |
|---|---|
| `retroxide_storage_volume_online{volume}` | whether a storage is online |
| `retroxide_storage_bytes{volume,kind}` | what fills each storage |
| `retroxide_dat_files{source}` | active DATs |
| `retroxide_rom_files_by_dat_status{status}` | files by verification result |
| `retroxide_compressions_queued`, `retroxide_compressions_failed` | disc compressions |
| `retroxide_webhook_deliveries_pending`, `retroxide_webhook_deliveries_failed` | notifications |
| `retroxide_webhook_deliveries_total{format,result}` | delivery attempts |

## Logs

Successful requests for images and web-app files are logged at debug level, others at info. Audit events also appear in the log as `"event":"audit"`.

`GET /health` reports whether the server is up.
