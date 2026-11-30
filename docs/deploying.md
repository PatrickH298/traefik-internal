# Deploying on Panda and Nexus

infra-ansible deploys this repository on both hosts as stack `traefik`:
Compose project `traefik`, in `/opt/stacks/traefik`, first in each host's
list, so it starts first and stops last ([roles/stacks/README.md](https://github.com/PatrickH298/infra-ansible/blob/main/roles/stacks/README.md)
there explains every key). This page has each host's entry, what the entries
need in infra-ansible and infra-private, and the move from the hand-built
stacks.

## Panda

In infra-ansible, `inventory/host_vars/panda.yml`, first under `stacks`:

```yaml
stacks:
  - name: traefik
    repo: https://github.com/PatrickH298/traefik-internal
    ref: main
    wait_timeout: 300
    # traefik-internal's .env.example explains every setting.
    env: |
      COMPOSE_FILE=compose.yaml:compose.override.yaml
      ACME_DNS_DOMAIN=holderhub.net
    files:
      # The networks Traefik shares with Panda's applications.
      - path: compose.override.yaml
        src: files/panda/traefik/compose.override.yaml
      - path: secrets/cf_dns_api_token
        link: /srv/secrets/traefik/cf_dns_api_token
    host_dirs:
      - path: /srv/secrets
        mode: "0700"
      - path: /srv/secrets/traefik
        mode: "0700"
    secrets:
      # Cloudflare token for Panda only: Zone / Zone / Read and
      # Zone / DNS / Edit on holderhub.net (secrets/README.md here).
      - path: /srv/secrets/traefik/cf_dns_api_token
        owner: 24180
        group: 24180
        content: "{{ vault_cloudflare_dns_token }}"
  # Panda's applications follow.
```

The ACME volume is the named volume `traefik_acme`, under
`/var/lib/docker/volumes`, which Panda's Borg backup covers.

## Nexus

Nexus's private stacks are in infra-private, but this one is public, so its
entry goes in infra-ansible, `inventory/host_vars/nexus.yml`, under `stacks`.
`stacks` run before `private_stacks`, so Traefik creates the networks before
any application needs them.

```yaml
stacks:
  - name: traefik
    repo: https://github.com/PatrickH298/traefik-internal
    ref: main
    wait_timeout: 300
    # traefik-internal's .env.example explains every setting.
    env: |
      COMPOSE_FILE=compose.yaml:overlays/mtls-entrypoint.yaml:overlays/dashboard.yaml:overlays/bind-volumes.yaml:compose.override.yaml
      ACME_DNS_DOMAIN=holderhub.net
      # The stack's own dataset (bind-volumes overlay).
      VOLUME_DIR=/mnt/nvmepool/encrypted-parent/docker-volumes/traefik
      # Port 48000 accepts only certificates from the holderhub CA.
      MTLS_ENTRYPOINT_CA=holderhub
      DASHBOARD_HOST=traefik.holderhub.net
      DASHBOARD_MIDDLEWARES=personalallowlist@file,authentik@file
      AUTHENTIK_OUTPOST_URL=http://authentik-proxy-outpost:9000
    files:
      # The networks Traefik shares with each application. They name Nexus's
      # private stacks, so the file is in infra-private.
      - path: compose.override.yaml
        private_src: files/nexus/traefik/compose.override.yaml
      # The holderhub client CA: root and intermediate certificates, public.
      - path: traefik/client-ca/holderhub.pem
        src: files/nexus/holderhub-client-ca.pem
      - path: secrets/cf_dns_api_token
        link: /srv/secrets/traefik/cf_dns_api_token
    host_dirs:
      # The ACME volume's directory in the dataset, owned as volume-init
      # leaves it (overlays/bind-volumes.yaml says why).
      - path: /mnt/nvmepool/encrypted-parent/docker-volumes/traefik/acme
        owner: 24180
        group: 24180
        mode: "0700"
      - path: /srv/secrets
        mode: "0700"
      - path: /srv/secrets/traefik
        mode: "0700"
    secrets:
      # Cloudflare token for Nexus only: Zone / Zone / Read and
      # Zone / DNS / Edit on holderhub.net (secrets/README.md here).
      - path: /srv/secrets/traefik/cf_dns_api_token
        owner: 24180
        group: 24180
        content: "{{ vault_cloudflare_dns_token }}"
```

### Nexus prerequisites

**The dataset.** `nvmepool/encrypted-parent/docker-volumes/traefik` must
exist; Ansible creates no datasets. The hand-built stack already uses it.

**Docker's automatic address pools.** The networks in Nexus's
`compose.override.yaml` with a fixed subnet (where an application trusts
Traefik's address) use subnets inside Docker's default pools (`172.17.0.0/16`
to `172.31.0.0/16`). Docker gives the first automatic network the next free
`/16`, so if any automatic network is created first, for example Traefik's
own, a fixed subnet inside that `/16` fails with *Pool overlaps with other
one on this address space*. Compose creates a stack's networks in no fixed
order, and every daily run removes and recreates them: tested with Docker's
defaults, Nexus's configuration failed this way on every attempt, and with
the setting below it came up every time. Keep automatic networks out of
those ranges in infra-ansible's `inventory/host_vars/nexus.yml`:

```yaml
# Automatic Docker networks from 172.20.0.0/14 only, in /24s: the fixed
# subnets in Traefik's compose.override.yaml lie outside it.
docker_daemon_extra:
  default-address-pools:
    - base: 172.20.0.0/14
      size: 24
```

Choose a base that overlaps no fixed subnet and nothing on the LAN. The
docker role writes the whole `/etc/docker/daemon.json`. Before the first
real run, `infra-run daily --check nexus` shows its diff: carry over anything
Nexus's current file sets that still matters (`data-root`, existing pools).

## Shared by both hosts

### Traefik's uid

Traefik runs as uid and gid **24180**, reserved for it: it owns the wildcard
certificate's private key and the Cloudflare token, so no other container,
stack or host account may use 24180 (record it wherever you allocate service
uids). Before the first deployment, check that neither exists on the host;
both commands must print nothing:

```bash
getent passwd 24180
```

```bash
getent group 24180
```

### infra-ansible

| Path | Contents |
| --- | --- |
| `files/panda/traefik/compose.override.yaml` | Panda's application networks |
| `files/nexus/holderhub-client-ca.pem` | The holderhub root and intermediate CA certificates, concatenated: `cat holderhub-root.crt holderhub-intermediate.crt` (both from the hand-built stack's `certs` directory on Nexus) |

### infra-private

| Path | Contents |
| --- | --- |
| `files/nexus/traefik/compose.override.yaml` | Nexus's application networks. Private: it names every application |
| `inventory/host_vars/panda/vault.yml`, `inventory/host_vars/nexus/vault.yml` | `vault_cloudflare_dns_token`, each host's own (add it to the vault table in infra-private's README) |

Make one Cloudflare token per host ([secrets/README.md](../secrets/README.md)),
limited to the home connection's public addresses, and revoke the token the
hand-built stacks had in their compose files.

## Application networks

Each host's `compose.override.yaml` follows
[`compose.override.example.yaml`](../compose.override.example.yaml): for each
application, a network Traefik shares with it alone, and Traefik's address on
it when the application must trust that address.

The hand-built stacks named no networks, so Docker called them
`<project>_<key>`, the project being the stack's directory. Applications refer
to those names twice: as external networks, and in `traefik.docker.network`.
To keep both working, each network in the override keeps its key from the
hand-built compose file, sets `name:` to the name Docker shows today, and
keeps every other setting exactly as it was, `driver: bridge` included:

```bash
docker network ls --filter label=com.docker.compose.project=<old project> --format '{{.Name}}'
```

What Compose then does depends on the old project's name:

- **The same as the new stack's, `traefik`** (Nexus: its applications name
  `traefik_traefik-<app>`). The running networks simply belong to the new
  stack. Compose compares each one with its definition, and **any
  difference, while an application is attached, makes it try to recreate the
  network, which fails and leaves Traefik down.** Tested: adding `name:`
  equal to today's name is fine, dropping `driver: bridge` or adding
  `internal: true` is not. The dry run below shows any such difference before
  it matters. Once the host's applications all stop before Traefik does (a
  daily run, with every application in the inventory), Traefik's networks
  are removed and recreated each morning, and a changed setting applies
  then.
- **Different**: Compose adopts the running network, with a warning that it
  "was not created for project traefik". An adopted network keeps the
  settings it was created with, and the new stack never removes or recreates
  it.

To rename a network later, change the override and the application's compose
file (both places) together, with the application stopped.

Never change a network's key once deployed: Compose labels the network with
it and refuses to reuse the network under another key.

## Moving from the hand-built stacks

Per host, in a quiet moment; Panda first, then Nexus. Applications keep
running throughout, except for the minute in which nothing listens on ports
80 and 443. The whole move was rehearsed with Nexus's hand-built stack and
override, an application using the labels Nexus's applications use, and the
address pools above.

1. **Prepare**: merge the inventory entry and the infra-ansible files, add the
   override and the vault entry to infra-private, and (Nexus) the address
   pools above.
2. **Check the networks**, with the hand-built stack still running. On the
   host, in a scratch copy of this repository with the host's override and
   settings:

   ```bash
   git clone --depth 1 https://github.com/PatrickH298/traefik-internal /tmp/traefik-precheck && cd /tmp/traefik-precheck
   ```

   Copy the host's `compose.override.yaml` there, write `.env` as
   infra-ansible would (`DOCKER_GID=$(getent group docker | cut -d: -f3)`,
   then the inventory entry's `env` lines), and create a stand-in for the
   token (`touch secrets/cf_dns_api_token`). Then:

   ```bash
   sudo docker compose --project-name traefik --dry-run up --detach --remove-orphans 2>&1 | grep Network
   ```

   Lines for the stack's own new networks (`traefik_default`,
   `traefik_socket-proxy`) are expected. A `Removing` line for one of the
   override's networks means its definition differs from the running network:
   fix the override until none is left. Then `rm -rf /tmp/traefik-precheck`.
3. **Nexus: carry the certificates over.** Create the new volume directory
   and copy the ACME file into it. The resolver is still called
   `holderhubprod`, so Traefik reuses the account and the certificate, and
   volume-init gives the file to its uid with mode 0600:

   ```bash
   sudo install -d -o 24180 -g 24180 -m 0700 /mnt/nvmepool/encrypted-parent/docker-volumes/traefik/acme
   ```

   ```bash
   sudo cp /mnt/nvmepool/encrypted-parent/docker-volumes/traefik/certs/prod_holderhub_acme.json /mnt/nvmepool/encrypted-parent/docker-volumes/traefik/acme/acme.json
   ```

   On Panda this is optional: its new volume starts empty and Traefik
   requests the wildcard again (Let's Encrypt allows 5 identical certificates
   a week).
4. **Stop the hand-built stack**, in its directory:

   ```bash
   sudo docker compose down
   ```

   Docker keeps every network an application is still attached to ("Resource
   is still in use"), and the applications keep running.
5. **Deploy**, from Pi:

   ```bash
   infra-run sync <host>
   ```

6. **Verify** ([operations.md](operations.md#verifying)), and open a few
   applications, the dashboard, and an mTLS client on port 48000.
7. **Clean up** once it works: on Nexus, the dataset's old `certs`, `config`
   and `plugins` directories, after keeping the two CA certificates in
   infra-ansible; on Panda, the old directory and its volumes
   (`docker volume ls`).

**Going back**: take the entry out of the host's inventory (so no run
redeploys it), then `sudo docker compose up -d --remove-orphans` in the
hand-built stack's directory. With the same project name, that replaces the
new stack's containers; the networks are not touched.

## Afterwards

- **Updates**: Renovate keeps `main` current. A merged change reaches both
  hosts at the next daily run, or at once with `infra-run sync <host>`.
- **A setting**: change the host's `env` in the inventory and sync. A changed
  `.env` changes Traefik's container configuration, so the sync recreates it.
- **A dynamic configuration file** (`traefik/dynamic/*.yaml`): Traefik
  reloads it as soon as the sync puts it in place, without a restart.
- **A new application**: [adding-a-service.md](adding-a-service.md).
