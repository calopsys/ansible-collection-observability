# Alloy Role

This Ansible role installs and configures Grafana Alloy telemetry collector on Debian systems.

## Usage

### Basic Installation

```yaml
- name: "Deploy Grafana Alloy."
  hosts: all
  become: true
  tasks:
    - name: "Install Alloy"
      ansible.builtin.import_role:
        name: calopsys.observability.alloy
      vars:
        calopsys_alloy_config_template: "minimal.j2"
        calopsys_alloy_prometheus_endpoint_url: "http://mimir:9009/api/v1/push"
        calopsys_alloy_loki_endpoint_url: "http://loki:3100/loki/api/v1/push"
```

### Customization

Change the service user and group:

```yaml
calopsys_alloy_user: "telemetry"
calopsys_alloy_group: "telemetry"
```

## Variables

See `REFERENCE.md` for complete variable documentation.

## Testing

Run molecule tests:
```bash
make molecule role=alloy
```
