# PGSQL Config


There are 7 secions and 97 pgsql parameters for describing a PostgreSQL cluster.

However only a few [identity](#pg_identity) and [business](#pg_business) parameters are required to define a Postgres cluster

| Section                         | Description                  | Count |
| ------------------------------- | ---------------------------- | :---: |
| [`PG_IDENTITY`](#PG_IDENTITY)   | PGSQL Identity Parameters    |  10   |
| [`PG_BUSINESS`](#PG_BUSINESS)   | PGSQL Business Definitions   |  11   |
| [`PG_INSTALL`](#PG_INSTALL)     | PGSQL Installation           |  10   |
| [`PG_BOOTSTRAP`](#PG_BOOTSTRAP) | PGSQL Cluster Initialization |  36   |
| [`PG_PROVISION`](#PG_PROVISION) | PGSQL Cluster Provisioning   |  10   |
| [`PG_BACKUP`](#PG_BACKUP)       | PGSQL Backup Configuration   |   4   |
| [`PG_VIP`](#PG_VIP)             | PGSQL Virtual IP             |   3   |
| [`PG_EXPORTER`](#PG_EXPORTER)   | PGSQL Indicator Exposer      |  13   |


| ID  | Name                                                            | Section                               | Type        | Level | Comment                                                           |
|-----|-----------------------------------------------------------------|---------------------------------------|-------------|-------|-------------------------------------------------------------------|
| 500 | [`pg_cluster`](#pg_cluster)                                     | [`PG_IDENTITY`](#pg_identity)         | string      | C     | pgsql cluster name, required identity parameter                   |
| 501 | [`pg_seq`](#pg_seq)                                             | [`PG_IDENTITY`](#pg_identity)         | int         | I     | pgsql instance seq number, required identity parameter            |
| 502 | [`pg_role`](#pg_role)                                           | [`PG_IDENTITY`](#pg_identity)         | enum        | I     | pgsql role, required, could be primary,replica,offline            |
| 503 | [`pg_instances`](#pg_instances)                                 | [`PG_IDENTITY`](#pg_identity)         | dict        | I     | define multiple pg instances on node in `{port:ins}` format       |
| 504 | [`pg_upstream`](#pg_upstream)                                   | [`PG_IDENTITY`](#pg_identity)         | ip          | I     | repl upstream ip addr for standby cluster or cascade replica      |
| 505 | [`pg_shard`](#pg_shard)                                         | [`PG_IDENTITY`](#pg_identity)         | string      | C     | pgsql shard name, optional identity for sharding clusters         |
| 506 | [`pg_sindex`](#pg_sindex)                                       | [`PG_IDENTITY`](#pg_identity)         | int         | C     | pgsql shard index, optional identity for sharding clusters        |
| 507 | [`gp_role`](#gp_role)                                           | [`PG_IDENTITY`](#pg_identity)         | enum        | C     | greenplum role of this cluster, could be master or segment        |
| 508 | [`pg_offline_query`](#pg_offline_query)                         | [`PG_IDENTITY`](#pg_identity)         | bool        | I     | set to true to enable offline query on this instance              |
| 509 | [`pg_weight`](#pg_weight)                                       | [`PG_IDENTITY`](#pg_identity)         | int         | I     | relative load balance weight in service, 100 by default, 0-255    |
| 510 | [`pg_users`](#pg_users)                                         | [`PG_BUSINESS`](#pg_business)         | user[]      | C     | postgres business users                                           |
| 511 | [`pg_databases`](#pg_databases)                                 | [`PG_BUSINESS`](#pg_business)         | database[]  | C     | postgres business databases                                       |
| 512 | [`pg_services`](#pg_services)                                   | [`PG_BUSINESS`](#pg_business)         | service[]   | C     | postgres business services                                        |
| 513 | [`pg_hba_rules`](#pg_hba_rules)                                 | [`PG_BUSINESS`](#pg_business)         | hba[]       | C     | business hba rules for postgres                                   |
| 514 | [`pgb_hba_rules`](#pgb_hba_rules)                               | [`PG_BUSINESS`](#pg_business)         | hba[]       | C     | business hba rules for pgbouncer                                  |
| 515 | [`pg_replication_username`](#pg_replication_username)           | [`PG_BUSINESS`](#pg_business)         | string      | G     | postgres replication username, `replicator` by default            |
| 516 | [`pg_replication_password`](#pg_replication_password)           | [`PG_BUSINESS`](#pg_business)         | string      | G     | postgres replication password, `DBUser.Replicator` by default     |
| 517 | [`pg_admin_username`](#pg_admin_username)                       | [`PG_BUSINESS`](#pg_business)         | string      | G     | postgres admin username, `dbuser_dba` by default                  |
| 518 | [`pg_admin_password`](#pg_admin_password)                       | [`PG_BUSINESS`](#pg_business)         | string      | G     | postgres admin password in plain text, `DBUser.DBA` by default    |
| 519 | [`pg_monitor_username`](#pg_monitor_username)                   | [`PG_BUSINESS`](#pg_business)         | string      | G     | postgres monitor username, `dbuser_monitor` by default            |
| 520 | [`pg_monitor_password`](#pg_monitor_password)                   | [`PG_BUSINESS`](#pg_business)         | string      | G     | postgres monitor password, `DBUser.Monitor` by default            |
| 521 | [`pg_dbsu`](#pg_dbsu)                                           | [`PG_INSTALL`](#pg_install)           | string      | C     | os dbsu name, postgres by default, better not change it           |
| 522 | [`pg_dbsu_uid`](#pg_dbsu_uid)                                   | [`PG_INSTALL`](#pg_install)           | int         | C     | os dbsu uid and gid, 26 for default postgres users and groups     |
| 523 | [`pg_dbsu_sudo`](#pg_dbsu_sudo)                                 | [`PG_INSTALL`](#pg_install)           | enum        | C     | dbsu sudo privilege, none,limit,all,nopass. limit by default      |
| 524 | [`pg_dbsu_home`](#pg_dbsu_home)                                 | [`PG_INSTALL`](#pg_install)           | path        | C     | postgresql home directory, `/var/lib/pgsql` by default            |
| 525 | [`pg_dbsu_ssh_exchange`](#pg_dbsu_ssh_exchange)                 | [`PG_INSTALL`](#pg_install)           | bool        | C     | exchange postgres dbsu ssh key among same pgsql cluster           |
| 526 | [`pg_version`](#pg_version)                                     | [`PG_INSTALL`](#pg_install)           | int         | C     | postgres major version to be installed, 15 by default             |
| 527 | [`pg_bin_dir`](#pg_bin_dir)                                     | [`PG_INSTALL`](#pg_install)           | path        | C     | postgres binary dir, `/usr/pgsql/bin` by default                  |
| 528 | [`pg_log_dir`](#pg_log_dir)                                     | [`PG_INSTALL`](#pg_install)           | path        | C     | postgres log dir, `/pg/log/postgres` by default                   |
| 529 | [`pg_packages`](#pg_packages)                                   | [`PG_INSTALL`](#pg_install)           | string[]    | C     | pg packages to be installed, `${pg_version}` will be replaced     |
| 530 | [`pg_extensions`](#pg_extensions)                               | [`PG_INSTALL`](#pg_install)           | string[]    | C     | pg extensions to be installed, `${pg_version}` will be replaced   |
| 540 | [`pg_safeguard`](#pg_safeguard)                                 | [`PG_BOOTSTRAP`](#pg_bootstrap)       | bool        | G/C/A | prevent purging running postgres instance? false by default       |
| 541 | [`pg_clean`](#pg_clean)                                         | [`PG_BOOTSTRAP`](#pg_bootstrap)       | bool        | G/C/A | purging existing postgres during pgsql init? true by default      |
| 542 | [`pg_data`](#pg_data)                                           | [`PG_BOOTSTRAP`](#pg_bootstrap)       | path        | C     | postgres data directory, `/pg/data` by default                    |
| 543 | [`pg_fs_main`](#pg_fs_main)                                     | [`PG_BOOTSTRAP`](#pg_bootstrap)       | path        | C     | mountpoint/path for postgres main data, `/data` by default        |
| 544 | [`pg_fs_bkup`](#pg_fs_bkup)                                     | [`PG_BOOTSTRAP`](#pg_bootstrap)       | path        | C     | mountpoint/path for pg backup data, `data/backup` by default      |
| 545 | [`pg_storage_type`](#pg_storage_type)                           | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | storage type for pg main data, SSD,HDD, `SSD` by default          |
| 546 | [`pg_dummy_filesize`](#pg_dummy_filesize)                       | [`PG_BOOTSTRAP`](#pg_bootstrap)       | size        | C     | size of `/pg/dummy`, which hold some space for emergency use      |
| 547 | [`pg_listen`](#pg_listen)                                       | [`PG_BOOTSTRAP`](#pg_bootstrap)       | ip          | C     | postgres listen address, `0.0.0.0` (all ipv4 addr) by default     |
| 548 | [`pg_port`](#pg_port)                                           | [`PG_BOOTSTRAP`](#pg_bootstrap)       | int         | C     | postgres listen port, 5432 by default                             |
| 549 | [`pg_localhost`](#pg_localhost)                                 | [`PG_BOOTSTRAP`](#pg_bootstrap)       | path        | C     | postgres unix socket dir for localhost connection                 |
| 550 | [`pg_namespace`](#pg_namespace)                                 | [`PG_BOOTSTRAP`](#pg_bootstrap)       | path        | C     | top level key namespace in etcd, used by patroni & vip            |
| 551 | [`patroni_enabled`](#patroni_enabled)                           | [`PG_BOOTSTRAP`](#pg_bootstrap)       | bool        | C     | if disabled, no postgres cluster will be created during init      |
| 552 | [`patroni_mode`](#patroni_mode)                                 | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | patroni working mode: default,pause,remove                        |
| 553 | [`patroni_port`](#patroni_port)                                 | [`PG_BOOTSTRAP`](#pg_bootstrap)       | int         | C     | patroni listen port, 8008 by default                              |
| 554 | [`patroni_log_dir`](#patroni_log_dir)                           | [`PG_BOOTSTRAP`](#pg_bootstrap)       | path        | C     | patroni log dir, `/pg/log/patroni` by default                     |
| 555 | [`patroni_ssl_enabled`](#patroni_ssl_enabled)                   | [`PG_BOOTSTRAP`](#pg_bootstrap)       | bool        | C     | secure patroni RestAPI communications with SSL?                   |
| 556 | [`patroni_watchdog_mode`](#patroni_watchdog_mode)               | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | patroni watchdog: automatic,required,off. automatic by default    |
| 557 | [`patroni_username`](#patroni_username)                         | [`PG_BOOTSTRAP`](#pg_bootstrap)       | string      | C     | patroni restapi username, `postgres` by default                   |
| 558 | [`patroni_password`](#patroni_password)                         | [`PG_BOOTSTRAP`](#pg_bootstrap)       | string      | C     | patroni restapi password, `Patroni.API` by default                |
| 559 | [`pg_conf`](#pg_conf)                                           | [`PG_BOOTSTRAP`](#pg_bootstrap)       | string      | C     | config template: oltp,olap,crit,tiny. `oltp.yml` by default       |
| 560 | [`pg_rto`](#pg_rto)                                             | [`PG_BOOTSTRAP`](#pg_bootstrap)       | int         | C     | recovery time objective in seconds,  `30s` by default             |
| 561 | [`pg_rpo`](#pg_rpo)                                             | [`PG_BOOTSTRAP`](#pg_bootstrap)       | int         | C     | recovery point objective in bytes, `1MiB`  at most by default     |
| 562 | [`pg_libs`](#pg_libs)                                           | [`PG_BOOTSTRAP`](#pg_bootstrap)       | string      | C     | preloaded libraries, `pg_stat_statements,auto_explain` by default |
| 563 | [`pg_delay`](#pg_delay)                                         | [`PG_BOOTSTRAP`](#pg_bootstrap)       | interval    | I     | replication apply delay for standby cluster leader                |
| 564 | [`pg_checksum`](#pg_checksum)                                   | [`PG_BOOTSTRAP`](#pg_bootstrap)       | bool        | C     | enable data checksum for postgres cluster?                        |
| 565 | [`pg_pwd_enc`](#pg_pwd_enc)                                     | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | passwords encryption algorithm: md5,scram-sha-256. sha by default |
| 566 | [`pg_encoding`](#pg_encoding)                                   | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | database cluster encoding, `UTF8` by default                      |
| 567 | [`pg_locale`](#pg_locale)                                       | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | database cluster local, `C` by default                            |
| 568 | [`pg_lc_collate`](#pg_lc_collate)                               | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | database cluster collate, `C` by default                          |
| 569 | [`pg_lc_ctype`](#pg_lc_ctype)                                   | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | database character type, `en_US.UTF8` by default                  |
| 570 | [`pgbouncer_enabled`](#pgbouncer_enabled)                       | [`PG_BOOTSTRAP`](#pg_bootstrap)       | bool        | C     | if disabled, pgbouncer will not be launched on pgsql host         |
| 571 | [`pgbouncer_port`](#pgbouncer_port)                             | [`PG_BOOTSTRAP`](#pg_bootstrap)       | int         | C     | pgbouncer listen port, 6432 by default                            |
| 572 | [`pgbouncer_log_dir`](#pgbouncer_log_dir)                       | [`PG_BOOTSTRAP`](#pg_bootstrap)       | path        | C     | pgbouncer log dir, `/pg/log/pgbouncer` by default                 |
| 573 | [`pgbouncer_auth_query`](#pgbouncer_auth_query)                 | [`PG_BOOTSTRAP`](#pg_bootstrap)       | bool        | C     | query postgres to retrieve unlisted business users?               |
| 574 | [`pgbouncer_poolmode`](#pgbouncer_poolmode)                     | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | pooling mode: transaction,session,statement xact by default       |
| 575 | [`pgbouncer_sslmode`](#pgbouncer_sslmode)                       | [`PG_BOOTSTRAP`](#pg_bootstrap)       | enum        | C     | pgbouncer client ssl mode, disable by default                     |
| 580 | [`pg_provision`](#pg_provision)                                 | [`PG_PROVISION`](#pg_provision)       | bool        | C     | provision postgres cluster after bootstrap                        |
| 581 | [`pg_init`](#pg_init)                                           | [`PG_PROVISION`](#pg_provision)       | string      | C     | provision init script for cluster template, `pg-init` by default  |
| 582 | [`pg_default_roles`](#pg_default_roles)                         | [`PG_PROVISION`](#pg_provision)       | role[]      | G/C   | default roles and users in postgres cluster                       |
| 583 | [`pg_default_privilegs`](#pg_default_privilegs)                 | [`PG_PROVISION`](#pg_provision)       | string[]    | G/C   | default privileges when created by admin user                     |
| 584 | [`pg_default_schemas`](#pg_default_schemas)                     | [`PG_PROVISION`](#pg_provision)       | extension[] | G/C   | default schemas to be created, array of schema name               |
| 585 | [`pg_default_extensions`](#pg_default_extensions)               | [`PG_PROVISION`](#pg_provision)       | extension[] | G/C   | default extensions to be created, array of `{name[,schema]}`      |
| 586 | [`pg_reload`](#pg_reload)                                       | [`PG_PROVISION`](#pg_provision)       | bool        | A     | reload postgres after hba changes                                 |
| 587 | [`pg_default_hba_rules`](#pg_hba_rules)                         | [`PG_PROVISION`](#pg_provision)       | hba[]       | G/C   | postgres default host-based authentication rules                  |
| 588 | [`pgb_default_hba_rules`](#pgbouncer_hba_rules)                 | [`PG_PROVISION`](#pg_provision)       | hba[]       | G/C   | pgbouncer default host-based authentication rules                 |
| 589 | [`pg_default_services`](#pg_default_services)                   | [`PG_PROVISION`](#pg_provision)       | service[]   | G/C   | postgres default service definitions                              |
| 590 | [`pgbackrest_enabled`](#pgbackrest_enabled)                     | [`PG_BACKUP`](#pg_backup)             | bool        | C     | enable pgbackrest on pgsql host?                                  |
| 591 | [`pgbackrest_clean`](#pgbackrest_clean)                         | [`PG_BACKUP`](#pg_backup)             | bool        | C     | remove existing pgbackrest data during init?                      |
| 592 | [`pgbackrest_log_dir`](#pgbackrest_log_dir)                     | [`PG_BACKUP`](#pg_backup)             | path        | C     | pgbackrest log dir, `/pg/log/pgbackrest` by default               |
| 593 | [`pgbackrest_repo`](#pgbackrest_repo)                           | [`PG_BACKUP`](#pg_backup)             | string      | C     | pgbackrest backup repo config, local repo on primary by default   |
| 600 | [`pg_vip_enabled`](#pg_vip_enabled)                             | [`PG_VIP`](#pg_vip)                   | bool        | C     | enable a l2 vip for pgsql primary? false by default               |
| 601 | [`pg_vip_address`](#pg_vip_address)                             | [`PG_VIP`](#pg_vip)                   | cidr4       | C     | vip address in `<ipv4>/<mask>` format, require if vip is enabled  |
| 602 | [`pg_vip_interface`](#pg_vip_interface)                         | [`PG_VIP`](#pg_vip)                   | string      | C/I   | vip network interface to listen, eth0 by default                  |
| 610 | [`pg_exporter_enabled`](#pg_exporter_enabled)                   | [`PG_EXPORTER`](#pg_exporter)         | bool        | C     | enable pg_exporter on pgsql hosts?                                |
| 611 | [`pg_exporter_config`](#pg_exporter_config)                     | [`PG_EXPORTER`](#pg_exporter)         | string      | C     | pg_exporter configuration file name                               |
| 612 | [`pg_exporter_port`](#pg_exporter_port)                         | [`PG_EXPORTER`](#pg_exporter)         | int         | C/I   | pg_exporter listen port, 9630 by default                          |
| 613 | [`pg_exporter_params`](#pg_exporter_params)                     | [`PG_EXPORTER`](#pg_exporter)         | string      | C/I   | extra url parameters for pg_exporter connstr                      |
| 614 | [`pg_exporter_url`](#pg_exporter_url)                           | [`PG_EXPORTER`](#pg_exporter)         | string      | C/I   | overwrite auto-generate pg connstr if specified                   |
| 615 | [`pg_exporter_auto_discovery`](#pg_exporter_auto_discovery)     | [`PG_EXPORTER`](#pg_exporter)         | bool        | C/I   | enable audo database discovery? enabled by default                |
| 616 | [`pg_exporter_exclude_database`](#pg_exporter_exclude_database) | [`PG_EXPORTER`](#pg_exporter)         | string      | C/I   | csv of database that WILL NOT be monitored during auto-discovery  |
| 617 | [`pg_exporter_include_database`](#pg_exporter_include_database) | [`PG_EXPORTER`](#pg_exporter)         | string      | C/I   | csv of database that WILL BE monitored during auto-discovery      |
| 618 | [`pg_exporter_options`](#pg_exporter_options)                   | [`PG_EXPORTER`](#pg_exporter)         | string      | C/I   | cli args and extra options for pg_exporter                        |
| 619 | [`pgbouncer_exporter_enabled`](#pgbouncer_exporter_enabled)     | [`PG_EXPORTER`](#pg_exporter)         | bool        | C/I   | enable pgbouncer_exporter on pgsql hosts?                         |
| 620 | [`pgbouncer_exporter_port`](#pgbouncer_exporter_port)           | [`PG_EXPORTER`](#pg_exporter)         | int         | C/I   | pgbouncer_exporter listen port, 9631 by default                   |
| 621 | [`pgbouncer_exporter_url`](#pgbouncer_exporter_url)             | [`PG_EXPORTER`](#pg_exporter)         | string      | C/I   | overwrite auto-generate pgbouncer connstr if specified            |
| 622 | [`pgbouncer_exporter_options`](#pgbouncer_exporter_options)     | [`PG_EXPORTER`](#pg_exporter)         | string      | C/I   | cli args and extra options for pgbouncer_exporter                 |




----------------

## `PG_IDENTITY`


[`pg_cluster`](#pg_cluster), [`pg_role`](#pg_role), [`pg_seq`](#pg_seq) are core **identity params**, which are **required** for any Postgres cluster, and must be explicitly specified. Here's an example:

```yaml
pg-test:
  hosts:
    10.10.10.11: {pg_seq: 1, pg_role: replica}
    10.10.10.12: {pg_seq: 2, pg_role: primary}
    10.10.10.13: {pg_seq: 3, pg_role: replica}
  vars:
    pg_cluster: pg-test
```

All other params can be inherited from the global config or the default config, but the identity params must be **explicitly specified** and **manually assigned**. The current PGSQL identity params are as follows:

|            Name             |   Type   | Level | Description                                            |
| :-------------------------: | :------: | :---: | ------------------------------------------------------ |
| [`pg_cluster`](#pg_cluster) | `string` | **C** | **PG database cluster name**                           |
|     [`pg_seq`](#pg_seq)     | `number` | **I** | **PG database ins serial number**                      |
|    [`pg_role`](#pg_role)    |  `enum`  | **I** | **PG database ins role**                               |
|   [`pg_shard`](#pg_shard)   | `string` | **C** | **PG database slice set cluster name** (placeholder)   |
|  [`pg_sindex`](#pg_sindex)  | `number` | **C** | **PG database slice set cluster number** (placeholder) |

* [`pg_cluster`](#pg_cluster): It identifies the name of the cluster, which is configured at the cluster level.
* [`pg_role`](#pg_role): Configured at the instance level, identifies the role of the ins. Only the `primary` role will be handled specially. If not filled in, the default is the `replica` role and the special `delayed` and `offline` roles.
* [`pg_seq`](#pg_seq): Used to identify the ins within the cluster, usually with an integer number incremented from 0 or 1, which is not changed once it is assigned.
* `{{ pg_cluster }}-{{ pg_seq }}` is used to uniquely identify the ins, i.e. `pg_instance`.
* `{{ pg_cluster }}-{{ pg_role }}` is used to identify the services within the cluster, i.e. `pg_service`.
* [`pg_shard`](#pg_shard) and [`pg_sindex`](#pg_sindex) are used for horizontally sharding clusters, reserved for Citus and Greenplum multicluster management.



### `pg_cluster`

pgsql cluster name, type: `string`, level: C, no default values. **required** identity parameter.

The cluster name will be used as the namespace for postgres related resources within that cluster. The naming needs to follow a specific naming pattern: `[a-z][a-z0-9-]*` to be compatible with the requirements of different constraints on the identity.



### `pg_seq`

PG ins serial number, type: `int`, level: I, no default value,  **mandatory parameter, must be provided by the user.**

A serial number of the database ins, unique within the **cluster**, is used to distinguish and identify different instances within the cluster, assigned starting from 0 or 1.




### `pg_role`

PG instance role, type: `enum`, level: I, no default,  **mandatory parameter, must be provided by the user.**

Roles for PG ins, default roles include   `primary`, `replica`, and `offline`.

* `primary`: Primary, there must be one and only one member of the cluster as `primary`.
* `replica`: Replica for carrying online read-only traffic.
* `offline`: Offline replica for taking on offline read-only traffic, such as statistical analysis/ETL/personal queries, etc.

**Identity params, required params, and instance-level params.**




### `pg_instances`

All PG instances on the current node, type: `{port:ins}`, level: I, default value:

This parameter can be used to describe when the node is deployed by more than one PG ins, such as Greenplum's Segments, or when using [monly mode](/en/docs/pgsql/deploy/monitor.md) to supervise existing ins.
[`pg_instances`](#pg_instances) is an array of objects with keys as ins ports and values as a dictionary whose contents can be parameters of any [`PGSQL`](/en/docs/pgsql/config) board, see [MatrixDB deploy](/en/docs/pgsql/matrixdb) for details.




### `pg_upstream`

The replicated upstream node of the instance, type: `string`, level: I, the default value is null.

Ins-level config entry with IP or hostname to indicate the upstream node for stream replication.

* When configuring this parameter for a replica, the IP filled in must be another node within the cluster. Instances will be stream replicated from that node, and this option can be used to build **cascaded replication**.

* When this parameter is configured for the primary of the cluster, it means that the entire cluster will run as a **Standby Cluster**, receiving changes from upstream nodes. The `primary` in the cluster will play the role of `standby leader`.

Using this parameter flexibly, you can build a standby cluster, complete the splitting of the sharded cluster, and realize the delayed cluster.




### `pg_shard`

Shard to which the PG cluster belongs (reserved), type: `string`, level: cluster, No default.

Only sharding clusters require this parameter to be set. When multiple clusters serve the same business in a horizontally sharded fashion, Pigsty refers to this group of clusters as a **Sharding Cluster**.

`pg_shard` is the name of the shard set cluster to which the cluster belongs. A shard set cluster can be specified with any name, but Pigsty recommends a meaningful naming pattern.

For example, a cluster participating in a sharded cluster can use the shard cluster name [`pg_shard`](#pg_shard) + `shard` + the cluster's shard number [`pg_sindex`](#pg_sindex) to form the cluster name:

```
shard:  test
pg-testshard1
pg-testshard2
pg-testshard3
pg-testshard4
```



### `pg_sindex`

PG cluster's slice number (reserved), type: `int`, level: C, no default.

The sharded cluster's slice number, used in conjunction with [pg_shard](#pg_shard) is usually assigned sequentially starting from 0 or 1. Only sharded clusters require this param to be set.




### `gp_role`

Current role of PG cluster in GP, type: `enum`, level: C, default value:

Greenplum/MatrixDB-specific to specify the role this PG cluster plays in a GP deployment. The optional values are :
* `master`: Facilitator Nodes
* `segment`: Data Nodes

**Identity parameter**, **cluster level parameter**, and **mandatory parameter** when deploying GPSQL.



### `pg_offline_query`

Allow offline queries, type: `bool`, level: I, default value: `false`.

When set to `true`, the user group `dbrole_offline` can connect to the ins and perform offline queries, regardless of the role of the current ins.

More practical for cases with a small number of ins (one primary & one replica), the user can mark the only replica as `pg_offline_query = true`, thus accepting ETL, slow queries with interactive access.




### `pg_weight`

The relative weight of the ins in load balancing, type: `int`, level: I, default value: `100`.

When adjusting the relative weight of an instance in service, this parameter can be modified at the instance level and applied to take effect as described in [SOP: Cluster Traffic Adjustment](/en/docs/pgsql/reference/sop).






----------------

## `PG_BUSINESS`

Users need to **focus on** this part of the parameters to declare their required database objects on behalf of the business.

Customized cluster templates: users, databases, services, privilege patterns.

* Business User Definition: [`pg_users`](#pg_users)
* Business Database Definition: [`pg_databases`](#pg_databases)
* Cluster Proprietary Services Definition: [`pg_services_extra`](#pg_services_extra)
* Cluster/ins specific HBA rules: [`pg_hba_rules_extra`](#pg_hba_rules_extra)
* Pgbounce specific HBA rules: [`pgbouncer_hba_rules_extra`](#pgbouncer_hba_rules_extra)

Special DB users, it is recommended to change these user passwords in the production env.

* PG Admin User: [`pg_admin_username`](#pg_admin_username) / [`pg_admin_password`](#pg_admin_password)
* PG Replication User:  [`pg_replication_username`](#pg_replication_username) / [`pg_replication_password`](#pg_replication_password)
* PG Monitor Users: [`pg_monitor_username`](#pg_monitor_username) / [`pg_monitor_password`](#pg_monitor_password)




### `pg_users`

Business user definition, type: `user[]`, level: C, default value is an empty array.

Used to define business users at the cluster level, each object in the array defines a [user or role](c-pgdbuser#users), a complete user definition is as follows:

```yaml
pg_users:                           # define business users/roles on this cluster, array of user definition
  - name: dbuser_meta               # REQUIRED, `name` is the only mandatory field of a user definition
    password: DBUser.Meta           # optional, password, can be a scram-sha-256 hash string or plain text
    login: true                     # optional, can log in, true by default  (new biz ROLE should be false)
    superuser: false                # optional, is superuser? false by default
    createdb: false                 # optional, can create database? false by default
    createrole: false               # optional, can create role? false by default
    inherit: true                   # optional, can this role use inherited privileges? true by default
    replication: false              # optional, can this role do replication? false by default
    bypassrls: false                # optional, can this role bypass row level security? false by default
    pgbouncer: true                 # optional, add this user to pgbouncer user-list? false by default (production user should be true explicitly)
    connlimit: -1                   # optional, user connection limit, default -1 disable limit
    expire_in: 3650                 # optional, now + n days when this role is expired (OVERWRITE expire_at)
    expire_at: '2030-12-31'         # optional, YYYY-MM-DD 'timestamp' when this role is expired  (OVERWRITTEN by expire_in)
    comment: pigsty admin user      # optional, comment string for this user/role
    roles: [dbrole_admin]           # optional, belonged roles. default roles are: dbrole_{admin,readonly,readwrite,offline}
    parameters: {}                  # optional, role level parameters with `ALTER ROLE SET`
    pool_mode: transaction          # optional, pgbouncer pool mode at user level, transaction by default
    pool_connlimit: -1              # optional, max database connections at user level, default -1 disable limit
    search_path: public             # key value config parameters according to postgresql documentation (e.g: use pigsty as default search_path)
  - {name: dbuser_view     ,password: DBUser.Viewer   ,pgbouncer: true ,roles: [dbrole_readonly], comment: read-only viewer for meta database}
  - {name: dbuser_grafana  ,password: DBUser.Grafana  ,pgbouncer: true ,roles: [dbrole_admin]    ,comment: admin user for grafana database   }
  - {name: dbuser_bytebase ,password: DBUser.Bytebase ,pgbouncer: true ,roles: [dbrole_admin]    ,comment: admin user for bytebase database  }
  - {name: dbuser_kong     ,password: DBUser.Kong     ,pgbouncer: true ,roles: [dbrole_admin]    ,comment: admin user for kong api gateway   }
  - {name: dbuser_gitea    ,password: DBUser.Gitea    ,pgbouncer: true ,roles: [dbrole_admin]    ,comment: admin user for gitea service      }
  - {name: dbuser_wiki     ,password: DBUser.Wiki     ,pgbouncer: true ,roles: [dbrole_admin]    ,comment: admin user for wiki.js service    }
```

* Each user or role must specify a `name` and the rest of the fields are **optional**, a `name` must be unique in this list.
* `password` is optional, if left blank then no password is set, you can use the MD5 ciphertext password.
* `login`, `superuser`, `createdb`, `createrole`, `inherit`, `replication` and ` bypassrls` are all boolean types used to set user attributes. If not set, the system defaults are used.
* Users are created by `CREATE USER`, so they have the `login` attribute by default. If the role is created, you need to specify `login: false`.
* `expire_at` and `expire_in` are used to control the user expiration time. `expire_at` uses a date timestamp in the shape of `YYYY-mm-DD`. `expire_in` uses the number of days to expire from now, and overrides the `expire_at` option if `expire_in` exists.
* New users are **not** added to the Pgbouncer user list by default, and `pgbouncer: true` must be explicitly defined for the user to be added to the Pgbouncer user list.
* Users/roles are created sequentially, and users defined later can belong to the roles defined earlier.
* Users can add [default privilegs](#pg_default_privilegs) groups for business users via the `roles` field:
    * `dbrole_readonly`: Default production read-only user with global read-only privileges. (Read-only production access)
    * `dbrole_offline`: Default offline read-only user with read-only access on a specific ins. (offline query, personal account, ETL)
    * `dbrole_readwrite`: Default production read/write user with global CRUD privileges. (Regular production use)
    * `dbrole_admin`: Default production management user with the privilege to execute DDL changes. (Admin User)

Configure `pgbouncer: true` for the production account to allow it to access through the connection pool; regular users should not access the database through the connection pool.





### `pg_databases`

Business database definition, type: `database[]`, level: C, default value is an empty array.

Used to define business users at the cluster level, each object in the array defines a [business database](c-pgdbuser#database), a complete database definition as follows:

```yaml
pg_databases:                       # define business databases on this cluster, array of database definition
  - name: meta                      # REQUIRED, `name` is the only mandatory field of a database definition
    baseline: cmdb.sql              # optional, database sql baseline path, (relative path among ansible search path, e.g files/)
    pgbouncer: true                 # optional, add this database to pgbouncer database list? true by default
    schemas: [pigsty]               # optional, additional schemas to be created, array of schema names
    extensions: [{name: postgis}]   # optional, additional extensions to be installed: array of `{name[,schema]}`
    comment: pigsty meta database   # optional, comment string for this database
    owner: postgres                 # optional, database owner, postgres by default
    template: template1             # optional, which template to use, template1 by default
    encoding: UTF8                  # optional, database encoding, UTF8 by default. (MUST same as template database)
    locale: C                       # optional, database locale, C by default.  (MUST same as template database)
    lc_collate: C                   # optional, database collate, C by default. (MUST same as template database)
    lc_ctype: C                     # optional, database ctype, C by default.   (MUST same as template database)
    tablespace: pg_default          # optional, default tablespace, 'pg_default' by default.
    allowconn: true                 # optional, allow connection, true by default. false will disable connect at all
    revokeconn: false               # optional, revoke public connection privilege. false by default. (leave connect with grant option to owner)
    register_datasource: true       # optional, register this database to grafana datasources? true by default
    connlimit: -1                   # optional, database connection limit, default -1 disable limit
    pool_auth_user: dbuser_meta     # optional, all connection to this pgbouncer database will be authenticated by this user
    pool_mode: transaction          # optional, pgbouncer pool mode at database level, default transaction
    pool_size: 64                   # optional, pgbouncer pool size at database level, default 64
    pool_size_reserve: 32           # optional, pgbouncer pool size reserve at database level, default 32
    pool_size_min: 0                # optional, pgbouncer pool size min at database level, default 0
    pool_max_db_conn: 100           # optional, max database connections at database level, default 100
  - { name: grafana  ,owner: dbuser_grafana  ,revokeconn: true ,comment: grafana primary database }
  - { name: bytebase ,owner: dbuser_bytebase ,revokeconn: true ,comment: bytebase primary database }
  - { name: kong     ,owner: dbuser_kong     ,revokeconn: true ,comment: kong the api gateway database }
  - { name: gitea    ,owner: dbuser_gitea    ,revokeconn: true ,comment: gitea meta database }
  - { name: wiki     ,owner: dbuser_wiki     ,revokeconn: true ,comment: wiki meta database }
```

In each DB definition, the DB  `name` is mandatory and the rest are optional.

* `name`: Database name, **Must**.
* `owner`: Database owner, default is `postgres`
* `template`: The template used for database creation, default is `template1`.
* `encoding`: The default character encoding of the database, which is `UTF8` by default, is consistent with the ins by default. It is recommended not to configure and modify it.
* `locale`: The default localization rule for the database, which defaults to `C`, is recommended not to be configured to be consistent with the instance.
* `lc_collate`: The default localized string sorting rule for the database, which is set the same as the instance by default, should not be modified and must be consistent with the DB template. It is strongly recommended not to configure, or configure to `C`.
* `lc_ctype`: The default LOCALE of the database, by default, is the same as the ins setting, do not modify or set it, it must be consistent with the DB template. Configure to C or `en_US.UTF8`.
* `allowconn`: Allow database connection, default is `true`, not recommended to change.
* `revokeconn`: Reclaim privilege to connect to the database. The default is `false`. To be `true`, the `PUBLIC CONNECT` privilege on the database will be reclaimed. Only the default user (`dbsu|monitor|admin|replicator|owner`) can connect. In addition, the `admin|owner` will have GRANT OPTION, which can give other users connection privileges.
* `tablespace`: The tablespace associated with the database, the default is `pg_default`.
* `connlimit`: Database connection limit, default is `-1`, i.e. no limit.
* `extensions`: An array of objects, each of which defines an **extension** in the database, and its installed **mode**.
* `parameters`: K-V objects, each K-V defines a parameter that needs to be modified against the database via `ALTER DATABASE`.
* `pgbouncer`: Boolean option to join this database to Pgbouncer or not. All databases are joined to Pgbouncer unless `pgbouncer: false` is explicitly specified.
* `comment`: Database note information.






### `pg_services`

Cluster Proprietary Service Definition, Type: `service[]`, Level: C, Default:

Used to define additional services at the cluster level, each object in the array defines a [service](c-service#service), a complete service definition is as follows:

```yaml
pg_services:                        # extra services in addition to pg_default_services, array of service definition
  
  - name: standby                   # required, service name, the actual svc name will be prefixed with `pg_cluster`, e.g: pg-meta-standby
    port: 5435                      # required, service exposed port (work as kubernetes service node port mode)
    ip: "*"                         # optional, service bind ip address, `*` for all ip by default
    selector: "[]"                  # required, service member selector, use JMESPath to filter inventory
    dest: pgbouncer                 # optional, destination port, postgres|pgbouncer|<port_number> , pgbouncer(6432) by default
    check: /sync                    # optional, health check url path, / by default
    backup: "[? pg_role == `primary`]"  # backup server selector
    maxconn: 3000                   # optional, max allowed front-end connection
    balance: roundrobin             # optional, haproxy load balance algorithm (roundrobin by default, other: leastconn)
    options: 'inter 3s fastinter 1s downinter 5s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100'

```

Each cluster can define multiple services, each containing any number of cluster members. Services are distinguished by **port**, `name`, and `src_port` are mandatory and must be unique within the array.

**REQUIRED**
* Name (`service.name`):
  The full name of the service is prefixed by the cluster name and suffixed by `service.name`, connected by `-`. For example, the service with `name=primary` in the `pg-test` cluster has the full-service name `pg-test-primary`.
* Port (`service.port`):
  In Pigsty, services are exposed to the public by default in the form of NodePort, so exposing the port is mandatory. However, if you use an external LB service access scheme, you can also differentiate the services in other ways.
* Selector (`service.selector`):
  The **selector** specifies the ins members of the service, in the form of JMESPath, filtering variables from all cluster ins members. The default `[]` selector will pick all cluster members.

**Optional**
* Backup Selector(`service.selector`):
  The optional **backup selector** `service.selector_backup` selects or marks the list of ins used for service backup, i.e. the backup ins take over the service only when all other members of the cluster fail. For example, the `primary` ins can be added to the `replica` service's alternative set, so that the primary can still carry the cluster's read-only traffic when all replicas fail.
* Source IP(`service.src_ip`) :
  Indicates the IP used externally by the **service**. The default is `*`, which is all IPs on the local. Using `vip` will use the `vip_address` variable to take the value, or you can fill in the specific IP supported by the NIC.
* Host port(`service.dst_port`):
  Which port on the target ins will the service's traffic be directed to? `postgres` will point to the port the database is listening on, `pgbouncer` will point to the port the connection pool is listening on, or you can fill in a fixed port.
* Health Check method(`service.check_method`):
  How does the service check the health status of the instance? Currently, only HTTP is supported.
* Health Check Port(`service.check_port`):
  Which port of the service check-ins gets the health status of the ins? `patroni` will get it from Patroni (default 8008), `pg_exporter` will get it from PG Exporter (default 9630), or you can fill in a custom port.
* Health Check Path(`service.check_url`):
  The service performs HTTP checks using the URL PATH. `/` is used as a health check by default, and PG Exporter and Patroni provide a variety of health checks that can be used to differentiate between primary & replica traffic. For example, `/primary` will only return success for the primary, and `/replica` will only return success for the replica. `/read-only` will return success for any instance that supports read-only (including the primary).
* Health Check Code(`service.check_code`):
  The code expected by the HTTP health check, default is 200.
* Haproxy Specific Placement(`service.haproxy`) :
  Proprietary config entries for service provisioning software (HAproxy).
    * `<service>.haproxy`
      These parameters are now defined in [**service**](/en/docs/pgsql/concept/service#service), using `service.haproxy` to override the parameter config of the ins.
    * `maxconn`
      HAProxy maximum number of front and back-end connections, default is 3000.
    * `balance`
      In the algorithm used by haproxy LB, the optional policy is `roundrobin`, and `leastconn`, the default is `roundrobin`.
    * `default_server_options`
      Default options for Haproxy backend server ins:
      `'inter 3s fastinter 1s downinter 5s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100'`




### `pg_hba_rules`

Cluster/ins specific HBA rule, Type: `rule[]`, Level: C, Default:

Set the client IP black and white list rules for the database. An array of objects, each of which represents a rule, each of which consists of three parts:

* `title`: Rule headings, which are converted to comments in the HBA file
* `role`: Apply for roles, `common` means apply to all instances, other values (e.g. `replica`, `offline`) will only be installed to matching roles. For example, `role='replica'` means that this rule will only be applied to instances with `pg_role == 'replica'`.
* `rules`: Array of strings, each record represents a rule that will eventually be written to `pg_hba.conf`.

As a special case, the HBA rule for `role == 'offline'` is additionally installed on instance of `pg_offline_query == true`.

[`pg_hba_rules`](#pg_hba_rules) is similar, but is typically used for global uniform HBA rule settings, and [`pg_hba_rules_extra`](#pg_hba_rules_extra) will **append** to `pg_hba.conf` in the same way.

If you need to completely **overwrite** the cluster's HBA rules and do not want to inherit the global HBA config, you should configure [`pg_hba_rules`](#pg_hba_rules) at the cluster level and override the global config.





### `pgb_hba_rules`

Pgbounce HBA rule, type: `rule[]`, level: C, default value is an empty array.

Similar to [`pg_hba_rules_extra`](#pg_hba_rules_extra) for extra config of Pgbouncer's HBA rules at the cluster level.




### `pg_replication_username`

PG replication user's name, type: `string`, level: G, default value: `"replicator"`.

For performing PostgreSQL stream replication, it is recommended to keep global consistency.




### `pg_replication_password`

PG's Replication User Password, type: `string`, level: G, default value: `"DBUser.Replicator"`.

The password of the database user used to perform PostgreSQL stream replication must be in plaintext. The default is `DBUser.Replicator`.

It is highly recommended to change this parameter when deploying in production envs!




### `pg_admin_username`

PG admin user, type: `string`, level: G, default value: `"dbuser_dba"`.

The DB username is used to perform PG management tasks (DDL changes), with superuser privileges by default.



### `pg_admin_password`

PG admin user password, type: `string`, level: G, default value: `"DBUser.DBA"`.

The database user password used to perform PG management tasks (DDL changes) must be in plaintext. The default is `DBUser.DBA` and highly recommended changes!

It is highly recommended to change this parameter when deploying in production envs!




### `pg_monitor_username`

PG monitor user, type: `string`, level: G, default value: `"dbuser_monitor"`.

The database user name is used to perform PostgreSQL and Pgbouncer monitoring tasks.



### `pg_monitor_password`

PG monitor user password, type: `string`, level: G, default value: `"DBUser.Monitor"`.

The password of the database user used to perform PostgreSQL and Pgbouncer monitoring tasks, must be in plaintext.

It is highly recommended to change this parameter when deploying in production envs!





----------------

## `PG_INSTALL`

PG Install is responsible for completing the installation of all PostgreSQL dependencies on a machine with the base software. The user can configure the name, ID, privileges, and access of the dbsu, configure the sources used for the installation, configure the installation address, the version to be installed, and the required pkgs and extensions plugins.

Such parameters only need to be modified when upgrading a major version of the database as a whole. Users can specify the software version to be installed via [`pg_version`](#pg_version) and override it at the cluster level to install different database versions for different clusters.




### `pg_dbsu`

PG OS dbsu, type: `string`, level: C, default value: `"postgres"`, not recommended to modify.

When installing Greenplum / MatrixDB, modify this parameter to the corresponding recommended value: `gpadmin|mxadmin`.




### `pg_dbsu_uid`

dbsu UID, type: `int`, level: C, default value: `26`.

UID of the dbsu is used by the database by default. The default value is `26`, consistent with the official RPM pkg-config of PG under CentOS, no modification is recommended.




### `pg_dbsu_sudo`

Sudo privilege for dbsu, type: `enum`, level: C, default value: `"limit"`.

* `none`: No Sudo privilege
* `limit`: Limited sudo privilege to execute systemctl commands for database-related components, default.
* `all`: Full `sudo` privilege, password required.
* `nopass`: Full `sudo` privileges without a password (not recommended).

The database superuser [`pg_dbsu`](#pg_dbsu) has restricted `sudo` privilege by default: `limit`.




### `pg_dbsu_home`

Home dir of dbsu [`pg_dbsu`](#pg_dbsu), type: `path`, level: C, default value: `"/var/lib/pgsql"`.




### `pg_dbsu_ssh_exchange`

Exchange the SSH key of dbsu [`pg_dbsu`](#pg_dbsu) between executing machines. Type: `bool`, Level: C, Default: `true`.




### `pg_version`

Installed major PG version, type: `int`, level: C, default value: `14`.

The current instance's installed a major PG version. Default is 14, supported as low as 10.

Note that PostgreSQL physical stream replication cannot span major versions, please configure this variable at the global/cluster level to ensure that all ins within the entire cluster have the same major version number.




### `pg_bin_dir`

PG binary dir, type: `path`, level: C, default value: `"/usr/pgsql/bin"`.

The default value is a softlink created manually during the installation process, pointing to the specific Postgres version dir installed.

For example `/usr/pgsql -> /usr/pgsql-14`. For more details, please see  [FHS](/en/docs/pgsql/concept/fhs).




### `pg_log_dir`

PG log directory, type: `path`, level: C, default value: `"/pg/data/log"`.

The default value is a `log` dir under [`pg_data`](#pg_data).

!> caveat: if `pg_log_dir` is prefixed with `pg_data` it will not be created explicit.




### `pg_packages`

List of installed PG pkgs, type: `string[]`, level: C, default value: `[]`:

`${pg_version}` in the package will be replaced with the actual installed PostgreSQL version [`pg_version`](#pg_version).

When you explicitly set a [`pg_version`](#pg_version) for a cluster, you can change this parameter alone with [`pg_extensions`](#pg_extensions)
In case of there's any missing pkgs on specific PG version or EL releases.


```yaml
- postgresql${pg_version}*
- pgbouncer pg_exporter pgbadger vip-manager patroni patroni-etcd pgbackrest
```





### `pg_extensions`

pg extensions to be installed, type: `string[]`, level: C, default value:

```yaml
- postgis33_${pg_version}* pg_repack_${pg_version} wal2json_${pg_version}
```

Append  `citus111_${pg_version}` if you want citus, available on el7, el8, use `citus_${pg_version}` on el9 instead.

Append  `timescaledb-2-postgresql-${pg_version}` if you want timescaledb, currently not available for PG15.






----------------

## `PG_BOOTSTRAP`

On a machine with Postgres, create a set of databases.

* **Cluster identity definition**, clean up existing ins, make dir, copy tools and scripts, configure environment variables.
* Render Patroni config templates, and pull up primary and replica using Patroni.
* Configure Pgbouncer, initialize the business users and database, and register the database and data source services to DCS.

With [`pg_conf`](#pg_conf) you can use the default cluster templates (OLTP / OLAP / CRIT / TINY). If you create a custom template, you can clone the default config in `roles/postgres/templates` and adapt it after modifying. Please refer to [customize pgsql cluster](/en/docs/pgsql/customize) for details.






### `pg_safeguard`

Assure that any running pg instance will not be purged by any [`pgsql`](/en/docs/pgsql/playbook) playbook., level: C/A, default: `false`

Check [SafeGuard](/en/docs/pgsql/playbook#SafeGuard) for details.



### `pg_clean`

Remove existing pg during node init? level: C/A, default: `false`

This allows the removal of any running pg instance during [`pgsql.yml`](#/en/docs/pgsql/playbook), which makes it a true idempotent playbook.

It's a dangerous option so you'd better disable it by default and use it with `-e` CLI args.

> This parameter not working when [`pg_safeguard`](#pg_safeguard) is set to `true`




### `pg_data`

PG data dir, type: `path`, level: C, default value: `"/pg/data"`, not recommended to change.





### `pg_fs_main`

PG main data disk mountpoint, type: `path`, level: C, default value: `"/data"`.

Pigsty's default [dir structure](/en/docs/pgsql/concept/fhs) assumes that there is a main data disk mountpoint on the system that holds the DB dir along with another state.



### `pg_fs_bkup`

PG backup disk mountpoint, type: `path`, level: C, default value: `"/data/backups"`.

Pigsty's default [dir structure](/en/docs/pgsql/concept/fhs) assumes that there is a backup data disk mountpoint on the system that holds backup and archive data. However, users can also specify a sub-dir on the primary data disk as the backup disk home mountpoint.



### `pg_storage_type`

Storage type of `pg_fs_main`, can be SSD or HDD, type: `enum`, level: C, default value: `"SSD"`.

This parameter is used for cost estimation.




### `pg_dummy_filesize`

Size of the file `/pg/dummy`, type: `size`, level: C, default value: `"64MiB"`.

A placeholder file is a pre-allocated empty file that takes up disk space. When the disk is full, removing the placeholder file can free up some space, it is recommended to use `4GiB`, `and 8GiB` for production env.





### `pg_listen`

PG listen IP address, type: `ip`, level: C, default value: `"0.0.0.0"`.

PG listen to IP address, default all IPv4 `0.0.0.0`, if you want to include all IPv6, you can use `*`.




### `pg_port`

PG listen to Port, type: `int`, level: C, default value: `5432`, not recommended to change.




### `pg_localhost`

PG's UnixSocket dir, type: `ip|path`, level: C, default value: `"/var/run/postgresql"`.

The Unix socket dir holds the Unix socket files for PostgreSQL and Pgbouncer, which are accessed through the local Unix socket when the client does not specify an IP to access the database.




### `pg_namespace`

top level key namespace in etcd, used by patroni & vip, type: `path`, level: C, default value: `"/pg"`.




### `patroni_enabled`

Enabled Patroni, type: `bool`, level: C, default value: `true`.

If disabled, Pigsty will skip pulling up patroni. This option is used when setting up extra staff for an existing ins.




### `patroni_mode`

Patroni work mode, type: `enum`, level: C, default value: `"default"`.

* `default`: Enable Patroni to enter HA auto-switching mode.
* `pause`: Enable Patroni to automatically enter maintenance mode after completing initialization (no automatic M-S S switching).
* `remove`: Initialize the cluster with Patroni and remove Patroni after initialization.





### `patroni_port`

Patroni listens to port, type: `int`, level: C, default value: `8008`.

The Patroni API server listens to the port for service and health checks to the public by default.




### `patroni_log_dir`

Patroni log directory, type: `path`, level: C, default value: `/pg/log/patroni`.

The default patroni log lies in `/pg/log/patroni.log`




### `patroni_ssl_enabled`

secure patroni RestAPI communications with SSL? type: `bool`, level: C, default value: `false`.

It's not recommended to enable this option, since haproxy health check & prometheus metrics scrape would fail.

You can secure patroni RestAPI with [`patroni_username`](#patroni_username) and [`patroni_password`](#patroni_password),
Basic authentication restricted from meta nodes is sufficent for most cases.




### `patroni_watchdog_mode`

Patroni Watchdog mode, type: `enum`, level: C, default value: `"automatic"`.

When an M-S switchover occurs, Patroni will try to shut down the primary before elevating the replica. If the primary is still not shut down within the specified time, Patroni will use the Linux kernel module `softdog` to fence shutdown according to the config.

* `off`: No using `watchdog`.
* `automatic`: Enable `watchdog` if the kernel has `softdog` enabled, not forced, default behavior.
* `required`: Force `watchdog`, or refuse to start if `softdog` is not enabled on the system.

Enabling Watchdog means that the system prioritizes ensuring data consistency and drops availability. If availability is more important to your system, it is recommended to turn off Watchdog on the meta node.




### `patroni_username`

patroni rest api username. type: `string`, level: C, default value: `"postgres"`.

Patroni RestAPI require http basic authentication by default, you can set a username and password to secure it.

Check patroni RestAPI docs for detail: https://patroni.readthedocs.io/en/latest/rest_api.html




### `patroni_password`

patroni rest api password. type: `string`, level: C, default value: `"Patroni.API"`.

use in pair with [`patroni_username`](#patroni_username).

```bash
# restart patroni from meta node with basic auth
curl -i -u "postgres:Patroni.API" -X POST http://10.10.10.10:8008/restart
```




### `pg_conf`

Patroni's template, type: `string`, level: C, default value: `"tiny.yml"`

The [Patroni template](/en/docs/pgsql/customize) was used to pull up the Postgres cluster. Pigsty has 4 pre-built templates:

* [`oltp.yml`](https://github.com/Vonng/pigsty/blob/master/roles/postgres/templates/oltp.yml) Regular OLTP template, default config.
* [`olap.yml`](https://github.com/Vonng/pigsty/blob/master/roles/postgres/templates/olap.yml) OLAP templates to improve parallelism, optimize for throughput, and optimize for long-running queries.
* [`crit.yml`](https://github.com/Vonng/pigsty/blob/master/roles/postgres/templates/crit.yml) Critical business templates, based on OLTP templates optimized for security, data integrity, using synchronous replication, forced to enable data checksum.
* [`tiny.yml`](https://github.com/Vonng/pigsty/blob/master/roles/postgres/templates/tiny.yml) Micro templates optimized for low-resource scenarios have demo clusters running in VMs.

Templates are rendered to `/pg/conf` dir and create softlinks:

```bash
/etc/patroni/patroni.yml                     # used by patroni systemd service
     ^---> /pg/bin/patroni/patroni.yml           # rename as patroni.yml
              ^---> /pg/conf/pg-meta-1.yml       # conf with instance name
                      ^---> /pg/conf/{oltp,olap,crit,tiny}.yml # available choice
```




### `pg_rto`

recovery time objective in seconds, type: `integer`, level: C, default value: `30`.

This parameter is set to patroni's failover ttl, which is the maximum time allowed for the primary to be down before the replica is promoted to primary.



### `pg_rpo`

recovery point objective in bytes, type: `integer`, level: C, default value: `1048576`.

This parameter is set to max allowed lags between primary and replica,
which is the maximum data loss that is acceptable during a failover. 1MB by default.

if `crit.yml` template is used in [`pg_conf`](#pg_conf), this parameter will be set to 0, which means no data loss is allowed during failover.




### `pg_libs`

Shared database loaded by PG, type: `string`, level: C, default value: `"timescaledb, pg_stat_statements, auto_explain"`.

Fill in the string of the `shared_preload_libraries` parameter in the Patroni template to control the dynamic database that PG starts preloading. In the current version, the following databases are loaded by default: `timescaledb, pg_stat_statements, auand to_explain`.

If Citus support is enabled by default, you need to modify this parameter by adding `citus` to the first position: `citus, timescaledb, pg_stat_statements, auto_explain`.




### `pg_delay`

Apply delay for delayed standby cluster, type: `interval`, level: I, default: `0`

Specify a recovery min apply delay for [Delayed Replica](/en/docs/pgsql/deploy#延迟从库), can only be set on standby cluster initialization.




### `pg_checksum`

Enable data checksums? , type: `bool`, class: C , default: `"false"`

Data checksum is enforced when using `crit` template.




### `pg_pwd_enc`

algorithm for encrypting passwords, type: `enum`, class: C , default: `"md5"`

available values: `md5` (default) and `scram-sha-256` (Postgres 10+ only).

Use `md5` for best compatibility, `scram-sha-256` for better security.




### `pg_encoding`

PG character set encoding, type: `enum`, level: C, default value: `"UTF8"`. It is not recommended to modify this parameter if there is no special need.




### `pg_locale`

The locale for PG, type: `enum`, level: C, default value: `"C"`.

It is not recommended to modify this parameter if there is no special need, improper sorting rules may have a significant impact on database performance.




### `pg_lc_collate`

Collate rule of locale, type: `enum`, level: C, default value: `"C"`.

Users can implement the localization sorting function by `COLLATE` expression, wrong localization sorting rule may cause exponential performance loss for some operations, please modify this parameter when you ensure there is a localization requirement.




### `pg_lc_ctype`

C-type of locale, type: `enum`, level: C, default value: `"en_US.UTF8"`

Some PG extensions (`pg_trgm`) require extra character classification definitions to work properly for internationalized characters, so Pigsty will use the `en_US.UTF8` character set definition by default, and it is not recommended to modify this parameter.




### `pgbouncer_enabled`

Enable Pgbouncer, type: `bool`, level: C, default value: `true`.




### `pgbouncer_port`

Pgbouncer listen port, type: `int`, level: C, default value: `6432`.




### `pgbouncer_log_dir`

Pgbouncer log directory, type: `path`, level: C, default value: `/var/log/pgbouncer`.




### `pgbouncer_auth_query`

use pg_authid query instead of static userlist , type: `bool`, level: C, default value: `false`.




### `pgbouncer_poolmode`

Pgbouncer pooling mode, type: `int`, level: C, default value: `6432`.

* `transaction`, Transaction-level connection pooling, by default, has good performance but affects the use of PreparedStatements with some other session-level features.
* `session`, Session-level connection pooling for maximum compatibility.
* `statements`, Statement-level join pooling, consider using this pattern if the queries are all point-and-click.




### `pgbouncer_sslmode`

pgbouncer client ssl mode, type: `enum`, level: C, default value: `disable`.








----------------

## `PG_PROVISION`


[`PG_BOOTSTRAP`](#pg_bootstrap) is responsible for creating a completely new set of Postgres clusters,
while [`PG_PROVISION`](#pg_provision) is responsible for creating the default objects in this new set of database clusters, including:

* Basic roles: read-only role, read-write role, admin role
* Basic users: replica user, dbsu, monitor user, the admin user
* Default privileges in the template database
* Default mode
* Default Extensions
* HBA black and white list rules

Pigsty provides rich customization options, if you want to further customize the PG cluster, you can see [Customize: PGSQL Cluster](/en/docs/pgsql/customize).



### `pg_provision`

Provision template to pgsql (app template), type: `bool`, level: C, default: `true.`

Provision of the PostgreSQL cluster. Setting to false will skip the tasks defined by [`pg_provision`](#pg_provision). Note, however, that the creation of the four default dbsu, replication user, admin user, and monitor user is not affected by this.



### `pg_init`

Custom PG init script, type: `string`, level: C, default value: `"pg-init"`.

The path to pg-inits Shell script, which defaults to `pg-init`, is copied to `/pg/bin/pg-init` and then executed.

The default `pg-init` is just a wrapper for the SQL command:

* `/pg/tmp/pg-init-roles.sql`: Default role creation script generated from [`pg_default_roles`](#pg_default_roles).
* `/pg/tmp/pg-init-template.sql`: SQL commands produced according to [`pg_default_privileges`](#pg_default_privileges), [`pg_default_schemas`](#pg_default_schemas), [`pg_default_extensions`](#pg_default_extensions). Will be applied to both the default database template `template1` and the default admin `postgres`.

```bash
# system default roles
psql postgres -qAXwtf /pg/tmp/pg-init-roles.sql

# system default template
psql template1 -qAXwtf /pg/tmp/pg-init-template.sql

# make postgres same as templated database (optional)
psql postgres  -qAXwtf /pg/tmp/pg-init-template.sql
```

Users can add their cluster init logic in a custom `pg-init` script.





### `pg_default_roles`

List or global default roles/users, type: `role[]`, level: G/C, default value:

Struct same as [`pg_users`](#pg_users)

```yaml
- { name: dbrole_readonly  ,login: false ,comment: role for global read-only access     }
- { name: dbrole_offline   ,login: false ,comment: role for restricted read-only access }
- { name: dbrole_readwrite ,login: false ,roles: [dbrole_readonly]               ,comment: role for global read-write access }
- { name: dbrole_admin     ,login: false ,roles: [pg_monitor, dbrole_readwrite]  ,comment: role for object creation }
- { name: postgres     ,superuser: true                                          ,comment: system superuser }
- { name: replicator ,replication: true  ,roles: [pg_monitor, dbrole_readonly]   ,comment: system replicator }
- { name: dbuser_dba   ,superuser: true  ,roles: [dbrole_admin]  ,pgbouncer: true ,pool_mode: session, pool_connlimit: 16 , comment: pgsql admin user }
- { name: dbuser_monitor   ,roles: [pg_monitor, dbrole_readonly] ,pgbouncer: true ,parameters: {log_min_duration_statement: 1000 } ,pool_mode: session ,pool_connlimit: 8 ,comment: pgsql monitor user }
```





### `pg_default_privileges`

default privileges when created by admin user, type: `string[]`, level: G/C, default value:

```yaml
pg_default_privileges:            # default privileges when created by admin user
  - GRANT USAGE      ON SCHEMAS   TO dbrole_readonly
  - GRANT SELECT     ON TABLES    TO dbrole_readonly
  - GRANT SELECT     ON SEQUENCES TO dbrole_readonly
  - GRANT EXECUTE    ON FUNCTIONS TO dbrole_readonly
  - GRANT USAGE      ON SCHEMAS   TO dbrole_offline
  - GRANT SELECT     ON TABLES    TO dbrole_offline
  - GRANT SELECT     ON SEQUENCES TO dbrole_offline
  - GRANT EXECUTE    ON FUNCTIONS TO dbrole_offline
  - GRANT INSERT     ON TABLES    TO dbrole_readwrite
  - GRANT UPDATE     ON TABLES    TO dbrole_readwrite
  - GRANT DELETE     ON TABLES    TO dbrole_readwrite
  - GRANT USAGE      ON SEQUENCES TO dbrole_readwrite
  - GRANT UPDATE     ON SEQUENCES TO dbrole_readwrite
  - GRANT TRUNCATE   ON TABLES    TO dbrole_admin
  - GRANT REFERENCES ON TABLES    TO dbrole_admin
  - GRANT TRIGGER    ON TABLES    TO dbrole_admin
  - GRANT CREATE     ON SCHEMAS   TO dbrole_admin
```




### `pg_default_schemas`

List of default schemas, type: `string[]`, hierarchy: G/C, default value: `[monitor]`.

Pigsty creates a schema named `monitor` for installing monitoring extensions by default.




### `pg_default_extensions`

List of defalut extensions, array of objects, type `extension[]`, hierarchy: G/C, default value:

```yaml
pg_default_extensions:            # default extensions to be created
  - { name: adminpack          ,schema: pg_catalog }
  - { name: pg_stat_statements ,schema: monitor }
  - { name: pgstattuple        ,schema: monitor }
  - { name: pg_buffercache     ,schema: monitor }
  - { name: pageinspect        ,schema: monitor }
  - { name: pg_prewarm         ,schema: monitor }
  - { name: pg_visibility      ,schema: monitor }
  - { name: pg_freespacemap    ,schema: monitor }
  - { name: postgres_fdw       ,schema: public  }
  - { name: file_fdw           ,schema: public  }
  - { name: btree_gist         ,schema: public  }
  - { name: btree_gin          ,schema: public  }
  - { name: pg_trgm            ,schema: public  }
  - { name: intagg             ,schema: public  }
  - { name: intarray           ,schema: public  }
  - { name: pg_repack }
```

If the extension does not specify a `schema` field, the extension will install to the corresponding schema based on the current `search_path`, e.g., `public`.




### `pg_reload`

Reload Database Config (HBA), type: `bool`, level: A, default value: `true`.

When set to `true`, Pigsty will execute the `pg_ctl reload` application immediately after generating HBA rules.

When generating the `pg_hba.conf` file and manually comparing it before applying it to take effect, you can specify `-e pg_reload=false` to disable it.




### `pg_default_hba_rules`

postgres default host-based authentication rules, type: `rule[]`, hierarchy: G/C, default value:

```yaml
pg_default_hba_rules:             # postgres default host-based authentication rules
  - {user: '${dbsu}'    ,db: all         ,addr: local     ,auth: ident ,title: 'dbsu access via local os user ident'  }
  - {user: '${dbsu}'    ,db: replication ,addr: local     ,auth: ident ,title: 'dbsu replication from local os ident' }
  - {user: '${repl}'    ,db: replication ,addr: localhost ,auth: pwd   ,title: 'replicator replication from localhost'}
  - {user: '${repl}'    ,db: replication ,addr: intra     ,auth: pwd   ,title: 'replicator replication from intranet' }
  - {user: '${repl}'    ,db: postgres    ,addr: intra     ,auth: pwd   ,title: 'replicator postgres db from intranet' }
  - {user: '${monitor}' ,db: all         ,addr: localhost ,auth: pwd   ,title: 'monitor from localhost with password' }
  - {user: '${monitor}' ,db: all         ,addr: infra     ,auth: pwd   ,title: 'monitor from infra host with password'}
  - {user: '${admin}'   ,db: all         ,addr: infra     ,auth: ssl   ,title: 'admin @ infra nodes with pwd & ssl'   }
  - {user: '${admin}'   ,db: all         ,addr: world     ,auth: cert  ,title: 'admin @ everywhere with ssl & cert'   }
  - {user: '+dbrole_readonly',db: all    ,addr: localhost ,auth: pwd   ,title: 'pgbouncer read/write via local socket'}
  - {user: '+dbrole_readonly',db: all    ,addr: intra     ,auth: pwd   ,title: 'read/write biz user via password'     }
  - {user: '+dbrole_offline' ,db: all    ,addr: intra     ,auth: pwd   ,title: 'allow etl offline tasks from intranet'}
```

This parameter is formally identical to [`pg_hba_rules_extra`](#pg_hba_rules_extra), and it is recommended to configure a uniform [`pg_hba_rules`](#pg_hba_rules) globally and use [`pg_hba_rules_extra`](#pg_hba_rules_extra) for extra customization. The rules in both parameters are applied sequentially, with the latter taking higher priority.

Beware, if you are using `scram-sha-256` on [`pg_pwd_enc`](#pg_pwd_enc), please replace `md5` with `scram-sha-256` in the above rules.






### `pgb_default_hba_rules`

pgbouncer default host-based authentication rules, type: `rule[]`, level: G/C, default value:

```yaml
pgb_default_hba_rules:            # pgbouncer default host-based authentication rules
  - {user: '${dbsu}'    ,db: pgbouncer   ,addr: local     ,auth: peer  ,title: 'dbsu local admin access with os ident'}
  - {user: 'all'        ,db: all         ,addr: localhost ,auth: pwd   ,title: 'allow all user local access with pwd' }
  - {user: '${monitor}' ,db: pgbouncer   ,addr: intra     ,auth: pwd   ,title: 'monitor access via intranet with pwd' }
  - {user: '${monitor}' ,db: all         ,addr: world     ,auth: deny  ,title: 'reject all other monitor access addr' }
  - {user: '${admin}'   ,db: all         ,addr: intra     ,auth: pwd   ,title: 'admin access via intranet with pwd'   }
  - {user: '${admin}'   ,db: all         ,addr: world     ,auth: deny  ,title: 'reject all other admin access addr'   }
  - {user: 'all'        ,db: all         ,addr: intra     ,auth: pwd   ,title: 'allow all user intra access with pwd' }
```

The default Pgbouncer HBA rules are simple:

1. Allow login from **local** with password
2. Allow password login from the intranet network break

Users can customize it.





### `pg_default_services`

postgres default service definitions, type: `service[]`, level: G/C, default value:

```yaml
pg_default_services:              # postgres default service definitions
  - { name: primary ,port: 5433 ,dest: pgbouncer ,check: /primary   ,selector: "[]" }
  - { name: replica ,port: 5434 ,dest: pgbouncer ,check: /read-only ,selector: "[]" , backup: "[? pg_role == `primary` || pg_role == `offline` ]" }
  - { name: default ,port: 5436 ,dest: postgres  ,check: /primary   ,selector: "[]" }
  - { name: offline ,port: 5438 ,dest: postgres  ,check: /replica   ,selector: "[? pg_role == `offline` || pg_offline_query ]" , backup: "[? pg_role == `replica` && !pg_offline_query]"}
```




----------------

## `PG_BACKUP`

PG Backup will setup WAL archive and local backup repo using [pgbackrest](https://pgbackrest.org/).



### `pgbackrest_enabled`

Enable PgBackrest, type: `bool`, level: C, default value: `true`.

Pigsty will setup pgbackrest on all postgres instance, if disabled, wal archive will be managed with shell scripts.




### `pgbackrest_clean`

Whether removing existing local pgbackrest data during init? type: `bool`, level: C, default value: `true`.




### `pgbackrest_log_dir`

pgbackrest log dir, type: `path`, level: C, default value: `/pg/log`.

RPM default values are `/var/log/pgbackrest`, use `/pg/log` instead.

Promtail will collect these logs.




### `pgbackrest_repo`

pgbackrest repo definition, type: `string`, level: C, default value:

```yaml
  repo1-path=/pg/backup/
  repo1-retention-full-type=time
  repo1-retention-full=14
  repo1-retention-diff=3
```

Pigsty will create a default local repo on all pgsql instances among cluster.

But only the one on primary is used. Other repo are prepared after failover/switchover.




----------------

## `PG_VIP`

Bind a layer 2 virtual ip address to primary instance with [vip-manager](https://github.com/cybertec-postgresql/vip-manager)



### `pg_vip_enabled`

enable a l2 vip for pgsql primary? type: `enum`, level: C, default value: `false`.




### `pg_vip_address`

vip address in `<ipv4>/<mask>` format, type: `string`, level: C, no default value.

example: `10.10.10.2/24`, `192.168.10.1/16`, etc...



### `pg_vip_interface`

vip network interface to listen, type: `string`, level: C, default value: `eth0`




----------------

## `PG_EXPORTER`

PG Exporter for monitoring Postgres with Pgbouncer connection pools.




### `pg_exporter_enabled`

Enable PG-exporter, type: `bool`, level: C, default value: `true`.

Whether to install and configure `pg_exporter`, when `false`, the config of `pg_exporter` on the current node will be skipped, and this Exporter will be skipped when registering monitoring targets.




### `pg_exporter_config`

PG-exporter config file, type: `string`, level: C, default value: `"pg_exporter.yml"`.

The default config file used by `pg_exporter` defines the database and connection pool monitor metrics in Pigsty. The default is [`pg_exporter.yml`](https://github.com/Vonng/pigsty/blob/master/roles/pg_exporter/files/pg_exporter.yml).

The PG-exporter config file used by Pigsty is supported by default from PostgreSQL 10.0 and is currently supported up to the latest PG 14 release. There are several of optional templates.

* [`pg_exporter_basic.yml`](https://github.com/Vonng/pigsty/blob/master/roles/pg_exporter/files/pg_exporter_basic.yml): contains only basic metrics, not Object monitor metrics within the database.
* [`pg_exporter_fast.yml`](https://github.com/Vonng/pigsty/blob/master/roles/pg_exporter/files/pg_exporter_fast.yml): metrics with shorter cache time definitions.




### `pg_exporter_port`

PG-exposure listen to Port, type: `int`, level: C, default value: `9630`.




### `pg_exporter_params`

Extra params for PG-exporter URL , type: `string`, level: C/I, default value: `"sslmode=disable"`.




### `pg_exporter_url`

Monitor target pgurl(override), type: `string`, level: C/I, default value: `""`.

The PG URL used by PG-exporter to connect to the database should be the URL to access the `postgres` managed database, which is configured as an environment variable in `/etc/default/pg_exporter`.

Optional param, defaults to the empty string, if the [`pg_exporter_url`](#pg_exporter_url) option is configured, the URL will be used directly as the monitor target pgurl. Otherwise, Pigsty will generate the target URL for monitoring using the following rule:

* [`pg_monitor_username`](#pg_monitor_username): Monitor User Name
* [`pg_monitor_password`](#pg_monitor_password): Monitor User password
* [`pg_localhost`](#pg_localhost): PG listen to Local IP or Unix Socket Dir
* [`pg_port`](#pg_port): PG Listen Port
* [`pg_exorter_params`](#pg_exporter_params): Extra Params for PG-exporter

The above params will be stitched together in the following manner:

```bash
postgres://{{ pg_monitor_username }}:{{ pg_monitor_password }}@:{{ pg_port }}/postgres{% if pg_exporter_params != '' %}?{{ pg_exporter_params }}{% if pg_localhost != '' %}&host={{ pg_localhost }}{% endif %}{% endif %}
```

If the [`pg_exporter_url`](#pg_exporter_url) param is specified, Exporter will use that connection string directly.

Note: When only a specific business database needs to be monitored, you can use the PGURL of that database directly. if you need to monitor **all** business databases on a particular database ins, it is recommended to use the PGURL of the meta database `postgres`.




### `pg_exporter_auto_discovery`

Auto-database-discovery, type: `bool`, level: C/I, default value: `true`.

Enable auto-database-discovery, enabled by default. When enabled, PG Exporter automatically detects changes to the list of databases and creates a crawl connection for each database.

When off, monitoring of objects in the library is not available.

> Note that if you have many databases (100+) or a very large number of objects in the database (several k, a dozen), please carefully evaluate the overhead incurred by object monitoring.




### `pg_exporter_exclude_database`

DB auto-discovery exclusion list, type: `string`, level: C/I, default value: `"template0,template1,postgres"`.

Database name list, when auto-database-discovery is enabled, databases in this list **will not be monitored** (excluded from monitor objects).



### `pg_exporter_include_database`

Auto-database-discovery capsule list, type: `string`, level: C/I, default value: `""`.

Database name list, when auto-database-discovery is enabled, databases that are not in this column table will not be monitored.




### `pg_exporter_options`

Cli args for PG-exporter , type: `string`, level: C/I, default value:`"--log.level=info --log.format=\"logger:syslog?appname=pg_exporter&local=7\""`.




### `pgbouncer_exporter_enabled`

Pgbouncer-exporter enabled, type: `bool`, level: C, default value: `true`.




### `pgbouncer_exporter_port`

PGB-exporter listens to Port, type: `int`, level: C, default value: `9631`.





### `pgbouncer_exporter_url`

Monitor target pgurl, type: `string`, level: C/I, default value: `""`.

The DB's URL used by PGBouncer Exporter to connect, should be the URL to access the `pgbouncer` managed database. An optional parameter, default is the empty string.

Pigsty generates the target URL for monitoring by default using the following rules, if the `pgbouncer_exporter_url` option is configured, this URL will be used directly as the connection string.

```bash
PG_EXPORTER_URL='postgres://{{ pg_monitor_username }}:{{ pg_monitor_password }}@:{{ pgbouncer_port }}/pgbouncer?host={{ pg_localhost }}&sslmode=disable'
```

This option is configured as an environment variable in `/etc/default/pgbouncer_exporter`.





### `pgbouncer_exporter_options`

Cli args for PGB Exporter, type: `string`, level: C/I, default value: `"--log.level=info --log.format=\"logger:syslog?appname=pgbouncer_exporter&local=7\"`.

The INFO level log is about to be typed into syslog.

