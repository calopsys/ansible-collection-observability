# Loki Role

This Ansible role installs and configures Grafana Loki log aggregation system on Debian systems.

## Usage

### Basic Installation

```yaml
- name: "Deploy Grafana Loki."
  hosts: all
  become: true
  tasks:
    - name: "Install Loki"
      ansible.builtin.import_role:
        name: calopsys.observability.loki
      vars:
        calopsys_loki_config_template: "standalone_s3.yml.j2"
        calopsys_loki_env_template: "standalone_s3.env.j2"
        calopsys_loki_standalone_s3_endpoint: "s3.example.com"
        calopsys_loki_standalone_s3_accesskey: "{{ vault_loki_s3_accesskey }}"
        calopsys_loki_standalone_s3_secretkey: "{{ vault_loki_s3_secretkey }}"
        calopsys_loki_standalone_s3_bucket: "loki"
        calopsys_loki_standalone_retention_period: "365d"
```

### Customization

Change the log level:

```yaml
calopsys_loki_standalone_log_level: "info"
```

## Variables

See `REFERENCE.md` for complete variable documentation.

## Testing

Run molecule tests:
```bash
make molecule role=loki
```
