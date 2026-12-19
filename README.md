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

The `md` user is an admin, so it can read every topic. Log in as `md` in the
ntfy app and subscribe to both topics.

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
auth-access:
  - "gitea-runner:gitea-runner-failures:wo"
  - "grafana:grafana-outages:wo"
auth-tokens:
  - "gitea-runner:<gitea-runner-token>:gitea-runner"
  - "grafana:<grafana-token>:grafana"
```
Restart with `sudo systemctl restart ntfy`. Users and tokens in this file are
recreated on every start, and entries removed from it are deleted. The file
contains password hashes and working tokens, so don't commit it.

### Gitea
Store the `gitea-runner` token as a Gitea secret named `NTFY_TOKEN`. Add a
final step to each workflow that should report failures:

### Grafana
Contact points are managed under Alerting, and the menu layout differs between
Grafana versions. Go straight to `https://grafana.<HOMELAB_DOMAIN>/alerting/notifications`,
which opens the contact points page in any version.

1. On the contact points page, select **Add contact point** (in some versions
   **+ Add contact point** or **New contact point**).
2. Name: `ntfy`. Integration: **Webhook**.
3. URL: `https://ntfy.<HOMELAB_DOMAIN>/grafana-outages?template=grafana`
4. Under **Optional Webhook settings**, set Authorization Header - Scheme to
   `Bearer` and Authorization Header - Credentials to the `grafana` token.
5. Select **Test** to send a test notification. It should appear in the ntfy
   app, then save the contact point.
6. Open **Notification policies** (`/alerting/routes`) and set the default
   policy's contact point to `ntfy`, or add a nested policy that matches the
   outage alerts. Set the repeat interval to 4h or more.

The `template=grafana` parameter makes ntfy format Grafana's JSON payload into a
readable title and message.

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
