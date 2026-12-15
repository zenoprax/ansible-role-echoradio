# EchoRadio Ansible role

[![Test](https://github.com/zenoprax/ansible-role-echoradio/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/zenoprax/ansible-role-echoradio/actions/workflows/test.yml)

Installs and runs EchoRadio as a rootless Podman service using Quadlets.
The role creates the service account and subordinate ID ranges, keeps the Podman store and application data in the account home, opens the web port with nftables, pulls the container image, and seeds or reconciles the stream catalogue.

## Requirements

- Ubuntu 24.04 or 26.04 with root access through `become`.
- The `podman-ubuntu` repository supplies Podman 5 or newer for per-user Quadlet units.
- A compatible EchoRadio image for the host architecture.
- Ansible facts gathered on the target host.

## Role variables

The most important inputs are:

- `echoradio_image`: container image reference, defaulting to `ghcr.io/zenoprax/echoradio:latest`.
- `echoradio_station_catalogue` and `echoradio_timezone_catalogue`: station and timezone definitions.
- `echoradio_streams`: explicit station and timezone pairs selected for the host.
- `echoradio_reconcile`: when false, seed an empty data directory once; when true, make `echoradio_streams` authoritative and prune unselected streams.
- `echoradio_enable_admin`, `echoradio_admin_password_hash`, `echoradio_icecast_admin_password`, `echoradio_icecast_source_password`: application login settings, usually supplied from secrets.
- `echoradio_uid`, `echoradio_gid`, `echoradio_state_dir`, `echoradio_data_dir`: account and storage paths.
- `echoradio_web_port`, `echoradio_publish_icecast`, `echoradio_icecast_port`, `echoradio_public_base_url`, `echoradio_secret_key`: network and application settings.

A station entry needs `name`, `url`, `source_timezone`, `recording_mode`, and `bitrate`.
Optional station fields are `description`, `artwork_url`, `guide_service`, `backup_track`, and `enabled`.
Each stream entry needs `station` and `timezone`, and exactly one stream per station must set `record: true` to own the shared recording.

Supply the catalogue and stream variables through group variables, host variables, play variables, or direct role variables.

## Example playbook

```yaml
- name: Deploy EchoRadio
  hosts: echoradio
  become: false
  gather_facts: true
  roles:
    - role: echoradio
```

Install the role from its repository before running the playbook:

```sh
ansible-galaxy role install --roles-path roles \
  git+https://github.com/zenoprax/ansible-role-echoradio.git
```

## Testing

The role's Molecule scenario boots an Ubuntu 24.04 QEMU guest, applies the role, and checks the service, firewall, seeded metadata, and idempotence.
Run it from the repository root with Molecule and Ansible installed:

```sh
molecule test -s default
```

The test needs KVM for reasonable speed, though it falls back to TCG without `/dev/kvm`.
GitHub Actions runs the same scenario and prefers KVM when available, falling back to TCG on standard runners.
See `molecule/default/README.md` for prerequisites, overrides, and debugging commands.
