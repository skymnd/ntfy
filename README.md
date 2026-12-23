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

## Authentication and topics
ntfy is open to anyone who can reach it unless auth is configured. This setup
uses two topics, each with its own write-only user so a leaked token can only
post to one topic:

| Topic | Publisher user | Purpose |
|---|---|---|
| `gitea-runner-failures` | `gitea-runner` | Failed Gitea Actions jobs |
| `grafana-outages` | `grafana` | Services down for more than 15 minutes |
| `crowdsec-digest` | `crowdsec` | Weekly CrowdSec summary from the public Traefik VM |

The `md` user is an admin, so it can read every topic. Log in as `md` in the
ntfy app and subscribe to all topics.

Generate the values to substitute below:
```bash
ntfy user hash       # run once per user, enter the password when prompted
ntfy token generate  # run once per publisher user
```
Add this to `/etc/ntfy/server.yml` on the LXC:
```yaml
auth-file: "/var/lib/ntfy/user.db"
auth-default-access: "deny-all"
auth-users:
  - "md:<md-bcrypt-hash>:admin"
  - "gitea-runner:<gitea-runner-bcrypt-hash>:user"
  - "grafana:<grafana-bcrypt-hash>:user"
  - "crowdsec:<crowdsec-bcrypt-hash>:user"
auth-access:
  - "gitea-runner:gitea-runner-failures:wo"
  - "grafana:grafana-outages:wo"
  - "crowdsec:crowdsec-digest:wo"
auth-tokens:
  - "gitea-runner:<gitea-runner-token>:gitea-runner"
  - "grafana:<grafana-token>:grafana"
  - "crowdsec:<crowdsec-token>:crowdsec"
```
Restart with `sudo systemctl restart ntfy`. Users and tokens in this file are
recreated on every start, and entries removed from it are deleted. The file
contains password hashes and working tokens, so don't commit it.

### Gitea
Set an organization-level variable `NTFY_URL` to
`https://ntfy.<HOMELAB_DOMAIN>/gitea-runner-failures` and an organization-level
secret `NTFY_TOKEN` to the `gitea-runner` token. Every repository then uses them.
The message has a high priority, the title `<repo>: <workflow> failed`, and a
link to the failed run.

### Grafana
The `ntfy` contact point, the notification policy, and the alert rules are
managed with Terraform in the grafana repo (`terraform/`). Set `ntfy_url` to
`https://ntfy.<HOMELAB_DOMAIN>/grafana-outages` and `ntfy_token` to the
`grafana` token in its `terraform.tfvars`. Don't edit the contact point in the
Grafana UI, because the next `terraform apply` overwrites it.

To send a test notification, open
`https://grafana.<HOMELAB_DOMAIN>/alerting/notifications`, open the `ntfy`
contact point, and select **Test**. It should appear in the ntfy app.

The Terraform config appends `?template=grafana` to the URL, which makes ntfy
format Grafana's JSON payload into a readable title and message.

### CrowdSec digest
The public Traefik VM sends one low-priority summary of the week's CrowdSec
alerts and bans every Monday, instead of a notification per ban. On the Traefik VM, copy `digest.env.template` in the
traefik-public repo to `digest.env` and set `NTFY_URL` to
`https://ntfy.<HOMELAB_DOMAIN>/crowdsec-digest` and `NTFY_TOKEN` to the
`crowdsec` token. See the
[Traefik public setup notes](../traefik-public/README.md#weekly-digest) for
the timer, and test with `scripts/crowdsec-digest.sh --dry-run`, then without
the flag to receive a real message.

## Metrics
ntfy serves Prometheus metrics on a separate listener, so they are never
exposed through Traefik. Add this to `/etc/ntfy/server.yml` on the LXC
before restarting the service:
```yaml
enable-metrics: true
metrics-listen-http: ":9091"
```
This listener has no authentication, so don't publish port 9091 beyond the
LAN.
