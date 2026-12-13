# Load Balanced Example

This example runs the [Load Balanced architecture](https://voxpupuli.org/docs/arch_load_balanced/) in containers, with one directory for each kind of host:

| Host | Directory | What runs there |
| --- | --- | --- |
| Primary server | [single_server](../single_server) | The CA, OpenVoxDB, PostgreSQL, Puppetboard, HDM and the webhook |
| Each compiler | [compiler](compiler) | An OpenVox Server without a CA, and a webhook |
| Load balancer | [loadbalancer](loadbalancer) | HAProxy |

Compose does not connect hosts.
Start each directory on its own host; they find each other by DNS name.

The compilers are redundant: agents get their catalogs while one of them is down.
The primary server and the load balancer are single hosts.
Foreman and the monitoring stack from the architecture page are not included.

## Set it up

1. On the primary server, start [single_server](../single_server/README.md) with the values from its section "Compilers on other hosts".
2. On each compiler host, follow the [compiler](compiler/README.md) README.
3. On the load balancer, follow the [loadbalancer](loadbalancer/README.md) README.
4. On each node, set `server` in `puppet.conf` to the load balancer's name and `ca_server` to the primary server's name.

To add a compiler later, add its name to `OPENVOXDB_EXTRA_CERTNAMES` on the primary server, start it, and add it to `haproxy/compilers.cfg` on the load balancer.

## Podman

The commands in the READMEs use Docker.
The compiler and the load balancer also run with Podman: use `podman compose` in place of `docker compose`.
[Podman](../single_server/README.md#podman) in the single_server README has the details, among them what a host needs to start its containers again after a reboot.
