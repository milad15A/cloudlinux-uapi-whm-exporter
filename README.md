# cPanel Exporter

Prometheus exporter for WHM-wide cPanel account data. The application discovers accounts through WHM API 1, collects per-account resource data through UAPI, and optionally collects CloudLinux LVE data when the server supports CloudLinux.

The exporter serves metrics at `/metrics`, by default on port `9123`.

## Supported collection paths

The project keeps the two resource collection paths separate:

- **CloudLinux servers:** real-time LVE data is collected from `/usr/sbin/cloudlinux-top --json --max 0`.
- **Non-CloudLinux servers:** the existing UAPI/WHM collection remains available through the existing WHM API and UAPI clients.

CloudLinux-specific code is optional. If CloudLinux commands are unavailable, the exporter continues using the WHM/UAPI path.

## CloudLinux monitoring

### Real-time LVE usage and limits

For each account returned by `cloudlinux-top`, the exporter supports the following current LVE values when present:

- CPU usage and configured CPU limit
- Memory usage and configured memory limit
- I/O usage and configured I/O limit
- IOPS usage and configured IOPS limit
- Entry Processes (EP) usage and limit
- Process count (NPROC) usage and limit
- Account metadata including LVE ID, domain, and reseller

Usage-to-limit percentages are exported when both values are present and the limit is greater than zero. Missing or unsupported optional fields are omitted safely.

CloudLinux metric names include:

```text
cpanel_cloudlinux_account_info
cpanel_cloudlinux_cpu_limit_percent
cpanel_cloudlinux_memory_limit_bytes
cpanel_cloudlinux_io_limit_bytes_per_second
cpanel_cloudlinux_iops_limit
cpanel_cloudlinux_entry_process_limit
cpanel_cloudlinux_process_limit
cpanel_cloudlinux_cpu_usage_ratio_percent
cpanel_cloudlinux_memory_usage_ratio_percent
cpanel_cloudlinux_io_usage_ratio_percent
cpanel_cloudlinux_iops_usage_ratio_percent
cpanel_cloudlinux_entry_process_usage_ratio_percent
cpanel_cloudlinux_process_usage_ratio_percent
```

The existing account usage metrics remain available, including CPU, memory, I/O, IOPS, entry processes, and process count.

### CloudLinux MySQL fields

When `cloudlinux-top` provides MySQL-specific fields, the exporter reads the nested `mysql` values from the CPU and I/O sections. It supports:

```text
cpanel_cloudlinux_mysql_cpu_usage_percent
cpanel_cloudlinux_mysql_io_bytes_per_second
cpanel_cloudlinux_mysql_cpu_limit_percent
cpanel_cloudlinux_mysql_io_limit_bytes_per_second
cpanel_cloudlinux_mysql_cpu_usage_ratio_percent
cpanel_cloudlinux_mysql_io_usage_ratio_percent
```

These are CloudLinux Governor usage and limit fields. The current implementation does **not** expose MySQL database names, table names, indexes, or database schema metadata. Those fields must not be inferred from the CloudLinux output.

### LVE fault monitoring

Historical faults are collected independently of real-time `/metrics` collection. The primary command is:

```bash
/usr/sbin/cloudlinux-statistics --json --period=5m --limit=0 --show all
```

`--limit=0` requests all available account rows. If the primary command is unavailable or returns no usable account rows, the fallback is:

```bash
/usr/sbin/lveinfo --json --period=5m --limit=0 --show-all --display-username
```

The collector supports these fault fields:

```text
CPUf     -> cpu
VMemF    -> vmem
EPf      -> ep
PMemF    -> pmem
NprocF   -> nproc
IOf      -> io
IOPSf    -> iops
anyF     -> any
```

Fault values represent totals within the selected historical window, not lifetime counters. They are therefore exported as gauges:

```text
cpanel_cloudlinux_lve_faults{user="alice",fault_type="cpu"} 3
cpanel_cloudlinux_lve_faults{user="alice",fault_type="any"} 16
```

The `any` value is exported separately from the individual fault types. The historical period is not added as an account label.

Snapshot status metrics are exported without account labels:

```text
cpanel_cloudlinux_fault_last_success_timestamp_seconds
cpanel_cloudlinux_fault_last_attempt_timestamp_seconds
cpanel_cloudlinux_fault_last_attempt_success
```

If a historical collection fails, the last successful account fault snapshot is retained and the attempt status is set to `0`.

## Configuration

The historical collector has these environment variables:

```text
CLOUDLINUX_FAULT_PERIOD
CLOUDLINUX_FAULT_REFRESH_SECONDS
```

Defaults:

```text
CLOUDLINUX_FAULT_PERIOD=5m
CLOUDLINUX_FAULT_REFRESH_SECONDS=60
```

Supported period formats are CloudLinux-style values such as `5m`, `4h`, `2d`, `today`, and `yesterday`. The historical collector runs in a background thread; `/metrics` reads its cached snapshot and does not execute historical commands.

Domain-level monitoring, network metrics, and additional MySQL Governor data sources are not enabled by the current implementation.

## Installation

Python 3.8 or newer is recommended. On cPanel/WHM servers, use the Python interpreter available on the system or an approved cPanel/CloudLinux Python installation.

```bash
sudo mkdir -p /opt/cpanel-exporter
cd /opt/cpanel-exporter

# Copy the project files here, including requirements.txt.
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The current [requirements.txt](requirements.txt) contains Flask.

Run the exporter manually for an initial test:

```bash
cd /opt/cpanel-exporter
source .venv/bin/activate
python cpanel-exporter.py --port 9123
```

Check the endpoint locally:

```bash
curl http://127.0.0.1:9123/metrics
```

The exporter requires the appropriate local WHM/UAPI commands and, for CloudLinux metrics, the CloudLinux command-line tools and permissions to execute them.

## systemd service

Create `/etc/systemd/system/cpanel-exporter.service`:

```ini
[Unit]
Description=cPanel Prometheus Exporter
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/cpanel-exporter
Environment=CLOUDLINUX_FAULT_PERIOD=5m
Environment=CLOUDLINUX_FAULT_REFRESH_SECONDS=60
ExecStart=/opt/cpanel-exporter/.venv/bin/python /opt/cpanel-exporter/cpanel-exporter.py --port 9123
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Load and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cpanel-exporter
```

Manage and inspect it with:

```bash
sudo systemctl status cpanel-exporter
sudo systemctl restart cpanel-exporter
sudo systemctl stop cpanel-exporter
sudo systemctl disable cpanel-exporter
sudo journalctl -u cpanel-exporter -f
```

## Prometheus configuration

Add the exporter as a target:

```yaml
scrape_configs:
  - job_name: cpanel
    static_configs:
      - targets: ['your-cpanel-hostname:9123']
```

The standard Prometheus `node_exporter`, if installed, is a separate application and can continue running on its own port.

## Testing

Run the test suite from the project directory:

```bash
python -m unittest discover -s tests -v
python -m compileall -q .
```

Mock CloudLinux responses are provided in `mocks/cloudlinux_top.json`, `mocks/cloudlinux_statistics.json`, and `mocks/lveinfo_faults.json`.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
