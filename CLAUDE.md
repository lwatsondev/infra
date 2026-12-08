# CLAUDE.md

## What this is

A personal Ansible repository for the user's homelab: two Proxmox hypervisors (`ceres`, `luna`) and their
guests, workstations (`serenity`), a DigitalOcean VPS (`do-ams3-01`) and a couple of standalone hosts.
Hosts are reached over Tailscale (`*.hedgehog-skate.ts.net`) or internal DNS
(`*.internal.<site>.lwatson.dev`).

For anything on the `luna-minecraft` server, read `minecraft/CLAUDE.md` first.

## Commands

Dependencies use `uv` with the venv at `.venv`. `ansible.cfg` already sets the inventory, `roles_path` and
`vault_password_file = vault/pass.sh`, so plain `ansible` and `ansible-playbook` need no extra flags.

```sh
uv sync
ANSIBLE_HOST_KEY_CHECKING=False uv run ansible-playbook playbooks/main.yml
uv run ansible-playbook playbooks/main.yml --limit ceres_guests --tags "systemd-network" --check --diff
uv run ansible-vault encrypt_string 'value' --name '_vault_some_var'
uv run prek run --all-files
```

`prek` runs `yamllint --strict`, `ansible-lint`, `ruff` and `shellcheck`. There is no test suite, so
correctness is lint plus `--check`. `nova` being unreachable (exit code 4) from `playbooks/main.yml` is
pre-existing and expected.

## Architecture

- `inventory/inventory.yml` is one static inventory with layered groups (a host like `ceres-caddy` is in
  `vms`, `lxc`, `ceres_guests`, `guests`, `debian`, `borgmatic`, `docker` at once). `playbooks/main.yml`
  applies one role per play to a host pattern. `vms` and `lxc` carry virtualization-specific settings such
  as the guest interface name (`ens18` vs `eth0`).
- `inventory/{group,host}_vars/<name>/` hold up to three files:
  - `main.yml`: plain variables the roles consume.
  - `internal.yml`: `_`-prefixed helper variables referenced only by other var files.
  - `vault.yml`: `_`-prefixed, each value individually encrypted with `!vault |` inside plaintext YAML.
    Read and grep these directly, never `ansible-vault view`.
  - `vault.yml` and `internal.yml` define `_vault_x` and `_x`, and `main.yml` (same or broader scope) maps
    them to the real variable, e.g. `telegram_chat_id: "{{ _vault_telegram_chat_id }}"`.

### Role conventions

- Task `name:` is `"<role>:<subresource>:<action>"` and every task has `tags: ["<role>"]`. Handlers are
  `"<role>:<service>|<action>"`.
- Guard tasks with facts (`ansible_facts['os_family'] == 'Debian'`, `virtualization_type == 'lxc'`) rather
  than inventory group exclusion.
- Managed config templates start with `#`, `# {{ ansible_managed }}`, `#` (after any shebang, separated by a
  blank line).
- `notifications` installs `uv` on the target to run `*-notify.py` scripts via `apprise`. Those are the only
  files with `ruff` per-file-ignores. Delivery failures log and exit 0 (the heartbeat timeout is the alarm),
  unknown-event and usage errors exit 1.
- The `apt` role deploys a no-recommends conf repo-wide, so a plain package task is fine.
- LXC guests configured through `systemd-network` must use `eth0`, not `en*` names (they silently fail).
  Don't set `IPForward=` in drop-ins (deprecated and ignored).

## Operations

- PVE guests: `pct reboot` and `pct exec` for LXCs, `qm reboot` for VMs, never mixed up. After editing
  `cluster.fw` run `pve-firewall restart`.
- Hypervisors reboot via kexec: `kexec -l /boot/pve/vmlinuz --initrd=/boot/pve/initrd.img --reuse-cmdline &&
  systemctl kexec`. Full reboot only when an update truly needs it (e.g. microcode) and the user wants it
  now. A kexec still restarts every guest.
- `systemctl reload nftables`, never restart. Restarting `tailscaled` clobbers nftables, so chain
  `&& systemctl reload nftables`. Use `networkctl reconfigure`, not `renew`.
- Never restart or reconfigure a connectivity service over the path it provides. For hosts behind a
  jumphost, leave the jumphost until everything behind it is done. If breakage is unavoidable, go in
  through the hypervisor's public or `192.168.*` interface and drive the guest with `qm`/`pct` (e.g. `qm guest
  exec`).
- dnsmasq on both firewalls is not Ansible-managed. Edit over SSH and always `systemctl restart dnsmasq`
  (reload doesn't pick up config).
- SSH: always `-o StrictHostKeyChecking=no`, never add `ConnectTimeout`.
- Compose stacks: plain `docker compose down` and `up -d` from the project dir, never `-f` (it drops
  `compose.override.yaml`). Capture `docker compose ls` before a cutover and diff after.
- Quadlets: after the first start, read `State.Health.Status` and the failing streak, not just unit state
  and listeners. A string `HealthCmd` runs through `/bin/sh`, so on shell-less (distroless) images use the
  JSON array form with no `CMD` element, and confirm the parse with `podman create` then `podman inspect`
  (`Config.Healthcheck.Test`) before starting.
- Fleet package upgrades: baseline services and containers, hold protected packages, simulate, download
  only, then install detached on each remote (`systemd-run`) with timeouts only on the read-only watchers.
  Canary host first, and finish with a baseline diff and hold cleanup.

## Python conventions

- `from module import Name`, not `module.Name` at call sites or in annotations. Import submodules directly
  with an alias. Keep `import module` only when the bare name would shadow a builtin or read ambiguously
  (`sys.exit`, `subprocess.run`, `os.environ`).
- No single-character variable names, including loops and comprehensions. Caught exceptions are `exc`.
- f-strings everywhere, including logging.
- Leave import ordering to ruff.
- New source files carry the project's license header in the exact format of the existing files, with a
  blank line on each side separating it from a shebang and the code.
- Blank lines between logical sections in function bodies (setup, query, conditional, return).
