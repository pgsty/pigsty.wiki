## Index

| ID  | Name                                                            | Section                               | Type        | Level | Comment                                                        |
|-----|-----------------------------------------------------------------|---------------------------------------|-------------|-------|----------------------------------------------------------------|
| 190 | [`dcs_name`](#dcs_name)                                         | [`DCS`](#dcs)                         | string      | G     | dcs cluster name                                               |
| 191 | [`dcs_servers`](#dcs_servers)                                   | [`DCS`](#dcs)                         | dict        | G     | dcs server dict                                                |
| 192 | [`dcs_registry`](#dcs_registry)                                 | [`DCS`](#dcs)                         | enum        | G     | Registration Services                                          |
| 193 | [`dcs_gid`](#dcs_gid)                                           | [`DCS`](#dcs)                         | int         | G     | gid for consul/etcd users                                      |
| 194 | [`dcs_ssl_enabled`](#dcs_ssl_enabled)                           | [`DCS`](#dcs)                         | bool        | G     | secure dcs communications with ssl?                            |
| 195 | [`dcs_safeguard`](#dcs_safeguard)                               | [`DCS`](#dcs)                         | bool        | C/A   | avoid dcs remove at all                                        |
| 196 | [`dcs_clean`](#dcs_clean)                                       | [`DCS`](#dcs)                         | bool        | C/A   | purge dcs during init?                                         |
| 201 | [`consul_enabled`](#consul_enabled)                             | [`CONSUL`](#consul)                   | bool        | G     | enable consul servers/agents                                   |
| 202 | [`consul_data_dir`](#consul_data_dir)                           | [`CONSUL`](#consul)                   | string      | G     | consul data dir path                                           |
| 210 | [`etcd_enabled`](#etcd_enabled)                                 | [`ETCD`](#etcd)                       | bool        | G     | enable etcd servers/clients                                    |
| 211 | [`etcd_data_dir`](#etcd_data_dir)                               | [`ETCD`](#etcd)                       | string      | G     | etcd data dir path                                             |



----------------

## `ETCD`

Distributed Configuration Store (DCS) is a distributed, highly available meta-database that provides HA consensus and service discovery.

Pigsty supports Consul & ETCD as DCS. Use [`dcs_registry`](#dcs_registry) to specify where to register service,

Availability of Consul/ETCD is critical for postgres HA. Special care needs to be taken when using the DCS service in a production env.
Availability of DCS itself is achieved through multiple peers. For example, a 3-node DCS cluster allows up to one node to fail, while a 5-node DCS cluster allows 2 nodes to fail.
In a large-scale production env, it is recommended to use at least 3~5 DCS Servers.
The DCS servers used by Pigsty are specified by the parameter [`dcs_servers`](#dcs_servers), either by using an existing external DCS server cluster or by deploying DCS Servers using nodes managed by Pigsty itself.

By default, Pigsty deploys setup DCS services when nodes are included in management ([`nodes.yml`](playbook.md#nodes#nodes)), and if the current node is defined in [`dcs_servers`](#dcs_servers), the node will be initialized as a DCS Server.
Pigsty deploys a single node DCS Server on the meta node itself by default. You can use any node as DCS Servers.  Before deploying any HA Postgres Cluster, you should ensure that all DCS Servers have been initialized. (Which is done during `nodes.yml`)


the type of DCS used by [`pg_dcs_type`](#pg_dcs_type) and the location of the service registration by


### `dcs_name`

DCS cluster name, type: `string`, level: G, default value: `"pigsty"`.

Represents the data center name in Consul, and used as initial cluster token in Etcd.



### `dcs_servers`

DCS Server, type: `dict`, level: G, default value:

```yaml
dcs_servers:
  meta-1: 10.10.10.10      # Deploy a single DCS Server on the meta node by default
  # meta-2: 10.10.10.11
  # meta-3: 10.10.10.12 
```

Key is the DCS server instance name, and Value is the server IP address.
By default, Pigsty will configure the DCS service for the node in the [node initialization](playbook.md#nodes#nodes) playbook, which defaults to Consul.

You can use an external DCS server and fill in the addresses of all external DCS Servers. Otherwise, Pigsty will deploy a single instance DCS Server on the meta node (`10.10.10.10` placeholder) by default.
If the current node is defined in [`dcs_servers`](#dcs_servers), i.e., the IP address matches any Value, the node will be initialized as a DCS Server, and its Key will be used as a Consul Server.



### `dcs_gid`

gid for consul/etcd users , type: `int`, level: G, default value: `910`.




### `dcs_ssl_enabled`

secure dcs communications with ssl? type: `bool`, level: G, default value: `false`.

Assure that any running consul instance will not be purged by any [`nodes`](playbook.md#nodes) playbook., level: C/A, default: `false`




### `dcs_registry`

Where to register service, type: `enum`, level: G, default value: `"consul"`.

* `none`: No service registration is performed (`none` will disable [`prometheus_sd_method`](#prometheus_sd_method) = consul ).
* `consul`: Registering services to Consul.
* `etcd`: Registering services into Etcd (not supported yet).



### `dcs_safeguard`

Assure that any running consul instance will not be purged by any [`nodes`](playbook.md#nodes) playbook., level: C/A, default: `false`

Check [SafeGuard](playbook.md#nodes#SafeGuard) for details.




### `dcs_clean`

Remove existing consul during node init? level: C/A, default: `false`

This allows the removal of any running consul instance during [`nodes.yml`](playbook.md#nodes#nodes), which makes it a true idempotent playbook.

It's a dangerous option so you'd better disable it by default and use it with `-e` CLI args.

> This parameter not working when [`dcs_safeguard`](#dcs_safeguard) is set to `true`





----------------

## `CONSUL`

Consul is used for service mesh, traffic control, health check, service registry, service discovery & consensus.


### `consul_enabled`

Enable consul: `bool`, level: G, default value: `true`.

Setup consul servers & agents on all nodes.


### `consul_data_dir`

Consul data directory, type: `string`, level: G, default value: `"/data/consul"`.





----------------

## `ETCD`

ETCD is used for HA PostgreSQL Leader election, alternative to Consul.

### `etcd_enabled`

Enable etcd: `bool`, level: G, default value: `true`.

Setup etcd servers on nodes in [`dcs_servers`](#dcs_servers), and write credential to all client nodes.


### `etcd_data_dir`

ETCD data directory, type: `string`, level: G, default value: `"/etcd/consul"`.






