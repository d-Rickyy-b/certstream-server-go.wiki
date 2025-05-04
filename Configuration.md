Learn how to configure your instance of certstream-server-go.

## Webserver

Available config:

| yaml key | type | Description | Example |
|-|-|-|-|
| `listen_addr` | string | Address for the websocket server to listen on | `0.0.0.0` |
| `listen_port` | int | Port for the websocket server to listen on | `80` |
| `cert_path` | string | Path to TLS certificate to serve https | `/path/to/cert.crt`|
| `cert_key_path` | string | Path to TLS certificate key to serve https | `/path/to/cert.key`|
| `real_ip` | bool | Port for the websocket server to listen on. Only use behind reverse proxy! | `true` |
| `whitelist` | []string | Whitelist of IPs and CIDR ranges | `1.2.3.4`, `127.0.0.0/8` |
| `full_url` | string | Websocket endpoint for certificates with all details | `/full-stream` |
| `lite_url` | string | Websocket endpoint for certificates with all reduced details (no `as_der` and `chain` fields) | `/` |
| `domains_only_url` | string | Websocket endpoint for domains of the processed certificates only | `/domains-only`|

## Prometheus

| yaml key | type | Description | Example |
|-|-|-|-|
| `enabled` | bool | Should prometheus metrics be exported? | `true` |
| `listen_addr` | string | Address for the websocket server to listen on | `0.0.0.0` |
| `listen_port` | int | Port for the websocket server to listen on | `80` |
| `cert_path` | string | Path to TLS certificate to serve https | `/path/to/cert.crt`|
| `cert_key_path` | string | Path to TLS certificate key to serve https | `/path/to/cert.key`|
| `real_ip` | bool | Port for the websocket server to listen on. Only use behind reverse proxy! | `true` |
| `whitelist` | []string | Whitelist of IPs and CIDR ranges | `1.2.3.4`, `127.0.0.0/8` |
| `metrics_url` | string | The URL at which the metrics are available | `/metrics` |
| `expose_system_metrics` | bool | Should [Go system metrics](https://github.com/VictoriaMetrics/metrics/blob/2ec14979a8f5e9665b7490fe580d3c49d831b4eb/metrics.go#L65-L66) be exposed as well? | `false` |

## General

| yaml key | type | Description | Example |
|-|-|-|-|
| `additional_logs` | []object | List of additional CT logs to monitor | See sample config |
| `buffer_sizes` | object | Configuration to overwrite internally used buffer sizes | See sample config |
| `drop_old_logs` | bool | Drop old logs, no longer advertised via the Google v3 loglist | `true` |

Check out the [sample configuration](https://github.com/d-Rickyy-b/certstream-server-go/blob/master/config.sample.yaml).