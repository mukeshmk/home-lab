# home-lab

Configuration for my Proxmox home lab.

## Layout

- `stacks/<vmid>/<project>/` – the Docker Compose projects that run today, one folder
  per Docker LXC (VMID). Exported automatically every week by
  [homelab-dr](https://github.com/mukeshmk/homelab-dr); do not edit by hand, changes
  are overwritten on the next export.
  - `compose.yaml` files are plain text.
  - `.env.sops` files are the projects' `.env` files, encrypted with
    [sops](https://github.com/getsops/sops) + [age](https://github.com/FiloSottile/age).
    Only the holder of the age private key can decrypt them.
- `.dr-state/` – host and project counts the exporter uses to detect a broken export.
- `_archived/` – hand-maintained compose files from before 2026-12 (Portainer era).
  Kept for reference only; they do not match what runs.
- `lxc/` – helper scripts for LXC containers.

## Restore a project

```sh
cp -r stacks/<vmid>/<project> /docker/stacks/<vmid>/
cd /docker/stacks/<vmid>/<project>
SOPS_AGE_KEY_FILE=/path/to/age-key.txt \
  sops -d --input-type dotenv --output-type dotenv .env.sops > .env
chmod 600 .env && rm .env.sops
docker compose up -d
```
