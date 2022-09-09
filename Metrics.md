Anikultura supports Prometheus and InfluxDB metrics.

## Grafana Cloud Agent

Send metrics via the agent.

```bash
PROMETHEUS_PUSH_URL=http://localhost:9090/api/v1/write PROMETHEUS_TARGET_URL=localhost ./agent-linux-amd64 -config.file=agent-config.yml -config.expand-env
```