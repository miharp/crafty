# Compiler

This directory runs one compiler of the [Load Balanced architecture](https://voxpupuli.org/docs/arch_load_balanced/).
Use it on each compiler host.
Run the commands on that host, in this directory: `compose.yaml` mounts files from it, so a Docker context or a remote Podman connection does not work.
The primary server, which has the CA and OpenVoxDB, is the [single_server](../../single_server) example.

- `compiler`: OpenVox Server without a CA. It stores facts, catalogs and reports in OpenVoxDB on the primary server.
- `webhook` and `proxy` (profile `webhook`): deploy the control repository on this host when your Git server calls, with NGINX for TLS.

Agents reach the compilers through the [load balancer](../loadbalancer).

Compilers add capacity, and agents keep getting catalogs while one of them is down.
The primary server is still a single host: while it is down no certificate is signed and nothing reaches OpenVoxDB.

## Prepare

On the primary server, set the three values from [Compilers on other hosts](../../single_server/README.md#compilers-on-other-hosts), with this compiler's name in `OPENVOXDB_EXTRA_CERTNAMES`.

This host has to resolve the primary server's name, and the load balancer has to resolve this host's name.

Copy `.env.example` to `.env` and fill it in:

```shell
cp .env.example .env
chmod 600 .env
```

`COMPILER_FQDN` becomes the compiler's certname.
`PRIMARY_ADDRESS` is the primary server's IP address.
OpenVoxDB's certificate carries only the name `openvoxdb`, so the compiler gets a hosts entry that points this name at the primary server.

## Start

```shell
docker compose up -d
```

The compiler asks the CA for a certificate and waits.
Sign it on the primary server:

```shell
docker compose exec openvoxserver puppetserver ca sign --certname <COMPILER_FQDN>
```

The compiler answers on port 8140 about a minute later.
Add it to `haproxy/compilers.cfg` on the [load balancer](../loadbalancer/README.md#change-the-compilers) then.

## Test the compiler

The `test` profile has an agent in a container that uses this compiler directly:

```shell
docker compose --profile test run --rm testing
```

It asks for a certificate named `test-<COMPILER_FQDN>` and waits until you sign it on the primary server.
Its output names the compiler, `Catalog compiled by <COMPILER_FQDN>`, and its report shows in Puppetboard on the primary server.

## Agents

On a node, set `server` in `puppet.conf` to the load balancer's name and `ca_server` to the primary server's name.

## Deploy code

Every compiler needs the same code as the primary server.
Set `PUPPET_CONTROL_REPO`, `WEBHOOK_USER` and `WEBHOOK_PASSWORD` in `.env`.
Put a TLS certificate for this host and its key in `proxy/secrets/` as `cert.pem` and `key.pem`, then start the profile:

```shell
docker compose --profile webhook up -d
```

It deploys every branch once at start.
In your Git server, add a webhook for `https://<COMPILER_FQDN>:4000/api/v1/r10k/environment` next to the primary server's.
Each host deploys on its own, so for a moment after a push the compilers can hold different code.

Once the profile is in use, name it in every later `docker compose up` as well, or set `COMPOSE_PROFILES=webhook` in `.env`.
The webhook waits for the compiler, so on a compiler without a certificate `docker compose up -d` then returns only after you have signed its request on the primary server.

## Operations

### Sizing

The image starts the compiler with a 1 GB heap and one JRuby instance.
`compose.yaml` has the settings as comments.
The [tuning guide](https://docs.openvoxproject.org/openvox-server/latest/tuning_guide.html) explains how to choose the values.

### Replace or remove a compiler

Nothing on a compiler needs a backup.
To build it again, take it out of the load balancer, remove what is left of it and revoke its certificate on the primary server:

```shell
./clean.sh
```

```shell
docker compose exec openvoxserver puppetserver ca clean --certname <COMPILER_FQDN>
```

Then follow [Start](#start).
To remove a compiler for good, stop there and take its name out of `OPENVOXDB_EXTRA_CERTNAMES` on the primary server.

### Upgrade

Upgrade the primary server first, then one compiler at a time.
Change the image tag in `compose.yaml`, then:

```shell
docker compose pull
docker compose up -d
```
