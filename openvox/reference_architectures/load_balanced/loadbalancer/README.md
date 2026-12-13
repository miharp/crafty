# Load balancer

This directory runs HAProxy in front of the [compilers](../compiler) of the [Load Balanced architecture](https://voxpupuli.org/docs/arch_load_balanced/).

It passes TLS through to the compilers, so it holds no key, and the compilers see each agent's certificate.
A compiler is in the pool while its status endpoint answers, and each request goes to the compiler with the fewest open connections.

This host's DNS name is the `LOAD_BALANCER_FQDN` in every compiler's `.env`: agents use it as `server`, and the compilers' certificates carry it.

It is one load balancer, so agents get no catalog while it is down.

## Prepare

Run the commands on the load balancer's host, in this directory: `compose.yaml` mounts `haproxy/` from it, so a Docker context or a remote Podman connection does not work.

List the compilers:

```shell
cp haproxy/compilers.cfg.example haproxy/compilers.cfg
```

HAProxy checks each compiler's certificate against the OpenVox CA.
Fetch the CA certificate from the primary server:

```shell
curl -k https://<PRIMARY_FQDN>:8140/puppet-ca/v1/certificate/ca -o haproxy/ca.pem
```

`-k` is needed because this certificate is what would verify the connection.
To change the published port, copy `.env.example` to `.env`.

## Start

```shell
docker compose up -d
docker compose logs loadbalancer
```

The log has a line for each compiler's health check, and later for each one that leaves or joins the pool.

## Change the compilers

Edit `haproxy/compilers.cfg`, then reload HAProxy, which keeps open connections:

```shell
docker compose kill -s HUP loadbalancer
```

HAProxy looks up the compilers' addresses when it starts or reloads.
Reload it as well when a compiler's address changes.

## Test it

[Testing failover](https://docs.openvoxproject.org/openvox-server/latest/scaling_puppet_server.html#testing-failover) in the OpenVox Server documentation has the steps.
Stop a compiler with `docker compose stop compiler` on its host.
