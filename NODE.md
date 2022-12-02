# Parameters

There are 241 available parameters divide into 4 categories and 32 sections.

## Category

- [`NODE_IDENTITY`](#NODE_IDENTITY) : Node identity parameters          
- [`NODE_DNS`](#NODE_DNS)           : Node Domain Name Resolution       
- [`NODE_REPO`](#NODE_REPO)         : Node Upstream Repo
- [`NODE_PACKAGE`](#NODE_PACKAGE)   : Node Packages
- [`NODE_TUNE`](#NODE_TUNE)         : Node Tuning             
- [`NODE_ADMIN`](#NODE_ADMIN)       : Node Admin User                   
- [`NODE_TIME`](#NODE_TIME)         : Node timezone, ntp, crontab      
- [`HRPXOY`](#HRPXOY)               : Node services exposed by haproxy              
- [`DOCKER`](#DOCKER)               : Docker daemon on node             
- [`NODE_EXPORTER`](#NODE_EXPORTER) : Node Indicator Exposer            
- [`PROMTAIL`](#PROMTAIL)           : Promtail log agent        


## Index

| ID  | Name                                                            | Section                               | Type        | Level | Comment                                                        |
|-----|-----------------------------------------------------------------|---------------------------------------|-------------|-------|----------------------------------------------------------------|
| 300 | [`meta_node`](#meta_node)                                       | [`NODE_IDENTITY`](#node_identity)     | bool        | C     | mark this node as meta                                         |
| 301 | [`nodename`](#nodename)                                         | [`NODE_IDENTITY`](#node_identity)     | string      | I     | node instance identity                                         |
| 302 | [`node_cluster`](#node_cluster)                                 | [`NODE_IDENTITY`](#node_identity)     | string      | C     | node cluster identity                                          |
| 303 | [`nodename_overwrite`](#nodename_overwrite)                     | [`NODE_IDENTITY`](#node_identity)     | bool        | C     | overwrite hostname with nodename                               |
| 304 | [`nodename_exchange`](#nodename_exchange)                       | [`NODE_IDENTITY`](#node_identity)     | bool        | C     | exchange static hostname                                       |
| 310 | [`node_etc_hosts_default`](#node_etc_hosts_default)             | [`NODE_DNS`](#node_dns)               | string[]    | C     | static DNS records                                             |
| 311 | [`node_etc_hosts`](#node_etc_hosts)                             | [`NODE_DNS`](#node_dns)               | string[]    | C/I   | extra static DNS records                                       |
| 312 | [`node_dns_method`](#node_dns_method)                           | [`NODE_DNS`](#node_dns)               | enum        | C     | how to setup dns service?                                      |
| 313 | [`node_dns_servers`](#node_dns_servers)                         | [`NODE_DNS`](#node_dns)               | string[]    | C     | dynamic DNS servers                                            |
| 314 | [`node_dns_options`](#node_dns_options)                         | [`NODE_DNS`](#node_dns)               | string[]    | C     | /etc/resolv.conf options                                       |
| 320 | [`node_repo_method`](#node_repo_method)                         | [`NODE_REPO`](#node_repo)             | enum        | C     | how to use yum repo (local)                                    |
| 321 | [`node_repo_remove`](#node_repo_remove)                         | [`NODE_REPO`](#node_repo)             | bool        | C     | remove existing repo file?                                     |
| 322 | [`node_repo_local_urls`](#node_repo_local_urls)                 | [`NODE_REPO`](#node_repo)             | url[]       | C     | local yum repo url list                                        |
| 330 | [`node_packages_default`](#node_packages_default)               | [`NODE_PACKAGES`](#node_package)      | string[]    | C     | pkgs to be installed on all node                               |
| 331 | [`node_packages`](#node_packages)                               | [`NODE_PACKAGES`](#node_package)      | string[]    | C     | extra pkgs to be installed                                     |
| 332 | [`node_packages_meta`](#node_packages_meta)                     | [`NODE_PACKAGES`](#node_package)      | string[]    | G     | meta node only packages                                        |
| 333 | [`node_packages_meta_pip`](#node_packages_meta_pip)             | [`NODE_PACKAGES`](#node_package)      | string      | G     | meta node pip3 packages                                        |
| 340 | [`node_disable_firewall`](#node_disable_firewall)               | [`NODE_TUNE`](#node_tune)             | bool        | C     | disable firewall?                                              |
| 341 | [`node_disable_selinux`](#node_disable_selinux)                 | [`NODE_TUNE`](#node_tune)             | bool        | C     | disable selinux?                                               |
| 342 | [`node_disable_numa`](#node_disable_numa)                       | [`NODE_TUNE`](#node_tune)             | bool        | C     | disable numa?                                                  |
| 343 | [`node_disable_swap`](#node_disable_swap)                       | [`NODE_TUNE`](#node_tune)             | bool        | C     | disable swap?                                                  |
| 344 | [`node_static_network`](#node_static_network)                   | [`NODE_TUNE`](#node_tune)             | bool        | C     | use static DNS config?                                         |
| 345 | [`node_disk_prefetch`](#node_disk_prefetch)                     | [`NODE_TUNE`](#node_tune)             | bool        | C     | enable disk prefetch?                                          |
| 346 | [`node_kernel_modules`](#node_kernel_modules)                   | [`NODE_TUNE`](#node_tune)             | string[]    | C     | kernel modules to be installed                                 |
| 347 | [`node_tune`](#node_tune)                                       | [`NODE_TUNE`](#node_tune)             | enum        | C     | node tune mode                                                 |
| 348 | [`node_sysctl_params`](#node_sysctl_params)                     | [`NODE_TUNE`](#node_tune)             | dict        | C     | extra kernel parameters                                        |
| 350 | [`node_data_dir`](#node_data_dir)                               | [`NODE_ADMIN`](#node_admin)           | path        | C     | default data disk mountpoint                                   |
| 351 | [`node_admin_enabled`](#node_admin_enabled)                     | [`NODE_ADMIN`](#node_admin)           | bool        | G     | create admin user?                                             |
| 352 | [`node_admin_uid`](#node_admin_uid)                             | [`NODE_ADMIN`](#node_admin)           | int         | G     | admin user UID                                                 |
| 353 | [`node_admin_username`](#node_admin_username)                   | [`NODE_ADMIN`](#node_admin)           | string      | G     | admin user name                                                |
| 354 | [`node_admin_ssh_exchange`](#node_admin_ssh_exchange)           | [`NODE_ADMIN`](#node_admin)           | bool        | C     | exchange admin ssh keys?                                       |
| 355 | [`node_admin_pk_current`](#node_admin_pk_current)               | [`NODE_ADMIN`](#node_admin)           | bool        | A     | pks to be added to admin                                       |
| 356 | [`node_admin_pk_list`](#node_admin_pk_list)                     | [`NODE_ADMIN`](#node_admin)           | key[]       | C     | add current user's pkey?                                       |
| 360 | [`node_timezone`](#node_timezone)                               | [`NODE_TIME`](#node_time)             | string      | C     | node timezone                                                  |
| 361 | [`node_ntp_enabled`](#node_ntp_enabled)                         | [`NODE_TIME`](#node_time)             | bool        | C     | setup ntp on node?                                             |
| 362 | [`node_ntp_service`](#node_ntp_service)                         | [`NODE_TIME`](#node_time)             | enum        | C     | ntp mode: ntp or chrony?                                       |
| 363 | [`node_ntp_servers`](#node_ntp_servers)                         | [`NODE_TIME`](#node_time)             | string[]    | C     | ntp server list                                                |
| 364 | [`node_crontab_overwrite`](#node_crontab_overwrite)             | [`NODE_TIME`](#node_time)             | string[]    | C/I   | overwrite instead of append /etc/crontab                       |
| 365 | [`node_crontab`](#node_crontab)                                 | [`NODE_TIME`](#node_time)             | string[]    | C/I   | crontab list of node                                           |
| 681 | [`haproxy_enabled`](#haproxy_enabled)                           | [`PG_SERVICE`](#pg_service)           | bool        | C/I   | haproxy enabled ?                                              |
| 682 | [`haproxy_reload`](#haproxy_reload)                             | [`PG_SERVICE`](#pg_service)           | bool        | A     | haproxy reload instead of reset                                |
| 683 | [`haproxy_auth_enabled`](#haproxy_auth_enabled)                 | [`PG_SERVICE`](#pg_service)           | bool        | G/C   | enable auth for haproxy admin ?                                |
| 684 | [`haproxy_admin_username`](#haproxy_admin_username)             | [`PG_SERVICE`](#pg_service)           | string      | G     | haproxy admin user name                                        |
| 685 | [`haproxy_admin_password`](#haproxy_admin_password)             | [`PG_SERVICE`](#pg_service)           | string      | G     | haproxy admin password                                         |
| 686 | [`haproxy_exporter_port`](#haproxy_exporter_port)               | [`PG_SERVICE`](#pg_service)           | int         | C     | haproxy exporter listen port                                   |
| 687 | [`haproxy_client_timeout`](#haproxy_client_timeout)             | [`PG_SERVICE`](#pg_service)           | interval    | C     | haproxy client timeout                                         |
| 688 | [`haproxy_server_timeout`](#haproxy_server_timeout)             | [`PG_SERVICE`](#pg_service)           | interval    | C     | haproxy server timeout                                         |
| 370 | [`docker_enabled`](#docker_enabled)                             | [`DOCKER`](#docker)                   | bool        | C     | docker enabled?                                                |
| 371 | [`docker_cgroups_driver`](#docker_cgroups_driver)               | [`DOCKER`](#docker)                   | int         | C     | docker cgroup driver                                           |
| 372 | [`docker_registry_mirrors`](#docker_registry_mirrors)           | [`DOCKER`](#docker)                   | string      | C     | docker registry mirror location                                |
| 373 | [`docker_image_cache`](#docker_image_cache)                     | [`DOCKER`](#docker)                   | string      | C     | docker image cache tarball                                     |
| 380 | [`node_exporter_enabled`](#node_exporter_enabled)               | [`NODE_EXPORTER`](#node_exporter)     | bool        | C     | node_exporter enabled?                                         |
| 381 | [`node_exporter_port`](#node_exporter_port)                     | [`NODE_EXPORTER`](#node_exporter)     | int         | C     | node_exporter listen port                                      |
| 382 | [`node_exporter_options`](#node_exporter_options)               | [`NODE_EXPORTER`](#node_exporter)     | string      | C/I   | node_exporter extra cli args                                   |
| 390 | [`promtail_enabled`](#promtail_enabled)                         | [`PROMTAIL`](#promtail)               | bool        | C     | promtail enabled ?                                             |
| 391 | [`promtail_clean`](#promtail_clean)                             | [`PROMTAIL`](#promtail)               | bool        | C/A   | remove promtail status file ?                                  |
| 392 | [`promtail_port`](#promtail_port)                               | [`PROMTAIL`](#promtail)               | int         | G     | promtail listen port                                           |
| 393 | [`promtail_options`](#promtail_options)                         | [`PROMTAIL`](#promtail)               | string      | C/I   | promtail cli args                                              |
| 394 | [`promtail_positions`](#promtail_positions)                     | [`PROMTAIL`](#promtail)               | string      | C     | path to store promtail status file                             |









--------------------------------

# NODES


Pigsty provides host provisioning and monitoring functions.
The [`nodes.yml`](playbook.md#nodes) playbook can be executed to configure the node to the corresponding state and incorporate it into the Pigsty monitor system.


----------------

## `NODE_IDENTITY`

Each node has **identity parameters** that are configured through the parameters in `<cluster>.hosts` and `<cluster>.vars`.

Pigsty uses **IP** as a unique identifier for **database nodes**. **This IP must be the IP that the database instance listens to and serves externally**, but it is inappropriate to use a public IP. Users can also indirectly operate the management target node through an SSH tunnel or springboard machine transit. However, the primary IPv4 is still the core identity of the node when identifying the database node. **This is very important**. The IP is the `inventory_hostname` of the host in the inventory, which is reflected as the `key` in the `<cluster>.hosts` object.

In the Pigsty monitor system, nodes also have two crucial identity parameters: [`nodename`](#nodename) and [`node_cluster`](#node_cluster). These will be used in the monitor system as the node's **instance identity** (`ins`) and **cluster identity** (`cls`). Pigsty uses node-exclusive 1:1 deployment by default, so the identity params of the instances (`pg_cluster` and `pg_instance`) can be borrowed to the `ins` and `cls` tags of the nodes via the [`pg_hostname`](#pg_hostname) parameter.

[`nodename`](#nodename) and [`node_cluster`](#node_cluster) are not mandatory; when left blank or empty, [`nodename`](#nodename) will use the node's current hostname, while [`node_cluster`](#node_cluster) will use the fixed default value: `nodes`.

|              Name               |   Type   | Level | Necessity    | Comment               |
| :-----------------------------: | :------: | :---: | ------------ | --------------------- |
|      `inventory_hostname`       |   `ip`   | **-** | **Required** | **Node IP**           |
|     [`nodename`](#nodename)     | `string` | **I** | Optional     | **Node Name**         |
| [`node_cluster`](#node_cluster) | `string` | **C** | Optional     | **Node cluster name** |

The following cluster config declares a three-node node cluster:

```yaml
node-test:
  hosts:
    10.10.10.11: { nodename: node-test-1 }
    10.10.10.12: { nodename: node-test-2 }
    10.10.10.13: { nodename: node-test-3 }
  vars:
    node_cluster: node-test
```






### `meta_node`

This node is a meta node, type: `bool`, level: C, default value: `false`.

Nodes under the `meta` grouping carry this flag in the inventory by default. Nodes with this flag will be additionally configured at node [package installation](#node_packages_default) with:

Install the RPM pkgs specified by [`node_packages_meta`](#node_packages_meta) and install the Python pkgs set by [`node_packages_meta_pip`](#node_packages_meta_pip).




### `nodename`

Specifies the node name, type: `string`, level: I, the default value is `null`.

Null or empty string means `nodename` will be set to node's current hostname.

no name is specified for the node, and the existing Hostname is used directly as the node name.

The node name `nodename` will be used as the name of the node instance (`ins` tag) in the Pigsty monitor system. In addition, if [`nodename_overwrite`](#nodename_overwrite) is true, the node name will also be used as the HOSTNAME.

Note: If the [`pg_hostname`](#pg_hostname) option is enabled, Pigsty will borrow the identity parameter of the one-by-one corresponding PG instance on the current node, such as `pg-test-1`, as the node name when initializing the node.




### `node_cluster`

Node cluster name, type: `string`, level: C, default value: `"nodes"`.

The default null value will directly use the fixed value `nodes` as the node cluster identity.

The node cluster name `node_cluster` will be used as the node cluster (`cls`) label in the Pigsty monitor system.

Note: If the [`pg_hostname`](#pg_hostname) option is enabled, Pigsty will borrow the identity parameter of the one-by-one corresponding PG cluster on the current node, such as `pg-test`, as the node cluster name when initializing the node.





### `nodename_overwrite`

Override machine HOSTNAME with node name, type: `bool`, level: C, default value: `true`.

Defaults to `true`, a non-empty node name [`nodename`](#nodename) will override the current hostname of the node.

No changes are made to the hostname if the [`nodename`](#nodename) parameter is undefined, empty, or an empty string.




### `nodename_exchange`

Exchange hostnames between playbook nodes, type: `bool`, level: C, default value: `false`.

When this parameter is enabled, node names are exchanged between the same group of nodes executing the [`nodes.yml`](playbook.md#nodes#nodes) playbook, written to `/etc/hosts`.




----------------

## `NODE_DNS`

Pigsty configs static DNS records and dynamic DNS resolver for the nodes.

If you already have a DNS server, set [`node_dns_method`](#node_dns_method) to `none` to disable dynamic DNS setup.



### `node_etc_hosts`

DNS records specific to the cluster instance level, type: `string[]`, level: C/I, default value is an empty array `[]`.

[`node_etc_hosts`](#node_etc_hosts) is an array. Each element is a string shaped like an `ip domain_name`, representing a DNS resolution record. Each of which is written to `/etc/hosts` when the machine node is initialized, suitable for cluster/instance specific records.



### `node_etc_hosts_default`

Write to static DNS resolution of the machine, type: `string[]`, level: C, default value:

```yaml
node_etc_hosts_default:                 # static dns records in /etc/hosts
  - 10.10.10.10 meta pigsty c.pigsty g.pigsty l.pigsty p.pigsty a.pigsty cli.pigsty lab.pigsty api.pigsty
```

[`node_etc_hosts_default`](#node_etc_hosts_default) is an array. Each element is a string shaped like an `ip domain_name`, representing a DNS resolution record. Each of which is written to `/etc/hosts` when the machine node is initialized, suitable for global config of infra addresses.

Make sure to write a DNS record like `10.10.10.10 pigsty yum.pigsty` to `/etc/hosts` to ensure that the local yum repo can be accessed using the domain name before the DNS Nameserver starts.






### `node_dns_method`

Config DNS server, type: `enum`, level: C, default value: `"add"`.

The default config of dynamic DNS servers for machine nodes has three modes:

* `add`: Append the records in [`node_dns_servers`](#node_dns_servers) to `/etc/resolv.conf` and keep the existing DNS servers. (default)
* `overwrite`: Overwrite `/etc/resolv.conf` with the record in [`node_dns_servers`](#node_dns_servers)
* `none`: If a DNS server is provided in the production env, the DNS server config can be skipped.




### `node_dns_servers`

Config dynamic DNS server list, type: `string[]`, level: C, default value is `10.10.10.10`.

Pigsty adds meta nodes as DNS Server by default, and DNSMASQ on the meta node responds to DNS requests in the env.

```
node_dns_servers: # dynamic nameserver in /etc/resolv.conf
  - 10.10.10.10
```





### `node_dns_options`

If [`node_dns_method`](#node_dns_method) is configured as `add` or `overwrite`, the records in this config entry will be appended or overwritten to `/etc/resolv.conf`. Please see the Linux doc for `/etc/resolv.conf` for the exact format.

The default parsing options added by Pigsty:

```bash
- options single-request-reopen timeout:1 rotate
- domain service.consul
```








----------------
## `NODE_REPO`

Pigsty configure yum repos & install packages from it.




### `node_repo_method`

A node using Yum repo, type: `enum`, level: C, default value: `"local"`.

The machine node Yum software repo is configured in three modes:

* `local`: Use the local Yum repo on the meta node, the default behavior (recommended).
* `public`: To install using internet sources, write the public repo in `repo_upstream` to `/etc/yum.repos.d/`.
* `none`: No config and modification of local repos.




### `node_repo_remove`

Remove nodes with existing Yum repos, type: `bool`, level: C, default value: `true`.

If enabled, Pigsty will move repo file in `/etc/yum.repos.d` to backup dir: `/etc/yum.repos.d/backup`




### `node_repo_local_urls`

URL address of the local repo, type: `url[]`, level: C, default value is `local`.

[`node_repo_method`](#node_repo_method) configured as `local`, the Repo file URLs listed here will be downloaded to `/etc/yum.repos.d`.

Here is an array of Repo File URLs that Pigsty will add by default to the machine's source config for the local Yum repos on the meta node.

```
node_repo_local_urls:
  - http://yum.pigsty/pigsty.repo
```





----------------

## `NODE_PACKAGE`

This section describe which packages to install.


### `node_packages`

List of packages that are specific to nodes, type: `string[]`, level: C, default value: `[]`

Like [`node_packages_default`](#node_packages_default), the former is usually configured globally, while [`node_packages`](#node_packages) makes exceptions for specific nodes.



### `node_packages_default`

List of packages that all nodes are installed by default, type: `string[]`, level: C, default value:

The package list is an array, but each element can contain multiple pkgs separated by **commas**. The list of pkgs installed by Pigsty by default is as follows:

<details><summary>RHEL7 node packages</summary>

```yaml
- chrony,zip,unzip,bzip2,lz4,netcat,pv,jq,wget,sshpass,uuid,make,patch,bash,lsof,git,ftp,perf,rsync,ca-certificates
- numactl,grubby,vim-minimal,sysstat,dstat,iotop,bind-utils,net-tools,tcpdump,socat,ipvsadm,telnet,perf,nvme-cli
- python3,python3-pip,python3-requests,python3-psycopg2,python3-etcd,python3-consul,python3-urllib3,python3-idna,python36-pyOpenSSL
- readline,zlib,openssl,openssl-libs,openssh-clients,node_exporter,consul,etcd,promtail
```

</details>


<details><summary>RHEL8 node packages</summary>

```yaml
- chrony,zip,unzip,bzip2,lz4,netcat,pv,jq,wget,sshpass,uuid,make,patch,bash,lsof,git,ftp,perf,rsync,ca-certificates
- numactl,grubby,vim-minimal,sysstat,dstat,iotop,bind-utils,net-tools,tcpdump,socat,ipvsadm,telnet,perf,nvme-cli
- python3,python3-pip,python3-requests,python3-psycopg2,python3-etcd,python3-consul,python3-urllib3,python3-idna,python3-pyOpenSSL
- readline,zlib,openssl,openssl-libs,openssh-clients,node_exporter,consul,etcd,promtail
```

</details>


<details><summary>RHEL9 node packages</summary>

```yaml
- chrony,zip,unzip,bzip2,lz4,netcat,pv,jq,wget,sshpass,uuid,make,patch,bash,lsof,git,ftp,perf,rsync,ca-certificates
- numactl,grubby,vim-minimal,sysstat,dstat,iotop,bind-utils,net-tools,tcpdump,socat,ipvsadm,telnet,perf,nvme-cli
- python3,python3-pip,python3-requests,python3-psycopg2,python3-etcd,python3-consul,python3-urllib3,python3-idna,python3-pyOpenSSL
- readline,zlib,openssl,openssl-libs,openssh-clients,node_exporter,consul,etcd,promtail
```

</details>




### `node_packages_meta`

List of packages that will be installed on meta nodes, type: `string[]`, level: G, default value:

<details><summary>RHEL7 meta packages</summary>

```yaml
- grafana,prometheus2,alertmanager,loki,nginx_exporter,blackbox_exporter,pushgateway
- nginx,pgbadger,dnsmasq,coreutils,diffutils,python3-psycopg3,postgresql14,redis
- ansible,polysh
```

</details>


<details><summary>RHEL8 meta packages</summary>

```yaml
- grafana,prometheus2,alertmanager,loki,nginx_exporter,blackbox_exporter,pushgateway
- nginx,ansible,pgbadger,dnsmasq,coreutils,diffutils,python3-psycopg3,python38-jmespath
- postgresql14,redis
```

</details>


<details><summary>RHEL9 meta packages</summary>

```yaml
- grafana,prometheus2,alertmanager,loki,nginx_exporter,blackbox_exporter,pushgateway
- nginx,ansible,pgbadger,dnsmasq,coreutils,diffutils,python3-psycopg3,python3-jmespath,python3-pip
- postgresql14,redis
```

</details>




### `node_packages_meta_pip`

Package installed on the meta node via pip3, type: `string`, level: G, default value: `"jupyterlab"`.

The package will be downloaded to [`{{ nginx_home }}`](#nginx_home)/[`{{ repo_name }}`](#repo_name)/`python` dir and then installed uniformly.

Currently, `jupyterlab` will be installed by default, providing a complete Python runtime env.

!> `jupyterlab` is not installed on el8, el9 by default.






----------------

## `NODE_TUNE`

Configure some features, kernel modules, and tuning templates on the node.



### `node_disable_firewall`

Turn off node firewall, type: `bool`, level: C, default value: `true`, please keep it off.





### `node_disable_selinux`

Close node SELINUX, type: `bool`, level: C, default value: `true`, please keep it off.




### `node_disable_numa`

Close the node NUMA, type: `bool`, level: C, default value: `false`.

Boolean flag, default is not off. Note that turning off NUMA requires a reboot of the machine before it can take effect!

If you don't know how to set the affinity with a specific CPU core, it is recommended to turn off NUMA when using the database in a production env.





### `node_disable_swap`

Turn off node SWAP, type: `bool`, level: C, default value: `false`.

Turning off SWAP is not recommended and can be done to improve performance if there is enough memory and the database is deployed exclusively.

SWAP should be disabled when your node is used for a Kubernetes deployment.





### `node_static_network`

Use static DNS servers, Type: `bool`, Level: C, Default: `true`, Enabled by default.

Enabling static networking means that machine reboots will not overwrite your DNS Resolv config with NIC changes. It is recommended to allow for it.





### `node_disk_prefetch`

Enable disk pre-reading, type: `bool`, level: C, default value: `false`, not enabled by default.

Instances deployed against HDDs optimize throughput and are recommended to be enabled when using HDDs.






### `node_kernel_modules`

Enabled kernel module, type: `string[]`, level: C, default value:

An array consisting of kernel module names declaring the kernel modules that need to be installed on the node. Pigsty will enable the following kernel modules by default:

```yaml
node_kernel_modules: [ softdog, ip_vs, ip_vs_rr, ip_vs_wrr, ip_vs_sh ]
```



### `node_tune`

Node tuning mode, type: `enum`, level: C, default value: `"tiny"`.


Prefabricated solutions for machine tuning, based on the `tuned` service. There are four pre-production models:

* `tiny`: Micro Virtual Machine
* `oltp`: Regular OLTP templates with optimized latency
* `olap `: Regular OLAP templates to optimize throughput
* `crit`: Core financial business templates, optimizing the number of dirty pages

Usually, the database tuning template [`pg_conf`](#pg_conf) should be paired with the node tuning template: [`node_tune`](#node_tune)




### `node_sysctl_params`

OS kernel parameter, type: `dict`, level: C, default value is an empty dictionary.

Dictionary K-V structure, Key is kernel `sysctl` parameter name, Value is the parameter value.

You can also define sysctl parameters with tuned profile






----------------

## `NODE_ADMIN`

This section is about admin users and it's credentials.



### `node_data_dir`

Mountpoint of major data disk, level: C, default value: `/data`.

If specified, this path will be used as major data disk mountpoint.

And a dir will be created and throwing a warning if path not exists.

The data dir is owned by root with mode `0777`.




### `node_admin_enabled`

Create admin user, type: `bool`, level: G, default value: `true`.

To create an admin user on each node (password-free sudo and ssh),  an admin user named `dba (uid=88)` will be created, which can access other nodes in the env and perform sudo from the meta node via SSH password-free.




### `node_admin_uid`

Admin user UID, type: `int`, level: G, default value: `88`, note UID namespace conflict.




### `node_admin_username`

Admin username, type: `string`, level: G, default value: `"dba"`.





### `node_admin_ssh_exchange`

Exchange node admin SSH keys between instances, type: `bool`, level: C, default value: `true`.

When enabled, Pigsty will exchange SSH public keys between members during playbook execution, allowing admins [`node_admin_username`](#node_admin_username) to access each other from different nodes.




### `node_admin_pk_current`

Whether to add the public key of the current node & user to the admin account, type: `bool`, level: A, default value: `true`.

When enabled, on the current node, the SSH public key (`~/.ssh/id_rsa.pub`) of the current user is copied to the `authorized_keys` of the target node admin user.

When deploying in a production env, be sure to pay attention to this parameter, which installs the default public key of the user currently executing the command to the admin user of all machines.




### `node_admin_pk_list`

The list of public keys for login able admin, type: `key[]`, level: C, default value is an empty array; the demo has the default public key for `vagrant` users.

Each element of the array is a string containing the key written to the admin user `~/.ssh/authorized_keys`, and the user with the corresponding private key can log in as an admin user.

When deploying in production envs, be sure to note this parameter and add only trusted keys to this list.







----------------

## `NODE_TIME`

Correct time is critial for a database, so we setup `chronyd` on all nodes.

If the node is already configured with an NTP server, you can configure [`node_ntp_enabled`](#node_dns_method) to `false` to skip the setting of the NTP service.



### `node_timezone`

NTP time zone setting, type: `string`, level: C, default value is null. (leave original timezone setting)

The default time zone used in the demo is `"Asia/Hong_Kong"` please adjust it according to your actual situation.
(Please don't use `Asia/Shanghai` time zone, the abbreviation CST will cause a series of log time zone parsing problems)

Select `false`, or leave it blank, and Pigsty will not modify the time zone config of this node.




### `node_ntp_enabled`

Is the NTP service configured? , type: `bool`, level: C, default value: `true`.

Value is  `true`: Pigsty will override the node's `/etc/ntp.conf` or `/etc/chrony.conf` by filling in the NTP server specified by [`node_ntp_servers`](#node_ntp_servers).

If the server node is already configured with an NTP server, it is recommended to turn it off and use the original NTP server.




### `node_ntp_service`

NTP service type: `ntp` or `chrony`, type: `enum`, level: C, default value: `"ntp"`.

Specify the type of NTP service used by the system; by default, `ntp` is used as the time service:

* `ntp`: Traditional NTP Service
* `chrony`: Time services used by CentOS 7/8 by default

It only takes effect if [`node_ntp_enabled`](#node_ntp_enabled) is true.



### `node_ntp_servers`

List of NTP servers, type: `string[]`, level: C, default value:

```yaml
- pool cn.pool.ntp.org iburst
- pool pool.ntp.org iburst
- pool time.pool.aliyun.com iburst
- server 10.10.10.10 iburst
```

It only takes effect if [`node_ntp_enabled`](#node_ntp_enabled) is true.

You can use `${meta_ip}` to sync time with meta node ntp service, but it's not recommended.




### `node_crontab_overwrite`

Overwrite instead of append /etc/crontab, type: `bool`, level: C/I, default value: `true`

if true, records in [`node_crontab`](#node_crontab) will render to`/etc/crontab` instead of appending to it.




### `node_crontab`

Crontab of this node, type: `string[]`, level: C/I, default value: `[]`

Each element of the array is a string in `/etc/crontab`.





----------------

## `HAPROXY`



### `haproxy_enabled`

Enable Haproxy, type: `bool`, tier: C/I, default value: `true`.

Pigsty deploys Haproxy on all database nodes by default, enabling Haproxy LB only on specific instance/nodes by overriding ins-level variables.




### `haproxy_reload`

Reload Haproxy config, type: `bool`, level: A, default value: `true`.

If turned off, Pigsty will not perform Reload operation after rendering the HAProxy config file, and users can check it by themselves.




### `haproxy_auth_enabled`

Enable auth for Haproxy, type: `bool`, level: G/C, default value: `false`.

Not enabled by default, we recommend enabling it in production envs or adding access control to Nginx or other access layers.




### `haproxy_admin_username`

HAproxy admin user name, type: `string`, level: G, default value: `"admin"`.





### `haproxy_admin_password`

HAproxy admin user password, type: `string`, level: G, default value: `"pigsty"`.





### `haproxy_exporter_port`

HAproxy-exporter listen port, type: `int`, tier: C, default value: `9101`.




### `haproxy_client_timeout`

HAproxy client timeout, type: `interval`, level: C, default value: `"24h"`.





### `haproxy_server_timeout`

HAproxy server timeout, type: `interval`, level: C, default value: `"24h"`.









----------------

## `DOCKER`

Pigsty install docker on all meta nodes by default, disabled on common nodes by default.




### `docker_enabled`

Enable docker on current node? type: `bool`, level: C, default value: `false`. default `true` on meta nodes.




### `docker_cgroups_driver`

CGroup drivers for docker, type: `string`, level: C, default value: `systemd`.



### `docker_registry_mirrors`

Docker registry mirror list, type: `string[]`, level:`C`, default value: `[]`.




### `docker_image_cache`

Local image cache, type: `string`, level: C, default value: `"/var/pigsty/docker.tar.lz4"`.

The local image cache will be loaded into docker when the target path exists.




----------------
## `NODE_EXPORTER`


NodeExporter is used to collect monitor metrics data from the host.



### `node_exporter_enabled`

Enable node indicator collector, type: `bool`, level: C, default value: `true`.




### `node_exporter_port`

NodeExposure Port, type: `int`, level: C, default value: `9100`.




### `node_exporter_options`

Node metrics collection option, type: `string`, level: C/I, default value: `"--no-collector.softnet --no-collector.nvme --collector.ntp --collector.tcpstat --collector.processes"`

Pigsty enables `ntp`, `tcpstat`, `processes` three extra metrics, collectors, by default, and disables `softnet`, `nvme` two default metrics collectors.






----------------

## `PROMTAIL`

Host log collection component, used with [Loki](#loki) infrastructure config.



### `promtail_enabled`

Enable Protail log collection service at the current node, type: `bool`, level: C, default value: `true`.

When [`promtail`](#promtail) is enabled, Pigsty will generate a config file for Promtail, as defined in the inventory, to grab the following logs and send them to the Loki instance specified by [`loki_endpoint`](#loki_endpoint).

* `INFRA`: Infra logs, collected only on meta nodes.
    * `nginx-access`: `/var/log/nginx/access.log`
    * `nginx-error`: `/var/log/nginx/error.log`
    * `grafana`: `/var/log/grafana/grafana.log`

* `NODES`: Host node logs, collected on all nodes.
    * `syslog`: `/var/log/messages`
    * `dmesg`: `/var/log/dmesg`
    * `cron`: `/var/log/cron`

* `PGSQL`: PostgreSQL logs, collected when a node is defined with `pg_cluster`.
    * `postgres`: `/pg/data/log/*.csv`
    * `patroni`: `/pg/log/patroni.log`
    * `pgbouncer`: `/var/log/pgbouncer/pgbouncer.log`

* `REDIS`: Redis logs, collected when a node is defined with `redis_cluster`.
    * `redis`: `/var/log/redis/*.log`

!> Some Log directory are customizable according to [`pg_log_dir`](#pg_log_dir), [`patroni_log_dir`](#patroni_log_dir), [`pgbouncer_log_dir`](#pgbouncer_log_dir), [`redis_log_dir`](#redis_log_dir).



### `promtail_clean`

Remove existing state information when installing protail, type: `bool`, level: C/A, default value: `false`.

The default is not to clean up; when you choose to clean up, Pigsty will remove the existing state file [`promtail_positions`](#promtail_positions) when deploying Promtail, which means that Promtail will recollect all logs on the current node and send them to Loki.




### `promtail_port`

The default port used by promtail, type: `int`, level: G, default value: `9080`.




### `promtail_options`

Promtail CLI param, type: `string`, level: C/I, default value: `"-config.file=/etc/promtail.yml -config.expand-env=true"`.

Extra CLI params passed in when running the protail database, default value: `'-config.file=/etc/promtail.yml -config.expand-env=true'`.

There are already params for specifying the config file path and expanding the environment variables in the config file, which are not recommended to be modified.



### `promtail_positions`

Path to promtail status file, type: `string`, level: C, default value:`"/var/log/positions.yaml"`

Promtail records the consumption offsets of all logs, which are periodically written to the file specified by [`promtail_positions`](#promtail_positions).









