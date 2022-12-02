# Parameters

There are 241 available parameters divide into 4 categories and 32 sections.

## Category

| Category          | Section                                       | Description                        | Count |
|-------------------|-----------------------------------------------|------------------------------------|:-----:|
| [`REDIS`](#redis) | [`REDIS_IDENTITY`](#REDIS_IDENTITY)           | REDIS Identity Parameters          |   3   |
| [`REDIS`](#redis) | [`REDIS_PROVISION`](#REDIS_PROVISION)         | REDIS Cluster Provisioning         |  14   |
| [`REDIS`](#redis) | [`REDIS_EXPORTER`](#REDIS_EXPORTER)           | REDIS Indicator Exposer            |   3   |


## Index

| ID  | Name                                                            | Section                               | Type        | Level | Comment                                                        |
|-----|-----------------------------------------------------------------|---------------------------------------|-------------|-------|----------------------------------------------------------------|
| 801 | [`redis_node`](#redis_node)                                     | [`REDIS_IDENTITY`](#redis_identity)   | int         | I     | redis node identity                                            |
| 802 | [`redis_instances`](#redis_instances)                           | [`REDIS_IDENTITY`](#redis_identity)   | instance[]  | I     | redis instances definition on this node                        |
| 810 | [`redis_fs_main`](#redis_fs_main)                               | [`REDIS_NODE`](#redis_node)           | path        | C     | main data disk for redis                                       |
| 811 | [`redis_exporter_enabled`](#redis_exporter_enabled)             | [`REDIS_NODE`](#redis_node)           | bool        | C     | install redis exporter on redis nodes                          |
| 812 | [`redis_exporter_port`](#redis_exporter_port)                   | [`REDIS_NODE`](#redis_node)           | int         | C     | default port for redis exporter                                |
| 813 | [`redis_exporter_options`](#redis_exporter_options)             | [`REDIS_NODE`](#redis_node)           | string      | C/I   | default cli args for redis exporter                            |
| 820 | [`redis_safeguard`](#redis_safeguard)                           | [`REDIS_PROVISION`](#redis_provision) | bool        | C     | set to true to disable purge                                   |
| 821 | [`redis_clean`](#redis_clean)                                   | [`REDIS_PROVISION`](#redis_provision) | bool        | C     | purge existing redis during init                               |
| 822 | [`redis_rmdata`](#redis_clean)                                  | [`REDIS_PROVISION`](#redis_provision) | bool        | C     | remove redis data dir with it?                                 |
| 823 | [`redis_mode`](#redis_mode)                                     | [`REDIS_PROVISION`](#redis_provision) | enum        | C     | standalone,cluster,sentinel                                    |
| 824 | [`redis_conf`](#redis_conf)                                     | [`REDIS_PROVISION`](#redis_provision) | string      | C     | which config template will be used                             |
| 825 | [`redis_bind_address`](#redis_bind_address)                     | [`REDIS_PROVISION`](#redis_provision) | ip          | C     | e.g 0.0.0.0, empty will use inventory_hostname as bind address |
| 826 | [`redis_max_memory`](#redis_max_memory)                         | [`REDIS_PROVISION`](#redis_provision) | size        | C/I   | max memory used by each redis instance                         |
| 827 | [`redis_mem_policy`](#redis_mem_policy)                         | [`REDIS_PROVISION`](#redis_provision) | enum        | C     | memory eviction policy                                         |
| 828 | [`redis_password`](#redis_password)                             | [`REDIS_PROVISION`](#redis_provision) | string      | C     | empty password disable password auth (masterauth & requirepass) |
| 829 | [`redis_rdb_save`](#redis_rdb_save)                             | [`REDIS_PROVISION`](#redis_provision) | string[]    | C     | RDB save cmd, disable with empty  array                        |
| 830 | [`redis_aof_enabled`](#redis_aof_enabled)                       | [`REDIS_PROVISION`](#redis_provision) | bool        | C     | enable redis AOF                                               |
| 831 | [`redis_rename_commands`](#redis_rename_commands)               | [`REDIS_PROVISION`](#redis_provision) | object      | C     | rename dangerous commands                                      |
| 832 | [`redis_cluster_replicas`](#redis_cluster_replicas)             | [`REDIS_PROVISION`](#redis_provision) | int         | C     | how much replicas per master in redis cluster ?                |


