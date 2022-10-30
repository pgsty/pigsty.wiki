**Pigsty treats Infra & Database as Code.** You can describe the infrastructure & database clusters through a declarative interface. All your essential work is to describe your need in the [inventory](#inventory), then materialize it with a simple idempotent playbook.


## Inventory

Each pigsty deployment has a corresponding config **inventory**. It could be stored in a local git-managed file in [YAML](https://docs.ansible.com/ansible/2.9/user_guide/playbooks_variables.html) format or dynamically generated from [CMDB](https://docs.ansible.com/ansible/2.9/user_guide/intro_dynamic_inventory.html) or any ansible compatible format. Pigsty uses a monolith YAML config file as the default config inventory, which is [`pigsty.yml`](https://github.com/Vonng/pigsty/blob/master/pigsty.yml),  [located](https://github.com/Vonng/pigsty/blob/master/ansible.cfg#L3) in the pigsty home directory.

The inventory consists of two parts: **global vars** & multiple **group definitions**. You can define new clusters with inventory groups: `all.children[array]`. And describe infra and set global default parameters for clusters with global vars: `all.vars[object]`. Which may look like this:

```yaml
all:                # Top-level object: all
  vars: {...}       # Global Parameters
  children:         # Group Definitions
    meta:           # Group Definition: 'meta'
      hosts: {...}  # Group membership for 'meta'
      vars:  {...}  # Group Parameters for 'meta'
    pg-meta: {...}  # Group Definition: 'pg-meta'
    pg-test: {...}  # Group Definition: 'pg-test'
    ...
```



## Cluster

Each group may represent a cluster, which could be a node cluster, PostgreSQL cluster, or Redis cluster. They all use the same format: **group vars** & **hosts**. You can define cluster members with `all.children.<cls>.hosts[object]` and describe cluster with cluster parameters in `all.children.<cls>.vars[object]`. Here is an example of 3 nodes PostgreSQL HA cluster named `pg-test`:

```yaml
pg-test:   # Group Name
  vars:    # Group Vars (Cluster Parameters)
    pg_cluster: pg-test
  hosts:   # Group Host (Cluster Membership)
    10.10.10.11: { pg_seq: 1, pg_role: primary } # Host1
    10.10.10.12: { pg_seq: 2, pg_role: replica } # Host2
    10.10.10.13: { pg_seq: 3, pg_role: offline } # Host3
```

You can also define parameters for a specific host, as known as **host vars**. It will override group vars and global vars. Which is usually used for assigning identities to nodes & database instances.



## Parameter

Global vars, Group vars, and Host vars are dict objects consisting of a series of K-V pairs. Each pair is a named **Parameter** consisting of a string name as the key and a value of one of five types:  boolean, string, number, array, or object. Check parameter reference for detailed syntax & semantics.

Every parameter has a proper default value except for mandatory **IDENTITY PARAMETERS**; they are used as identifiers and must be set explicitly, such as `pg_cluster`, `pg_role,` and `pg_seq`.

Parameters can be specified & overridden with the following precedence.

```bash
Playbook Args  >  Host Vars  >  Group Vars  >  Global Vars  >  Defaults
```

For examples:

* Force removing existing databases with Playbook CLI Args `-e pg_clean=true`
* Override an instance role with Instance Level Parameter `pg_role` on Host Vars
* Override a cluster name with Cluster Level Parameter `pg_cluster` on Group Vars.
* Specify global NTP servers with Global Parameter `node_ntp_servers` on Global Vars
* If no `pg_version` is set, it will use the default value from role implementation



## Category

Pigsty contains 200+ parameters divided into four major categories: [INFRA](v-infra.md), [NODES](Parameter#nodes), [PGSQL](v-pgsql.md), and [REDIS](Parameter#redis).

| Category                      | Section                                                   | Description                        | Count |
|-------------------------------|-----------------------------------------------------------|------------------------------------|:-----:|
| [`INFRA`](Parameter#infra) | [`META`](Parameter#META)                               | Metadata of deployment             |   4   |
| [`INFRA`](Parameter#infra) | [`CONNECT`](Parameter#CONNECT)                         | Connection parameters              |   1   |
| [`INFRA`](Parameter#infra) | [`REPO`](Parameter#REPO)                               | Local source infra                 |   7   |
| [`INFRA`](Parameter#infra) | [`CA`](Parameter#CA)                                   | Public-Private Key Infra           |   5   |
| [`INFRA`](Parameter#infra) | [`NGINX`](Parameter#NGINX)                             | Nginx Web Server                   |   5   |
| [`INFRA`](Parameter#infra) | [`NAMESERVER`](Parameter#NAMESERVER)                   | DNS Server                         |   2   |
| [`INFRA`](Parameter#infra) | [`PROMETHEUS`](Parameter#PROMETHEUS)                   | Monitoring Time Series Database    |   8   |
| [`INFRA`](Parameter#infra) | [`EXPORTER`](Parameter#EXPORTER)                       | Universal Exporter Config          |   3   |
| [`INFRA`](Parameter#infra) | [`GRAFANA`](Parameter#GRAFANA)                         | Grafana Visualization Platform     |   9   |
| [`INFRA`](Parameter#infra) | [`LOKI`](Parameter#LOKI)                               | Loki log collection platform       |   6   |
| [`INFRA`](Parameter#infra) | [`DCS`](Parameter#DCS)                                 | Distributed Config Storage Meta DB |   7   |
| [`NODES`](Parameter#nodes) | [`NODE_IDENTITY`](Parameter#NODE_IDENTITY)             | Node identity parameters           |   5   |
| [`NODES`](Parameter#nodes) | [`NODE_DNS`](Parameter#NODE_DNS)                       | Node Domain Name Resolution        |   5   |
| [`NODES`](Parameter#nodes) | [`NODE_REPO`](Parameter#NODE_REPO)                     | Node Upstream Repo                 |   3   |
| [`NODES`](Parameter#nodes) | [`NODE_PACKAGE`](Parameter#NODE_PACKAGE)               | Node Packages                      |   4   |
| [`NODES`](Parameter#nodes) | [`NODE_KERNEL_MODULES`](Parameter#NODE_KERNEL_MODULES) | Node Kernel Module                 |   1   |
| [`NODES`](Parameter#nodes) | [`NODE_TUNE`](Parameter#NODE_TUNE)                     | Node parameter tuning              |   9   |
| [`NODES`](Parameter#nodes) | [`NODE_ADMIN`](Parameter#NODE_ADMIN)                   | Node Admin User                    |   7   |
| [`NODES`](Parameter#nodes) | [`NODE_TIME`](Parameter#NODE_TIME)                     | Node time zone and time sync       |   6   |
| [`NODES`](Parameter#nodes) | [`DOCKER`](Parameter#DOCKER)                           | Docker daemon on node              |   4   |
| [`NODES`](Parameter#nodes) | [`NODE_EXPORTER`](Parameter#NODE_EXPORTER)             | Node Indicator Exposer             |   3   |
| [`NODES`](Parameter#nodes) | [`PROMTAIL`](Parameter#PROMTAIL)                       | Log collection component           |   5   |
| [`PGSQL`](Parameter#pgsql) | [`PG_IDENTITY`](Parameter#PG_IDENTITY)                 | PGSQL Identity Parameters          |  13   |
| [`PGSQL`](Parameter#pgsql) | [`PG_BUSINESS`](Parameter#PG_BUSINESS)                 | PGSQL Business Object Definition   |  11   |
| [`PGSQL`](Parameter#pgsql) | [`PG_INSTALL`](Parameter#PG_INSTALL)                   | PGSQL Installation                 |  12   |
| [`PGSQL`](Parameter#pgsql) | [`PG_BOOTSTRAP`](Parameter#PG_BOOTSTRAP)               | PGSQL Cluster Initialization       |  38   |
| [`PGSQL`](Parameter#pgsql) | [`PG_PROVISION`](Parameter#PG_PROVISION)               | PGSQL Cluster Provisioning         |   9   |
| [`PGSQL`](Parameter#pgsql) | [`PG_EXPORTER`](Parameter#PG_EXPORTER)                 | PGSQL Indicator Exposer            |  13   |
| [`PGSQL`](Parameter#pgsql) | [`PG_SERVICE`](Parameter#PG_SERVICE)                   | PGSQL Service Access               |  16   |
| [`REDIS`](Parameter#redis) | [`REDIS_IDENTITY`](Parameter#REDIS_IDENTITY)           | REDIS Identity Parameters          |   3   |
| [`REDIS`](Parameter#redis) | [`REDIS_PROVISION`](Parameter#REDIS_PROVISION)         | REDIS Cluster Provisioning         |  14   |
| [`REDIS`](Parameter#redis) | [`REDIS_EXPORTER`](Parameter#REDIS_EXPORTER)           | REDIS Indicator Exposer            |   3   |

Check [parameter](Parameter) for detailed usage.