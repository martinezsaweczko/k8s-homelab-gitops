# k8s-homelab-gitops

GitOps source of truth for the [k8s-homelab](https://github.com/martinezsaweczko/k8s-homelab) Kubernetes cluster.

Managed by [Flux CD](https://fluxcd.io/). Every commit to `main` is automatically reconciled by the cluster.

## Repository Structure

```
cluster/
├── flux-system/              # Flux self-management and layer orchestration
│   ├── gotk-components.yaml  # Flux controllers + CRDs
│   ├── cluster.yaml          # Root Kustomization
│   ├── infrastructure.yaml   # Envoy Gateway
│   ├── cert-manager.yaml
│   ├── cert-manager-webhook-ionos.yaml
│   ├── cert-manager-issuers.yaml
│   ├── gateway-config.yaml
│   ├── crowdsec.yaml
│   ├── medik8s.yaml
│   └── apps.yaml
├── infrastructure/
│   ├── gateway-api/          # Envoy Gateway HelmRelease
│   ├── cert-manager/         # cert-manager HelmRelease
│   ├── cert-manager-webhook-ionos/   # IONOS DNS webhook for Let's Encrypt
│   ├── cert-manager-issuers/         # ClusterIssuer + Certificates
│   ├── gateway-config/       # Gateways, HTTPS redirects, EnvoyProxy
│   ├── crowdsec/             # CrowdSec, WAF and Envoy bouncer for the public apps
│   ├── medik8s/              # Operators that recover failed nodes
│   └── medik8s-config/       # When a node counts as failed
└── apps/
    └── homelab/              # Applications deployed to the homelab cluster
        ├── notifierwhatsapp/
        ├── monitoring/       # Prometheus + Grafana
        ├── mysql/            # MySQL database
        └── pihole/           # Pi-hole DNS sinkhole
```

## Flux Kustomization Layers & Dependencies

### Why separate layers?

This repository is split into multiple Flux `Kustomization` resources instead of one large Kustomization. The reasons are:

- **Ordering**: some layers install CRDs that later layers need (e.g. cert-manager CRDs before `Certificate` resources).
- **Dependencies**: Envoy Gateway HTTPS listener needs the `grafana-tls` certificate to exist first.
- **Isolation**: infrastructure, cert-manager, gateway config, and apps can reconcile independently.

### How ordering is maintained

Each Flux `Kustomization` uses `spec.dependsOn` to declare what must be ready before it reconciles. If a dependency is not ready, Flux retries until it is.

### Current dependency graph

```
cluster (root Kustomization, reconciles everything)
├── infrastructure        # Envoy Gateway
├── cert-manager          # cert-manager core
│   ├── cert-manager-webhook-ionos
│   │   └── cert-manager-issuers  # ClusterIssuer + Certificate
│   └── medik8s
│       └── medik8s-config
├── crowdsec              # Protects the public apps; nothing depends on it
└── gateway-config        # depends on infrastructure + cert-manager-issuers
    └── apps              # Grafana, Prometheus, notifierwhatsapp, Pi-hole
```

### Layer descriptions

| Layer | Path | Purpose | Depends on |
|-------|------|---------|------------|
| `cluster` | `./cluster` | Root Kustomization that applies all other layers | — |
| `infrastructure` | `./cluster/infrastructure` | Installs Envoy Gateway | — |
| `cert-manager` | `./cluster/infrastructure/cert-manager` | Installs cert-manager | — |
| `cert-manager-webhook-ionos` | `./cluster/infrastructure/cert-manager-webhook-ionos` | Installs IONOS DNS webhook for DNS-01 challenges | `cert-manager` |
| `cert-manager-issuers` | `./cluster/infrastructure/cert-manager-issuers` | Creates ClusterIssuer and Certificates | `cert-manager-webhook-ionos` |
| `gateway-config` | `./cluster/infrastructure/gateway-config` | Configures Gateway, listeners, HTTPRoutes, redirects | `infrastructure`, `cert-manager-issuers` |
| `apps` | `./cluster/apps` | Deploys applications (Grafana, Prometheus, notifierwhatsapp, MySQL, Pi-hole) | `gateway-config` |
| `crowdsec` | `./cluster/infrastructure/crowdsec` | Installs CrowdSec, its WAF and the Envoy bouncer | — (nothing depends on it either, on purpose) |
| `medik8s` | `./cluster/infrastructure/medik8s` | Installs the medik8s operators, which recover a failed node by rebooting it | `cert-manager` |
| `medik8s-config` | `./cluster/infrastructure/medik8s-config` | Decides when a node counts as failed (5 minutes NotReady) and which nodes take part | `medik8s` |

### Why `infrastructure/kustomization.yaml` only includes `gateway-api`

`cluster/infrastructure/kustomization.yaml` is consumed by the `infrastructure` Flux Kustomization. It only includes `gateway-api` because cert-manager and its webhook were split into separate Flux Kustomizations (`cert-manager.yaml`, `cert-manager-webhook-ionos.yaml`, `cert-manager-issuers.yaml`) so we can enforce the order:

1. cert-manager must be installed before its CRDs are used.
2. The webhook must be installed before the `ClusterIssuer` references it.
3. The certificate must be ready before the Gateway HTTPS listener references it.

Putting everything under `infrastructure/kustomization.yaml` would apply them all at once without ordering, causing random failures on fresh installs.

### Fresh install behavior

On a fresh cluster:

1. `gotk-components.yaml` installs Flux itself.
2. `cluster.yaml` creates the child Kustomizations.
3. Each child waits for its `dependsOn` parents before reconciling.
4. Temporary failures (e.g. CRD not ready yet) are retried automatically.

You can watch progress with:

```bash
flux get kustomizations
```

## Secrets Management (SOPS + Age)

This repository is **public**. All Kubernetes Secrets are encrypted with [Mozilla SOPS](https://github.com/getsops/sops) + [Age](https://github.com/FiloSottile/age) before being committed.

### Required Tools

- `sops` — [releases](https://github.com/getsops/sops/releases)
- `age` — `dnf install age` or [releases](https://github.com/FiloSottile/age/releases)

### One-Time Setup: Create `.sops.yaml`

Before encrypting any secrets, you must create a `.sops.yaml` file in the root of this repository. This file tells SOPS which Age public key to use for encryption.

```bash
# Get your Age public key (generated by Ansible during cluster setup)
AGE_KEY=$(grep "Public key" ~/.config/sops/age/keys.txt | awk '{print $3}')

# Create the SOPS config
cat > .sops.yaml <<EOF
creation_rules:
  - path_regex: cluster/.*\.sops\.yaml$
    age: $AGE_KEY
EOF

git add .sops.yaml
git commit -m "chore: add sops creation rules"
git push
```

> **IMPORTANT:** Back up `~/.config/sops/age/keys.txt` in your password manager. If you lose this file, all encrypted secrets are **unrecoverable**.

### Encrypting a New Secret

```bash
# Create a plaintext Secret YAML
cat > secret.yaml <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
  namespace: default
type: Opaque
stringData:
  password: my-secret-value
EOF

# Rename to .sops.yaml convention
mv secret.yaml secret.sops.yaml

# Encrypt (uses .sops.yaml in this repo root)
sops --encrypt --in-place secret.sops.yaml
```

### Editing an Existing Encrypted Secret

```bash
sops secret.sops.yaml
```

This opens your `$EDITOR` with the decrypted contents. Save and exit to re-encrypt automatically.

### Retrieving a Secret Value

To read a single value without opening an editor, decrypt and grep. For example, the MySQL root password:

```bash
sops --decrypt cluster/apps/homelab/mysql/mysql-secret.sops.yaml | grep mysql-root-password
```

### Rotating or Replacing the Age Key

If the Age private key is lost or rotated (for example, after recreating the cluster without preserving the previous key), the existing encrypted secrets can no longer be decrypted. You must re-encrypt them with the new key.

#### 1. Update `.sops.yaml` with the new public key

```bash
# Get your new Age public key
AGE_KEY=$(grep "Public key" ~/.config/sops/age/keys.txt | awk '{print $3}')

# Update the SOPS config
cat > .sops.yaml <<EOF
creation_rules:
  - path_regex: cluster/.*\.sops\.yaml$
    age: $AGE_KEY
EOF

git add .sops.yaml
git commit -m "chore: rotate age key"
```

#### 2. Re-encrypt existing secrets (only if you still have the old key)

```bash
for f in $(find cluster -name '*.sops.yaml'); do
  sops --decrypt --in-place "$f"
  sops --encrypt --in-place "$f"
done
```

#### 3. If the old key is lost, recreate the secrets

When the old key is gone, the encrypted files are unrecoverable. Recreate each secret from scratch, encrypt it with the new key, and commit it.

For example, for the Grafana admin secret:

```bash
cat > cluster/apps/homelab/monitoring/grafana-admin-secret.sops.yaml <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: grafana-admin
  namespace: monitoring
type: Opaque
stringData:
  admin-user: admin
  admin-password: <new-password>
EOF

sops --encrypt --in-place cluster/apps/homelab/monitoring/grafana-admin-secret.sops.yaml
```

#### 4. Push and reconcile

```bash
git add .
git commit -m "chore: re-encrypt secrets with new age key"
git push

flux reconcile kustomization cluster --with-source
```

Make sure the new Age private key is installed in the cluster as the `sops-age` secret in `flux-system` so Flux can decrypt the files.

### How Decryption Works in the Cluster

The Age private key is stored in the cluster as a Kubernetes Secret `sops-age` in the `flux-system` namespace. Flux uses it to decrypt `.sops.yaml` files during reconciliation. The private key **never** enters this repository.

## Upgrading Components

All upgrades in this repository are done through Git. Flux reconciles the changes automatically after you push.

### Upgrading a Helm chart

Each Helm chart version is pinned in the corresponding `HelmRelease` under `spec.chart.spec.version`.

For example, to upgrade cert-manager:

```yaml
# cluster/infrastructure/cert-manager/helmrelease.yaml
spec:
  chart:
    spec:
      version: "1.16.0"   # change this
```

Then commit and push:

```bash
git add cluster/infrastructure/cert-manager/helmrelease.yaml
git commit -m "chore(cert-manager): upgrade cert-manager to v1.16.0"
git push
```

Flux will upgrade the release automatically.

### Helm charts managed in this repo

| Component | File to edit |
|-----------|--------------|
| cert-manager | `cluster/infrastructure/cert-manager/helmrelease.yaml` |
| cert-manager-webhook-ionos | `cluster/infrastructure/cert-manager-webhook-ionos/helmrelease.yaml` |
| Envoy Gateway | `cluster/infrastructure/gateway-api/envoy-gateway-helmrelease.yaml` |
| kube-prometheus-stack | `cluster/apps/homelab/monitoring/helmrelease.yaml` |
| prometheus-snmp-exporter | `cluster/apps/homelab/monitoring/snmp-exporter-helmrelease.yaml` |
| pihole | `cluster/apps/homelab/pihole/helmrelease.yaml` |
| crowdsec | `cluster/infrastructure/crowdsec/helmrelease.yaml` |
| envoy-proxy-bouncer | `cluster/infrastructure/crowdsec/bouncer-helmrelease.yaml` |

### Upgrading Flux components

Flux itself is installed from `cluster/flux-system/gotk-components.yaml`. To upgrade Flux:

```bash
flux install \
  --version=v2.9.5 \
  --components-extra=image-reflector-controller,image-automation-controller \
  --export > cluster/flux-system/gotk-components.yaml
```

Then commit and push.

> **Important:** `gotk-components.yaml` must always be generated with `--components-extra=image-reflector-controller,image-automation-controller` because the `notifierwhatsapp` app uses `ImageRepository`, `ImagePolicy`, and `ImageUpdateAutomation` CRDs.

### Upgrading raw Kubernetes manifests

For resources like `Gateway`, `HTTPRoute`, `Deployment`, `ConfigMap`, etc., edit the manifest directly and push.

### Upgrading container images

App image updates are automated via Flux `ImageUpdateAutomation`. The workflow is:

1. `ImageRepository` scans the registry.
2. `ImagePolicy` selects the latest matching tag.
3. A single `ImageUpdateAutomation` (`cluster/apps/homelab/image-automation/`) updates the images of all apps and pushes to the `flux-image-updates` branch.
4. A GitHub Actions workflow opens a PR.

You can add the same pattern to other applications by creating `ImageRepository` and `ImagePolicy` resources and adding the `$imagepolicy` marker to the image line. Do not add another `ImageUpdateAutomation`: several of them would force-push over each other on the shared branch.

### Verify the upgrade

After pushing, force reconciliation and watch the status:

```bash
flux reconcile source git k8s-homelab-gitops
flux reconcile kustomization cluster
flux get kustomizations
flux get helmreleases -A
```

Check that the new version is running:

```bash
kubectl get deployment -n <namespace> <deployment-name> -o jsonpath='{.spec.template.spec.containers[0].image}'
```

## Adding a New Application

1. Create a new directory under `cluster/apps/homelab/<app-name>/`
2. Add your manifests (Deployment, Service, etc.)
3. If you have Secrets, encrypt them as `*.sops.yaml`
4. Add the directory to `cluster/apps/homelab/kustomization.yaml`
5. Commit and push — Flux will deploy automatically

## mentorium-studio

SvelteKit (adapter-node) app, exposed publicly at `https://mentorium.martinez-saweczko.es` through `homelab-gateway-public` (cert `mentorium-studio-tls`, HTTP->HTTPS redirect in `gateway-config`). It uses the external MySQL at `mysql.martinez-saweczko.es:3306`, runs a single replica (`Recreate`, in-process worker) and its image `ghcr.io/martinezsaweczko/mentorium_studio` is a **private** GHCR package updated by Flux image automation (`ImageRepository`/`ImagePolicy`/`ImageUpdateAutomation` in `flux-system`).

Files: `cluster/apps/homelab/mentorium-studio/` (plus `certificate-mentorium-studio.yaml` and `mentorium-studio-https-redirect.yaml` in infrastructure).

### Secrets (templates only until encrypted)

The app dir ships unencrypted templates that are **not** referenced by any kustomization: `secret.sops.yaml.example` (`DATABASE_URL`, `BETTER_AUTH_SECRET`, `SHOP_ENCRYPTION_KEY`, `ANTHROPIC_API_KEY`) and `ghcr-pull-secret.sops.yaml.example`. The `.example` suffix keeps them out of the `.sops.yaml` creation rule. Never commit real values in an `.example` file.

1. Private image pull secret `ghcr-pull` (type `kubernetes.io/dockerconfigjson`, GitHub PAT with `read:packages`) is needed in **two** namespaces: `mentorium-studio` (pod `imagePullSecrets`) and `flux-system` (`ImageRepository.spec.secretRef`, which must live in the ImageRepository namespace).
2. Create the real files from the templates, e.g.:

```bash
cd cluster/apps/homelab/mentorium-studio
cp secret.sops.yaml.example secret.sops.yaml          # fill in real values
# ghcr-pull-secret.sops.yaml  -> the mentorium-studio copy (Secret in ns mentorium-studio)
# the flux-system copy goes in a separate file under cluster/flux-system/ (e.g. ghcr-pull-mentorium-studio.sops.yaml)
sops --encrypt --in-place secret.sops.yaml
sops --encrypt --in-place ghcr-pull-secret.sops.yaml
```

3. Verify the age recipient in the encrypted file matches the one used by the existing secrets (`sops` picks the nearest `.sops.yaml`, so check both the root and `cluster/.sops.yaml`).
4. Add `secret.sops.yaml` and `ghcr-pull-secret.sops.yaml` to the app `kustomization.yaml` (see the marker comment), add the flux-system secret to the `flux-system` kustomization, and delete the plaintext files. `apps` is `wait: true`, so a workload that never becomes Ready (missing secret / pull failure) blocks the whole `apps` Kustomization.

## Envoy Gateways

The cluster has two Envoy Gateways:

| Gateway | IP | Reachable from |
|---|---|---|
| `homelab-gateway-internal` | `172.26.20.34` | LAN only. It is **not** NATed to the internet |
| `homelab-gateway-public` | `172.26.20.37` | Internet, through the router |

An `HTTPRoute` is public only if it is attached to `homelab-gateway-public`.

### Why two Gateways?

- **Security by default**: web UIs are not accidentally exposed to the internet.
- **One internal entry point**: all internal web apps share one MetalLB IP and one TLS termination point.
- **Public apps are opted in one by one**: an app is exposed by adding a separate public `HTTPRoute` (`httproute-public.yaml`), and only those routes get the internet-facing protection.

### How web apps are exposed

```
LAN client ──► 172.26.20.34:443 (homelab-gateway-internal LoadBalancer)
                        │
                        ▼
                HTTPRoute matches hostname
                        │
                        ▼
                ClusterIP Service (e.g. grafana, pihole-web, notifierwhatsapp)
```

### Current internal web services

| Hostname | Backend | Purpose |
|---|---|---|
| `grafana.martinez-saweczko.es` | `monitoring-kube-prometheus-stack-grafana:80` | Grafana dashboards |
| `pihole.martinez-saweczko.es` | `pihole-pihole-web:80` | Pi-hole admin UI |
| `claudeai.martinez-saweczko.es` | `claudeai-api:46564` | claudeai-api (all paths are routed and open: no API key, LAN only) |
| `notifierwhatsapp.martinez-saweczko.es` | `notifierwhatsapp:8080` | notifierwhatsapp API / Swagger |
| `telegramdownloader.martinez-saweczko.es` | `telegram-download:8080` | telegram-download-golang API (no authentication: controls the Telegram account, LAN only; never on the public gateway) |

### Current public web services

| Hostname | App directory |
|---|---|
| `kiosko.martinez-saweczko.es` | `newspaper` |
| `secondbrain.martinez-saweczko.es` | `secondbrain` |
| `mentorium.martinez-saweczko.es` | `mentorium-studio` |
| `kiosk.martinez-saweczko.es` | `whatsappbot-golang` |

All of them are protected as described in [Public Apps Protection](#public-apps-protection-crowdsec--waf).

### Dedicated app LoadBalancers

Some services need their own LoadBalancer IP rather than going through the Gateway:

| IP | Service | Purpose |
|---|---|---|
| `172.26.20.34` | Envoy Gateway proxy | Internal HTTPS entry point |
| `172.26.20.35` | MySQL | Database access |
| `172.26.20.36` | NetFlow collector | UDP NetFlow/IPFIX from MikroTik |
| `172.26.20.37` | Envoy Gateway proxy | Public HTTPS entry point |
| `172.26.20.38` | Pi-hole DNS | DNS sinkhole (UDP/TCP 53) |


## Public Apps Protection (CrowdSec + WAF)

Every request from the internet to a public app is checked before it reaches the app. [CrowdSec](https://www.crowdsec.net/) bans attacking IPs, its WAF (AppSec) looks for known exploits, and Envoy limits how fast one IP can send requests.

If CrowdSec breaks, the apps stay up and requests go through unchecked. This is on purpose: an outage of the protection must not become an outage of the apps.

### Why each part?

| Part | What it does | Without it |
|------|--------------|------------|
| Agent (one pod per node) | Reads the public gateway's access logs and spots attack patterns, such as scanning for hidden files | Only IPs already known to the CrowdSec network are banned |
| Local API (LAPI) | Stores the bans and exchanges attacker IPs with the CrowdSec network | No bans at all |
| AppSec (the WAF) | Checks each request's URL and headers against known exploits | An attack is only noticed afterwards, in the logs |
| [envoy-proxy-bouncer](https://github.com/kdwils/envoy-proxy-crowdsec-bouncer) (two pods) | Tells Envoy to allow or refuse each request. It is a community project: CrowdSec has no Envoy bouncer of its own | CrowdSec decides, but nothing is blocked |
| `SecurityPolicy` in each app | Makes Envoy ask the bouncer | That app is not protected |
| `BackendTrafficPolicy` in each app | Limits requests per IP. Envoy does this itself, without CrowdSec | One IP can flood the app |

### Architecture

```
Internet ──► homelab-gateway-public (Envoy, 172.26.20.37)
                 │
                 ├─ 1. allow or refuse? ──► envoy-proxy-bouncer ──► AppSec (WAF)
                 │       403 if refused            ▲
                 │                                 │ bans
                 ├─ 2. too many requests?     CrowdSec LAPI ◄──► CrowdSec network
                 │       429 if so                 ▲
                 │                                 │ attacks found
                 ├─ 3. app                    CrowdSec agents
                 │                                 ▲
                 └─ access logs ───────────────────┘
```

### Files

| File | Purpose |
|------|---------|
| `cluster/flux-system/crowdsec.yaml` | Flux layer. Nothing depends on it, so a broken CrowdSec cannot stop the apps from deploying |
| `cluster/infrastructure/crowdsec/helmrelease.yaml` | CrowdSec: agents, LAPI and the WAF rules |
| `cluster/infrastructure/crowdsec/bouncer-helmrelease.yaml` | The bouncer, and the namespaces allowed to use it |
| `cluster/infrastructure/crowdsec/secret-bouncer.sops.yaml` | Key the bouncer uses to talk to CrowdSec (encrypted) |
| `cluster/infrastructure/crowdsec/networkpolicy.yaml` | Who may reach CrowdSec and the bouncer |
| `cluster/apps/homelab/<app>/crowdsec-securitypolicy.yaml` | Turns on the checks for one app |
| `cluster/apps/homelab/<app>/ratelimit-backendtrafficpolicy.yaml` | Requests per minute allowed from one IP |
| `cluster/apps/homelab/monitoring/dashboards/crowdsec-ops.json` | Grafana dashboard |
| `cluster/apps/homelab/monitoring/helmrelease.yaml` | Metrics scraping and the three alerts |

### Is the WAF blocking or only recording?

`default_remediation` in `helmrelease.yaml` decides:

- `allow`: log-only. Matches are recorded and the request goes through. `appsec-simulation-configmap.yaml` must also be mounted, because without it CrowdSec still bans an IP after a second match.
- `ban`: the request gets a 403, and an IP that keeps matching is banned.

IP bans work the same way in both modes.

### Daily use

These commands use a shortcut:

```bash
alias cscli='kubectl exec -n crowdsec deploy/crowdsec-lapi -- cscli'
```

| I want to... | Command |
|---|---|
| See who is banned by this cluster | `cscli decisions list` |
| Check one IP, including the community blocklist | `cscli decisions list --all --ip <ip>` |
| Unban an IP | `cscli decisions delete --ip <ip>` |
| Ban an IP | `cscli decisions add --ip <ip> --duration 24h` |
| See what the WAF matched | `cscli alerts list --kind waf` |
| See the details of one match | `cscli alerts inspect <id> --details` |
| Never ban or block an IP | `cscli allowlists create trusted -d "Never ban"` (once), then `cscli allowlists add trusted <ip>` |

Changes can take up to a minute to reach the bouncer and the WAF. Bans and allowlists live in CrowdSec's database, not in Git.

**Someone cannot get in.** The status code says why:

- **403**: banned, or refused by the WAF. Check their IP with the commands above. The app itself can also answer 403.
- **429**: over the rate limit. kiosko also answers 429 after too many failed logins.

**The WAF refuses something legitimate.** Find the rule name in the alert, then switch off that rule under `configs` in `helmrelease.yaml`:

```yaml
public-apps.yaml: |
  name: homelab/public-apps
  # ...
  on_load:
    - apply:
        - RemoveInBandRuleByName("crowdsecurity/vpatch-env-access")
```

### Protecting a new public app

1. Copy `crowdsec-securitypolicy.yaml` and `ratelimit-backendtrafficpolicy.yaml` from another public app, and change the names, the namespace and the target `HTTPRoute`.
2. Add both files to the app's `kustomization.yaml`.
3. Add the app's namespace to `referenceGrant.fromNamespaces` in `bouncer-helmrelease.yaml`. If this is missing, the app is not protected.
4. Test it with a ban, as described under Verification.

### Switching it off

- **One app**: remove `crowdsec-securitypolicy.yaml` from its `kustomization.yaml` and push.
- **All apps, right now**: `kubectl scale -n crowdsec deploy/envoy-proxy-bouncer --replicas=0`. Requests then go through unchecked. Scale back to 2 to turn it on again. Rate limits are not affected.
- **Only the WAF**: set `waf.enabled: false` in `bouncer-helmrelease.yaml` and push. Bans keep working.

### Changing the bouncer key

The LAPI only registers the key if no bouncer called `envoy` exists yet, so the old one has to be deleted. The apps are unprotected for a few minutes meanwhile.

1. Run `sops cluster/infrastructure/crowdsec/secret-bouncer.sops.yaml`, change `api-key`, then push and wait for Flux.
2. Register the new key and restart the bouncer:
   ```bash
   cscli bouncers delete envoy
   kubectl rollout restart -n crowdsec deploy/crowdsec-lapi
   kubectl rollout status -n crowdsec deploy/crowdsec-lapi
   kubectl rollout restart -n crowdsec deploy/envoy-proxy-bouncer
   ```
3. Check that the bouncer logs do not say `access forbidden`.

### Verification

1. All pods are running (three agents, one LAPI, one AppSec, two bouncers):
   ```bash
   kubectl get pods -n crowdsec
   ```
2. The policies are in place, and each shows `Accepted` in its status:
   ```bash
   kubectl get securitypolicy,backendtrafficpolicy -A
   kubectl describe securitypolicy -n newspaper newspaper-public-crowdsec
   ```
3. A ban works. Use a phone on mobile data, look up its public IP, and ban it for five minutes:
   ```bash
   cscli decisions add --ip <phone ip> --duration 5m
   ```
   The public apps answer 403 on the phone until you delete the ban or it expires.
4. The WAF sees attacks. Run this from the LAN, so your public IP does not get banned. The request must appear in `cscli alerts list --kind waf`:
   ```bash
   curl -o /dev/null -w '%{http_code}\n' https://kiosko.martinez-saweczko.es/.git/config
   ```

### Dashboard and alerts

Open **CrowdSec - Public Gateway Security** in Grafana. The alerts are Prometheus rules:

| Alert | Meaning |
|-------|---------|
| `CrowdSecBouncerNotProtecting` | No bouncer is connected to CrowdSec, so banned IPs get in |
| `CrowdSecWafFailing` | The WAF is down or failing, so requests skip its check |
| `CrowdSecNotReadingLogs` | New attackers are not detected. Existing bans still apply |

> **Alertmanager is off**, so nobody is notified. Firing alerts are only visible in Prometheus and Grafana.

### Useful metrics

| Metric | Description |
|--------|-------------|
| `bouncer_lapi_stream_connected` | 1 when the bouncer is receiving bans |
| `bouncer_waf_errors_total` | WAF checks that failed, so the request went through |
| `cs_filesource_hits_total` | Log lines read by the agents |
| `cs_parser_hits_ko_total` | Log lines the agents could not understand |

### Known limits

- **Request bodies are not checked.** Attacks inside a form or an uploaded file are not seen. Envoy would refuse any body over a fixed size, which would break uploads.
- **Devices on the LAN are not banned automatically**, because CrowdSec ignores private IPs. A blocking WAF still refuses their matching requests.
- **Rate limits are counted per Envoy pod.** With two public pods, one IP can reach up to double the limit. People behind one shared address share one limit.
- **Only IPv4 clients are rate limited.** IPv6 would need a second rule for `::/0`.
- **Keep `trustedProxies` empty** in `bouncer-helmrelease.yaml` while the router forwards straight to the gateway. If a proxy such as Cloudflare is ever put in front, review it first: otherwise the proxy's IP is the one that gets banned.

## NetFlow Collection

The cluster runs a lightweight NetFlow/IPFIX collector based on [GoFlow2](https://github.com/netsampler/goflow2). It receives flow records from the MikroTik routers and exposes Prometheus metrics, which are visualized in the Grafana dashboard **NetFlow Overview**.

### Why GoFlow2?

- No extra database (no ClickHouse/Akvorado).
- Integrates directly with the existing Prometheus + Grafana stack.
- Runs as a single container in Kubernetes.

> **Limitation:** GoFlow2 exposes collector-level metrics (flow volume, packet/record counts, decode errors). It does **not** store or expose per-flow dimensions such as individual source/destination IPs, ports, or protocols. For full flow analytics, a dedicated flow database such as ntopng Enterprise, Akvorado, or ClickHouse would be required.

### Architecture

```
MikroTik routers ──UDP NetFlow v9/IPFIX──► netflow-collector (LoadBalancer 172.26.20.36:2055)
                                                    │
                                                    ▼
                                           Prometheus metrics :8080/metrics
                                                    │
                                                    ▼
                                            Grafana "NetFlow Overview"
```

### Files

| File | Purpose |
|------|---------|
| `cluster/apps/homelab/netflow/deployment.yaml` | GoFlow2 Deployment |
| `cluster/apps/homelab/netflow/service.yaml` | LoadBalancer service, UDP 2055 |
| `cluster/apps/homelab/monitoring/helmrelease.yaml` | Prometheus retention (30d) + `additionalServiceMonitor` for netflow |
| `cluster/apps/homelab/monitoring/dashboards/netflow-overview.json` | Grafana dashboard |
| `cluster/apps/homelab/monitoring/kustomization.yaml` | Dashboard provisioning via `configMapGenerator` |

### MikroTik RouterOS configuration

On each MikroTik that should export flows:

```routeros
/ip traffic-flow set enabled=yes
/ip traffic-flow set active-flow-timeout=1m
/ip traffic-flow set inactive-flow-timeout=15s

/ip traffic-flow target add dst-address=172.26.20.36 port=2055 version=9
```

To use IPFIX instead of NetFlow v9:

```routeros
/ip traffic-flow target add dst-address=172.26.20.36 port=2055 version=ipfix
```

### Verification

1. Check the collector pod is running:
   ```bash
   kubectl get pods -n monitoring -l app=netflow
   ```
2. Check Prometheus is scraping the target:
   ```bash
   kubectl get servicemonitor -n monitoring netflow
   ```
3. Inspect metrics locally:
   ```bash
   kubectl port-forward -n monitoring svc/netflow 8080:8080
   curl localhost:8080/metrics
   ```
4. On the MikroTik, verify the target and active flows:
   ```bash
   /ip traffic-flow print
   /ip traffic-flow target print
   ```
5. Open Grafana and look for the **NetFlow Overview** dashboard.

### Useful metrics

| Metric | Description |
|--------|-------------|
| `goflow2_flow_traffic_bytes_total` | Bytes received by the collector |
| `goflow2_flow_traffic_packets_total` | Packets received by the collector |
| `goflow2_flow_process_nf_total` | NetFlow packets processed by router |
| `goflow2_flow_process_nf_flowset_records_total` | Flow records processed |
| `goflow2_flow_decoder_error_total` | Decoder errors |
| `goflow2_flow_dropped_packets_total` | Packets dropped before processing |

## Pi-hole DNS

The cluster runs [Pi-hole](https://pi-hole.net/) as a network-wide DNS sinkhole using the [MoJo2600 Helm chart](https://github.com/MoJo2600/pihole-kubernetes). DNS queries are served on a dedicated MetalLB IP, while the web admin interface is exposed through the internal Envoy Gateway with a Let's Encrypt certificate.

### Architecture

```
Clients / router ──UDP/TCP 53──► pihole-pihole-dns (LoadBalancer 172.26.20.38:53)
                                         │
                                         ▼
                              Pi-hole pods (persistent /etc/pihole)
                                         │
                                         ▼
                     Web admin via internal Envoy Gateway HTTPS (172.26.20.34:443)
                                          │
                                          ▼
                          https://pihole.martinez-saweczko.es/admin
```

### Files

| File | Purpose |
|------|---------|
| `cluster/apps/homelab/pihole/namespace.yaml` | `pihole` namespace |
| `cluster/apps/homelab/pihole/helmrepository.yaml` | MoJo2600 Helm repository |
| `cluster/apps/homelab/pihole/helmrelease.yaml` | Pi-hole HelmRelease |
| `cluster/apps/homelab/pihole/httproute.yaml` | Gateway API route for the web UI |
| `cluster/apps/homelab/pihole/pihole-admin-secret.sops.yaml` | SOPS-encrypted admin password |
| `cluster/infrastructure/cert-manager-issuers/certificate-pihole.yaml` | TLS certificate for `pihole.martinez-saweczko.es` |
| `cluster/infrastructure/gateway-config/pihole-https-redirect.yaml` | HTTP → HTTPS redirect |

### Configuration

- **DNS LoadBalancer IP**: `172.26.20.38`
- **Web UI**: `https://pihole.martinez-saweczko.es/admin`
- **Upstream DNS**: Cloudflare (`1.1.1.1`, `1.0.0.1`)
- **DHCP**: Disabled; the router handles DHCP
- **Persistence**: 1 Gi PVC on `ceph-csi-rbd`

### Verification

1. Check the DNS service has the expected external IP:
   ```bash
   kubectl get svc -n pihole pihole-pihole-dns
   ```
2. Check the web route and certificate:
   ```bash
   kubectl get httproute -n pihole pihole
   kubectl get certificate -n gateway pihole-tls
   ```
3. Verify DNS resolution against Pi-hole:
   ```bash
   nslookup example.com 172.26.20.38
   ```

### Note: ImageUpdateAutomation required a writable Git source

During deployment, the `apps` Kustomization was stuck because `ImageUpdateAutomation/notifierwhatsapp` could not authenticate to GitHub to push the `flux-image-updates` branch. The cluster's main `GitRepository` only has read access.

The fix is in `cluster/flux-system/`:

- `image-automation-deploy-key.sops.yaml` — SOPS-encrypted SSH deploy key with write access.
- `image-automation-gitrepo.yaml` — writable `GitRepository` named `k8s-homelab-gitops-writable` using SSH.
- `cluster/apps/homelab/image-automation/image-update-automation.yaml` references the writable source.

The public key to add to GitHub as a deploy key with **Write access**:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICescug5yC7VeV9vr9TFjB9joUT4sOAh7cuvkhgdEwuZ flux-image-automation
```

To add it:

1. Go to `https://github.com/martinezsaweczko/k8s-homelab-gitops/settings/keys`
2. Click **Add deploy key**
3. Paste the public key above
4. Check **Allow write access**
5. Click **Add key**

## Image Updates

Flux `ImageUpdateAutomation` watches the GitHub Container Registry (GHCR) for new image tags and automatically updates this repository. See the `image-policies/` directory for configuration.

## Disaster Recovery

If the cluster is completely rebuilt:

1. Run the [k8s-homelab](https://github.com/martinezsaweczko/k8s-homelab) Ansible playbooks
2. If `flux bootstrap` fails due to Deploy Keys being disabled, follow the manual wiring steps in the [infrastructure repo's Flux troubleshooting guide](https://github.com/martinezsaweczko/k8s-homelab/blob/main/docs/FLUX_GITOPS.md)
3. When bootstrapping Flux manually, always include the image automation controllers:

   ```bash
   flux bootstrap github \
     --owner=martinezsaweczko \
     --repository=k8s-homelab-gitops \
     --branch=main \
     --path=cluster \
     --components-extra=image-reflector-controller,image-automation-controller
   ```

4. The cluster pulls this repo and self-heals to the current desired state


## Troubleshooting

How to get syncronization progress

```
flux get kustomizations -A
```

```
flux-system     cluster                 False           False   ImageUpdateAutomation/notifierwhatsapp/notifierwhatsapp dry-run failed: failed to create typed patch object (notifierwhatsapp/notifierwhatsapp; image.toolkit.fluxcd.io/v1, Kind=ImageUpdateAutomation): .spec.policy: field not declared in schema
```

Check the different options via flux --help