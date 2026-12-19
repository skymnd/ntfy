# ntfy LXC
The `Update ntfy LXC` Gitea Actions workflow runs weekly on Sunday at 05:00
UTC and can also be started manually. It calls the shared Ansible workflow to
patch Debian/Ubuntu packages and run `sudo update` for the Proxmox community
script installation. ntfy is installed from the official `archive.ntfy.sh` APT
repository, so the package patching step also upgrades ntfy.
Configure the `DEPLOY_HOST` repository variable and the `SSH_PRIVATE_KEY` and
`DEPLOY_KNOWN_HOSTS` repository secrets. Set `SSH_PRIVATE_KEY_PASSPHRASE` too
if the key is encrypted. The LXC must accept SSH as `deploy`, with Python 3,
APT, and passwordless sudo available. The `deploy` account needs permission to
run `sudo update`.

## Traefik
Traefik routes `ntfy.<HOMELAB_DOMAIN>` to the LXC through
`traefik/dynamic/ntfy.yml`, using the `NTFY_IP` variable in Traefik's
`docker.env`. In `/etc/ntfy/server.yml` on the LXC, set:
```yaml
base-url: "https://ntfy.<HOMELAB_DOMAIN>"
behind-proxy: true
```
Then run `sudo systemctl restart ntfy`.

## Metrics
ntfy serves Prometheus metrics on a separate listener, so they are never
exposed through Traefik. Add this to `/etc/ntfy/server.yml` on the LXC:
```yaml
enable-metrics: true
metrics-listen-http: ":9091"
```
Restart and check:
```bash
sudo systemctl restart ntfy
curl -s localhost:9091/metrics | head
```
This listener has no authentication, so don't publish port 9091 beyond the
LAN.
