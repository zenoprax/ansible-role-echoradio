# EchoRadio Molecule scenario

This scenario boots a disposable Ubuntu 24.04 LTS minimal cloud image with QEMU and applies the `ansible-role-echoradio` role over SSH.
It is an End-to-End test simulating my real deployment on Oracle Cloud: the same Ubuntu release, a real kernel, real systemd, and real rootless Podman.

## Prerequisites

- `ansible-core` and Molecule installed on the controller.
- `qemu-system-x86_64`, `qemu-img`, `ssh-keygen`, `curl`, and GNU `sha256sum` on the host.
- A cloud-init seed tool: `cloud-localds` from `cloud-image-utils`, `genisoimage`, `xorriso`, or `mkisofs`.
- `/dev/kvm` is recommended. Without it the harness falls back to TCG, which is much slower.

On Arch Linux, install `qemu-full`, `cloud-image-utils` (or `cdrtools`), `openssh`, and `curl`.
On Debian or Ubuntu, install `qemu-system-x86`, `qemu-utils`, `cloud-image-utils`, and `openssh-client`.

## Run

```sh
molecule test -s default
```

Run it from the repository root.
The sequence is syntax, create, prepare, converge, idempotence, verify, and destroy.
Verify reboots the VM, then checks the service, the firewall rule, and the web endpoint again.

The pinned image is the Ubuntu 24.04 LTS (Noble Numbat) minimal cloud image from release 20261203.
It is downloaded once to `~/.cache/echoradio-molecule` and checked against the pinned SHA256 sum.
The overlay, cloud-init seed, SSH key, and serial log live in `~/.cache/echoradio-molecule/run`, the scenario's ephemeral directory.
The guest needs outbound network access for `apt`, including the `podman-ubuntu` repository, and the container image pull.
Because the minimal image ships no Podman, a passing run proves the DEB822 source and the suite install, not just the role around them.

## Overrides

| Variable                      | Default                       | Meaning                    |
| ----------------------------- | ----------------------------- | -------------------------- |
| `ECHORADIO_TEST_SSH_PORT`     | `2222`                        | Host port forwarded to SSH |
| `ECHORADIO_TEST_IMAGE_URL`    | pinned URL                    | Cloud image URL            |
| `ECHORADIO_TEST_IMAGE_SHA256` | pinned checksum               | Checksum for that image    |
| `ECHORADIO_TEST_IMAGE_CACHE`  | `~/.cache/echoradio-molecule` | Cached base image          |
| `ECHORADIO_TEST_CPUS`         | `2`                           | vCPUs                      |
| `ECHORADIO_TEST_MEMORY`       | `2048`                        | Memory in MiB              |
| `ECHORADIO_TEST_DISK`         | `20G`                         | Overlay virtual size       |
| `ECHORADIO_TEST_FIRMWARE`     | `bios`                        | `bios` or `uefi`           |
| `ECHORADIO_TEST_ACCEL`        | `auto`                        | `auto`, `kvm`, or `tcg`    |

For example:

```sh
ECHORADIO_TEST_SSH_PORT=2223 ECHORADIO_TEST_MEMORY=4096 molecule test -s default
```

## Debugging

`molecule test` destroys the VM on failure because the default destroy strategy is `always`.
To keep a VM while debugging, run the steps by hand from the repository root:

```sh
export MOLECULE_EPHEMERAL_DIRECTORY="${XDG_CACHE_HOME:-$HOME/.cache}/echoradio-molecule/run"
molecule create -s default
molecule prepare -s default
molecule converge -s default
molecule login -s default
```

Use the same ephemeral directory for every manual command, or `molecule destroy` looks in the default location and leaves the VM running.
The QEMU serial log is `qemu.log` in the scenario's ephemeral directory.
`molecule destroy -s default` stops the process and removes the overlay, seed, key, and log.

Ansible creates `ansible-tmp-*` directories with `mktemp` under `/tmp` inside the guest, so nothing is written to a home directory there.
Controller-side temporary files live under `~/.cache/ansible/tmp`.

## Scope

This scenario runs the amd64 image on the local host.
The ARM64 image is validated separately, not here.
GitHub Actions runs it on a standard runner, preferring KVM when usable and falling back to TCG otherwise.
Hosted runners expose no `/dev/kvm`, so expect TCG there and a much slower run than a local KVM host.
The workflow is `.github/workflows/test.yml` and sets `ECHORADIO_TEST_ACCEL=auto`.
