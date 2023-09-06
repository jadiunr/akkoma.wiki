fuckin' annoying

## Grafana Agent

- Installation: see https://grafana.com/docs/grafana-cloud/monitor-infrastructure/integrations/get-started/
- Below is a configuration of Grafana Agent (furthermore, it's also my environment)

```yaml
integrations:
  prometheus_remote_write:
  - basic_auth:
      password: << REDACTED >>
      username: << REDACTED >>
    url: << REDACTED >>
  agent:
    enabled: true
    relabel_configs:
    - action: replace
      source_labels:
      - agent_hostname
      target_label: instance
    - action: replace
      target_label: job
      replacement: "integrations/agent-check"
    metric_relabel_configs:
    - action: keep
      regex: (prometheus_target_.*|prometheus_sd_discovered_targets|agent_build.*|agent_wal_samples_appended_total|process_start_time_seconds)
      source_labels:
      - __name__
  # Add here any snippet that belongs to the `integrations` section.
  # For a correct indentation, paste snippets copied from Grafana Cloud at the beginning of the line.
  node_exporter:
    enabled: true
    # disable unused collectors
    disable_collectors:
      - ipvs #high cardinality on kubelet
      - btrfs
      - infiniband
      - xfs
      - zfs
    # exclude dynamic interfaces
    netclass_ignored_devices: "^(veth.*|cali.*|[a-f0-9]{15})$"
    netdev_device_exclude: "^(veth.*|cali.*|[a-f0-9]{15})$"
    # disable tmpfs
    filesystem_fs_types_exclude: "^(autofs|binfmt_misc|bpf|cgroup2?|configfs|debugfs|devpts|devtmpfs|tmpfs|fusectl|hugetlbfs|iso9660|mqueue|nsfs|overlay|proc|procfs|pstore|rpc_pipefs|securityfs|selinuxfs|squashfs|sysfs|tracefs)$"
    # drop extensive scrape statistics
    metric_relabel_configs:
    - action: drop
      regex: node_scrape_collector_.+
      source_labels: [__name__]
    relabel_configs:
    - replacement: << put hostname >>
      target_label: instance
  postgres_exporter:
    enabled: true
    instance: << put hostname >> # must match instance used in logs
    data_source_names:
      - 'postgresql://akkoma:akkoma@127.0.0.1:5432/akkoma?sslmode=disable' # replace with your connection string
logs:
  configs:
  - clients:
    - basic_auth:
        password: << REDACTED >>
        username: << REDACTED >>
      url: << REDACTED >>
    name: integrations
    positions:
      filename: /tmp/positions.yaml
    scrape_configs:
      # Add here any snippet that belongs to the `logs.configs.scrape_configs` section.
      # For a correct indentation, paste snippets copied from Grafana Cloud at the beginning of the line.
    - job_name: integrations/node_exporter_journal_scrape
      journal:
        max_age: 24h
        labels:
          instance: << put hostname >>
          job: integrations/node_exporter
      relabel_configs:
      - source_labels: ['__journal__systemd_unit']
        target_label: 'unit'
      - source_labels: ['__journal__boot_id']
        target_label: 'boot_id'
      - source_labels: ['__journal__transport']
        target_label: 'transport'
      - source_labels: ['__journal_priority_keyword']
        target_label: 'level'
    - job_name: integrations/node_exporter_direct_scrape
      static_configs:
      - targets:
        - localhost
        labels:
          instance: << put hostname >>
          __path__: /var/log/{syslog,messages,*.log}
          job: integrations/node_exporter
    - job_name: integrations/postgres_exporter
      static_configs:
      - targets:
        - localhost
        labels:
          instance: << put hostname >>
          __path__: /home/jadiunr/akkoma/pgdata/log/postgresql-*.log
          job: integrations/postgres_exporter
metrics:
  configs:
  - name: integrations
    remote_write:
    - basic_auth:
        password: << REDACTED >>
        username: << REDACTED >>
      url: << REDACTED >>
    scrape_configs:
      # Add here any snippet that belongs to the `metrics.configs.scrape_configs` section.
      # For a correct indentation, paste snippets copied from Grafana Cloud at the beginning of the line.
    - job_name: akkoma
      metrics_path: /api/v1/akkoma/metrics
      basic_auth:
        username: << REDACTED >>
        password: << REDACTED >>
      static_configs:
      - targets:
        - localhost:4000
        labels:
          instance: << put hostname >>
    - job_name: integrations/caddy
      relabel_configs:
      - replacement: << put hostname >>
        target_label: instance
      static_configs:
      - targets: [ 'localhost:2019' ]

  global:
    scrape_interval: 60s
  wal_directory: /tmp/grafana-agent-wal
```

## Monitoring preparation: Caddy

- Put this global config

```
{
  servers {
    metrics
  }
  admin :2019
}

akkoma-example.com {
...
```

## Monitoring preparation: PostgreSQL

- Must use this options `logging_collector=on` , `log_file_mode=0640`
    - https://github.com/jadiunr/akkoma/blob/a5ee77d6b4a562dab2b10b761e1c0452fd2cc0a1/docker-compose.override.yml#L18
- And operate like the following scumbag shitbags.

```shell
sudo usermod -aG jadiunr grafana-agent
chmod 750 /home/jadiunr
chmod 750 /home/jadiunr/akkoma
chmod 750 /home/jadiunr/akkoma/pgdata
chmod 750 /home/jadiunr/akkoma/pgdata/log
```

## Grafana Cloud

- See https://grafana.com/docs/grafana-cloud/monitor-infrastructure/integrations/install-and-manage-integrations/
- The following components should be selected
    - Linux Server (done)
    - PostgreSQL
    - Caddy
