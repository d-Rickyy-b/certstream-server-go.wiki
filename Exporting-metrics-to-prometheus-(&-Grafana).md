When configured, you can connect a prometheus database to your certstream-server-go instance to gather logs about the operation of the tool.
The relevant part of the configuration file (config.yml) looks like this:

```yaml
prometheus:
  enabled: true
  listen_addr: "127.0.0.1"
  listen_port: 8080
  metrics_url: "/metrics"
```

