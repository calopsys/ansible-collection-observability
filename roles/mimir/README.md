# Mimir Role

This Ansible role installs and configures Grafana Mimir metrics backend on Debian systems.

## Usage

### Basic Installation

```yaml
- name: "Deploy Grafana Mimir."
  hosts: all
  become: true
  tasks:
    - name: "Install Mimir"
      ansible.builtin.import_role:
        name: calopsys.observability.mimir
      vars:
        calopsys_mimir_config_template: "standalone_s3.yml.j2"
        calopsys_mimir_env_template: "standalone_s3.env.j2"
        calopsys_mimir_standalone_s3_endpoint: "s3.example.com"
        calopsys_mimir_standalone_s3_accesskey: "{{ vault_mimir_s3_accesskey }}"
        calopsys_mimir_standalone_s3_secretkey: "{{ vault_mimir_s3_secretkey }}"
        calopsys_mimir_standalone_s3_bucket: "mimir"
        calopsys_mimir_standalone_tenant_name: "main"
        calopsys_mimir_standalone_retention_period: "12w"
        calopsys_mimir_standalone_s3_region: "eu-west-1"
```

### Customization

Change the log level:

```yaml
calopsys_mimir_standalone_log_level: "info"
```

## Variables

See `REFERENCE.md` for complete variable documentation.

## Testing

Run molecule tests:
```bash
make molecule role=mimir
```
