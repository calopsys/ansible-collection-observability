# Grafana Role

This Ansible role installs and configures Grafana on Debian systems.

## Usage

### Basic Installation

```yaml
- name: "Deploy Grafana."
  hosts: all
  become: true
  tasks:
    - name: "Install Grafana"
      ansible.builtin.import_role:
        name: calopsys.observability.grafana
      vars:
        calopsys_grafana_config_template: "path/to/grafana.ini.j2"
```

### Customization

Change the configuration directory:

```yaml
calopsys_grafana_config_dir: "/opt/grafana/etc"
```

## Variables

See `REFERENCE.md` for complete variable documentation.

## Testing

Run molecule tests:
```bash
make molecule role=grafana
```
