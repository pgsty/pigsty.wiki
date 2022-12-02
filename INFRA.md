# Parameters

There are 241 available parameters divide into 4 categories and 32 sections.

## Category

| Category          | Section                                       | Description                        | Count |
|-------------------|-----------------------------------------------|------------------------------------|:-----:|
| [`INFRA`](#infra) | [`META`](#META)                               | Metadata                           |   4   |
| [`INFRA`](#infra) | [`REPO`](#REPO)                               | Local source infra                 |   7   |
| [`INFRA`](#infra) | [`CA`](#CA)                                   | Public-Private Key Infra           |   5   |
| [`INFRA`](#infra) | [`NGINX`](#NGINX)                             | Nginx Web Server                   |   5   |
| [`INFRA`](#infra) | [`NAMESERVER`](#NAMESERVER)                   | DNS Server                         |   2   |
| [`INFRA`](#infra) | [`PROMETHEUS`](#PROMETHEUS)                   | Monitoring Time Series Database    |   8   |
| [`INFRA`](#infra) | [`EXPORTER`](#EXPORTER)                       | Universal Exporter Config          |   3   |
| [`INFRA`](#infra) | [`GRAFANA`](#GRAFANA)                         | Grafana Visualization Platform     |   9   |
| [`INFRA`](#infra) | [`LOKI`](#LOKI)                               | Loki log collection platform       |   6   |
| [`INFRA`](#infra) | [`DCS`](#DCS)                                 | Distributed Config Storage Meta DB |   7   |



## Index

| ID  | Name                                                            | Section                               | Type        | Level | Comment                                                        |
|-----|-----------------------------------------------------------------|---------------------------------------|-------------|-------|----------------------------------------------------------------|
| 100 | [`version`](#)                                                  | [`META`](#meta)                       | string      | G     | pigsty version string                                          |
| 101 | [`meta_ip`](#)                                                  | [`META`](#meta)                       | ip          | G     | primary meta node ip address                                   |
| 102 | [`region`](#)                                                   | [`META`](#meta)                       | string      | G     | upstream mirror region: default|china|europe                    |
| 103 | [`proxy_env`](#proxy_env)                                       | [`META`](#meta)                       | dict        | G     | proxy environment variables                                    |
| 110 | [`ca_method`](#ca_method)                                       | [`CA`](#ca)                           | enum        | G     | ca mode: none,create,copy,recreate                             |
| 111 | [`ca_cn`](#ca_cn)                                               | [`CA`](#ca)                           | string      | G     | ca common name, pigsty-ca by default                           |
| 112 | [`cert_validity`](#cert_validity)                               | [`CA`](#ca)                           | interval    | G     | cert validity, 20 years by default                             |
| 120 | [`nginx_enabled`](#nginx_enabled)                               | [`NGINX`](#nginx)                     | bool        | C/I   | enable nginx web server                                        |
| 121 | [`nginx_home`](#nginx_home)                                     | [`NGINX`](#nginx)                     | path        | G     | nginx home dir (/www)                                          |
| 122 | [`nginx_port`](#nginx_port)                                     | [`NGINX`](#nginx)                     | int         | G     | nginx listen address (80)                                      |
| 123 | [`nginx_upstream`](#nginx_upstream)                             | [`NGINX`](#nginx)                     | upstream[]  | G     | nginx upstream definition                                      |
| 124 | [`nginx_indexes`](#nginx_indexes)                               | [`NGINX`](#nginx)                     | app[]       | G     | nginx index page nav entries                                   |
| 130 | [`repo_name`](#repo_name)                                       | [`REPO`](#repo)                       | string      | G     | local yum repo name                                            |
| 131 | [`repo_address`](#repo_address)                                 | [`REPO`](#repo)                       | string      | G     | external access port of repo                                   |
| 132 | [`repo_rebuild`](#repo_rebuild)                                 | [`REPO`](#repo)                       | bool        | A     | rebuild local yum repo                                         |
| 133 | [`repo_remove`](#repo_remove)                                   | [`REPO`](#repo)                       | bool        | A     | remove existing repo file                                      |
| 134 | [`repo_upstream`](#repo_upstream)                               | [`REPO`](#repo)                       | repo[]      | G     | list of upstream yum repo definition                           |
| 135 | [`repo_packages`](#repo_packages)                               | [`REPO`](#repo)                       | string[]    | G     | packages to be downloaded                                      |
| 136 | [`repo_url_packages`](#repo_url_packages)                       | [`REPO`](#repo)                       | url[]       | G     | pkgs to be downloaded via url                                  |
| 140 | [`nameserver_enabled`](#nameserver_enabled)                     | [`NAMESERVER`](#nameserver)           | bool        | C/I   | enable dnsmasq on meta node                                    |
| 141 | [`dns_records`](#dns_records)                                   | [`NAMESERVER`](#nameserver)           | string[]    | G     | dynamic DNS records                                            |
| 150 | [`prometheus_enabled`](#prometheus_enabled)                     | [`PROMETHEUS`](#prometheus)           | bool        | C/I   | enable Prometheus on meta                                      |
| 151 | [`prometheus_data_dir`](#prometheus_data_dir)                   | [`PROMETHEUS`](#prometheus)           | path        | G     | prometheus data dir                                            |
| 152 | [`prometheus_options`](#prometheus_options)                     | [`PROMETHEUS`](#prometheus)           | string      | G     | prometheus cli args                                            |
| 153 | [`prometheus_reload`](#prometheus_reload)                       | [`PROMETHEUS`](#prometheus)           | bool        | A     | prom reload instead of init                                    |
| 154 | [`prometheus_sd_method`](#prometheus_sd_method)                 | [`PROMETHEUS`](#prometheus)           | enum        | G     | consul                                                         |
| 155 | [`prometheus_scrape_interval`](#prometheus_scrape_interval)     | [`PROMETHEUS`](#prometheus)           | interval    | G     | prom scrape interval (10s)                                     |
| 156 | [`prometheus_scrape_timeout`](#prometheus_scrape_timeout)       | [`PROMETHEUS`](#prometheus)           | interval    | G     | prom scrape timeout (8s)                                       |
| 157 | [`prometheus_sd_interval`](#prometheus_sd_interval)             | [`PROMETHEUS`](#prometheus)           | interval    | G     | prom discovery refresh interval                                |
| 160 | [`exporter_install`](#exporter_install)                         | [`EXPORTER`](#exporter)               | enum        | G     | Installation of exporter                                       |
| 161 | [`exporter_repo_url`](#exporter_repo_url)                       | [`EXPORTER`](#exporter)               | string      | G     | repo url for yum install                                       |
| 162 | [`exporter_metrics_path`](#exporter_metrics_path)               | [`EXPORTER`](#exporter)               | string      | G     | URL path for exporting metrics                                 |
| 170 | [`grafana_enabled`](#grafana_enabled)                           | [`GRAFANA`](#grafana)                 | bool        | C/I   | enable grafana on meta node                                    |
| 171 | [`grafana_endpoint`](#grafana_endpoint)                         | [`GRAFANA`](#grafana)                 | url         | G     | grafana API endpoint                                           |
| 172 | [`grafana_admin_username`](#grafana_admin_username)             | [`GRAFANA`](#grafana)                 | string      | G     | grafana admin username                                         |
| 173 | [`grafana_admin_password`](#grafana_admin_password)             | [`GRAFANA`](#grafana)                 | string      | G     | grafana admin password                                         |
| 174 | [`grafana_database`](#grafana_database)                         | [`GRAFANA`](#grafana)                 | enum        | G     | grafana backend database type                                  |
| 175 | [`grafana_pgurl`](#grafana_pgurl)                               | [`GRAFANA`](#grafana)                 | url         | G     | grafana backend postgres url                                   |
| 176 | [`grafana_plugin_method`](#grafana_plugin_method)               | [`GRAFANA`](#grafana)                 | enum        | G     | Install grafana plugin method                                  |
| 177 | [`grafana_plugin_cache`](#grafana_plugin_cache)                 | [`GRAFANA`](#grafana)                 | path        | G     | grafana plugins cache path                                     |
| 178 | [`grafana_plugin_list`](#grafana_plugin_list)                   | [`GRAFANA`](#grafana)                 | string[]    | G     | grafana plugins to be installed                                |
| 180 | [`loki_enabled`](#loki_enabled)                                 | [`LOKI`](#loki)                       | bool        | C/I   | enable loki on meta node                                       |
| 180 | [`loki_endpoint`](#loki_endpoint)                               | [`LOKI`](#loki)                       | url         | G     | loki endpoint to receive log                                   |
| 181 | [`loki_clean`](#loki_clean)                                     | [`LOKI`](#loki)                       | bool        | A     | remove existing loki data                                      |
| 182 | [`loki_options`](#loki_options)                                 | [`LOKI`](#loki)                       | string      | G     | loki cli args                                                  |
| 183 | [`loki_data_dir`](#loki_data_dir)                               | [`LOKI`](#loki)                       | string      | G     | loki data path                                                 |
| 184 | [`loki_retention`](#loki_retention)                             | [`LOKI`](#loki)                       | interval    | G     | loki log keeping period                                        |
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


--------------------------------

# INFRA

Infra config deals with such issues: localYum repos, machine node base services: DNS, NTP, kernel modules, parameter tuning, admin users, installing packages, DCS Server setup, monitor infra installation, and initialization (Grafana, Prometheus, Alertmanager), global traffic portal Nginx config, etc.

Usually, the infra requirements very few modifications, and the main modification is just a text replacement of the meta node IPs, which is done in [`./configure`](/en/docs/concept/config#configure) automatically. The other occasional change is to the access domain defined in [`nginx_upstream`](#nginx_upstream). Other parameters are adjusted as needed.



----------------

## `META`

This section contains metadata of current pigsty deployments, such as pigsty version, primary meta IP address, repo mirror region, and RHEL releasever.




### `version`

Pigsty version string. type: `string`, level: G, default value: "v1.6.0-b2"

It will be used for pigsty introspection & content rendering.




### `meta_ip`

Primary meta node IP address. type: `ip`, level G, default value: `"10.10.10.10"`

The value of `meta_ip` is `10.10.10.10` by default, which is an IP placeholder and will be replaced with the current meta node primary IP address during configure procedure.

If you are using multiple meta nodes simultaneously, this parameter is used to designate a primary meta node among them.

` can be used and referenced by some other parameters:

* [`grafana_endpoint`](#grafana_endpoint)
* [`loki_endpoint`](#loki_endpoint)
* [`node_etc_hosts_default`](#node_etc_hosts_default)
* [`node_etc_hosts`](#node_etc_hosts)
* [`node_dns_servers`](#node_dns_servers)
* [`node_ntp_servers`](#node_ntp_servers)

The exact string `${meta_ip}` will be replaced with the actual value for the above parameters.




### `region`

Upstream mirror region. type: `string`, default value: `"default"`

If a region other than `default` is set, and there's a corresponding entry in `repo_upstream.[repo].baseurl`, it will be used instead of `default`.

For example, if `china` is used,  pigsty will use China mirrors designated in [`repo_upstream`](#repo_upstream) if applicable.






----------------

## `CONNECT`


### `proxy_env`

Using a proper HTTP proxy, download speeds of several MB per second can be achieved. If you have a proxy server, please configure it via `proxy_env`. The sample example is as follows.

```yaml
proxy_env: # global proxy env when downloading packages
  http_proxy: 'http://username:password@proxy.address.com'
  https_proxy: 'http://username:password@proxy.address.com'
  all_proxy: 'http://username:password@proxy.address.com'
  no_proxy: "localhost,127.0.0.1,10.0.0.0/8,192.168.0.0/16,*.pigsty,*.aliyun.com,mirrors.aliyuncs.com,mirrors.tuna.tsinghua.edu.cn,mirrors.zju.edu.cn"
```



### `ansible_host`

If you can not access your nodes directly via ssh (e.g. behind a bastion proxy), Consider using **Ansible connection parameter**

Considering using **Ansible connection parameter** if your target machine is hidden behind an SSH springboard or is not accessible via `ssh ip`.

For example, in the example below, [`ansible_host`](#ansible_host) tells Pigsty to access the target database node using an SSH alias using the `ssh node-1` method instead of the `ssh 10.10.10.11` method.
This allows you to freely specify the connection method of the database node and save the connection configuration in the `~/.ssh/config` of the admin user for independent management.

```yaml
  pg-test:
    vars: { pg_cluster: pg-test }
    hosts:
      10.10.10.11: {pg_seq: 1, pg_role: primary, ansible_host: node-1}
      10.10.10.12: {pg_seq: 2, pg_role: replica, ansible_host: node-2}
      10.10.10.13: {pg_seq: 3, pg_role: offline, ansible_host: node-3}
```

`ansible_host` is the most typical of the ansible connection parameters. Usually, as long as the user can access the target machine via `ssh <name>`, configuring the `ansible_host` variable, for instance, with a value of `<name>` and other common Ansible SSH connection parameters are shown below:

> - `ansible_host`: Specify the target machine's IP, hostname, or SSH alias.
>
> - `ansible_port`: Specify a different SSH port than 22
>
> - `ansible_user`: Specify the username to use for SSH
>
> - `ansible_ssh_pass`: SSH password (Do not store plaintext, and input from the keyboard can be specified by the -k)
>
> - `ansible_ssh_private_key_file`: SSH private key path
>
> - `ansible_ssh_common_args`: SSH General Parameters









----------------

## `CA`

Self-Signed CA used by pigsty. It is required to support advanced security features.

```bash
/etc/pki         # CA home dir
/etc/pki/ca.crt  # CA cert, all nodes
/etc/pki/ca.key  # CA key, meta nodes only (KEEP IT SAFE!)
```



### `ca_method`

CA creation method, type: `enum`, level: G, default value: `"create"`.

* `create`: Create a new CA public-private key pair, skip if exists, default.
* `recreate`: Always create a new CA public-private key pair, skip if exists
* `copy`: Copy the existing CA public and private keys from local `files/pki`
* `none`: Do nothing about CA

If you already have a pair of `ca.crt` and `ca.key`, put them under `files/pki` and set `ca_method` to `copy`.




### `ca_cn`

CA cert common name, type: `string`, level: G, default value: `"pigsty-ca"`.

Check `ca.crt` content with the following command:

```bash
openssl x509 -text -in /etc/pki/ca.crt
```




### `cert_validity`

CA cert validity time, type: `interval`, level: G, default value: `"7300d"`.

Cert validity time is 20 years by default, which is enough for most scenarios.












----------------

## `NGINX`

Pigsty exposes all Web services through Nginx: Home Page, Grafana, Prometheus, AlertManager, Consul,
and other optional tools such as PGWe, Jupyter Lab, Pgadmin, Bytebase ,and other static resource & report such as pgweb schemaspy & pgbadger

Some services on the meta node can be accessed directly through the port, bypassing Nginx, but some services can only be accessed through the Nginx proxy for security reasons. Nginx distinguishes between different services by the domain name.
If the domain name configured for each service does not resolve in the current environment, you will need to configure it in `/etc/hosts`.


### `nginx_enabled`

Enable nginx (and yum repo), type: `bool`, level: C/I, default value: `true`.

Setup nginx server on current meta node?

Set to `false` will skip it.

You can set this parameter to `false` on standby meta nodes when using multiple meta nodes


### `nginx_port`

Local repo port, type: `int`, level: G, default value: `80`.

Pigsty accesses all web services through this port on the meta node. Make sure you can access this port on the meta node.



### `nginx_home`

Local repo root, type: `path`, level: G, default value: `"/www"`.

Nginx root directory which contains static resource and repo resource.



### `nginx_upstream`

Nginx upstream server, Type: `upstream[]`, Level: G, default value:

```yaml
nginx_upstream:                  # domain names and upstream servers
  - { name: home         , domain: pigsty      , endpoint: "10.10.10.10:80"   }
  - { name: grafana      , domain: g.pigsty    , endpoint: "10.10.10.10:3000" }
  - { name: loki         , domain: l.pigsty    , endpoint: "10.10.10.10:3100" }
  - { name: prometheus   , domain: p.pigsty    , endpoint: "10.10.10.10:9090" }
  - { name: alertmanager , domain: a.pigsty    , endpoint: "10.10.10.10:9093" }
  - { name: consul       , domain: c.pigsty    , endpoint: "127.0.0.1:8500"   } #== ^ required ==#
```

Each record contains three subsections: `name`, `domain`, and `endpoint`, representing the component name, the external access domain, and the internal TCP port, respectively.

The `name` definition of the default record is fixed and referenced by hard-coding, do not modify it. Upstream server records with other names can be added at will.

The `domain` is the domain name that should be used for external access to this upstream server. When accessing the Pigsty Web service, the domain name should be used to access it through the Nginx proxy.

The `endpoint` is an internally reachable TCP port. During the Configure, the placeholder IP `10.10.10.10` will be replaced with the meta node IP.




### `nginx_indexes`

List of applications displayed in the home navigation bar, type: `app[]`, level: G, default value:

```yaml
nginx_indexes:                            # application nav links on home page
  - { name: Explain    , url : '/pev.html'                      , comment: 'postgres explain visualizer' }
  - { name: Package    , url : '/pigsty'                        , comment: 'local yum repo packages'     }
  - { name: PG Logs    , url : '/logs'                          , comment: 'postgres raw csv logs'       }
  - { name: Schemas    , url : '/schema'                        , comment: 'schemaspy summary report'    }
  - { name: Reports    , url : '/report'                        , comment: 'pgbadger summary report'     }
  - { name: ISD        , url : '${grafana}/d/isd-overview'      , comment: 'noaa isd data visualization' }
  - { name: Covid      , url : '${grafana}/d/covid-overview'    , comment: 'covid data visualization'    }
```

Each record is rendered as a navigation link to the Pigsty home page App drop-down menu, and the apps are all optional, mounted by default on the Pigsty default server under `http://pigsty/`.
The `url` parameter specifies the URL PATH for the app, with the exception that if the `${grafana}` string is present in the URL, it will be automatically replaced with the Grafana domain name defined in [`nginx_upstream`](#nginx_upstream).







----------------
## `REPO`

Pigsty is installed on a meta node. Pigsty pulls up a localYum repo for the current environment to install RPM packages.

During initialization, Pigsty downloads all packages and their dependencies (specified by [`repo_packages`](#repo_packages)) from the Internet upstream repo (specified by [`repo_upstream`](#repo_upstream)) to [`{{ nginx_home }}`](#nginx_home) / [`{{ repo_name }}`](#repo_name)  (default is `/www/pigsty`). The total size of all dependent software is about 1GB or so.

When creating a localYum repo, Pigsty will skip the software download phase if the directory already exists and if there is a marker file named `repo_complete` in the dir.

If the download speed of some packages is too slow, you can set the download proxy to complete the first download by using the [`proxy_env`](#proxy_env) config entry or directly download the pre-packaged [offline package](/en/docs/deploy/software/offline).

The offline package is a zip archive of the `{{ nginx_home }}/{{ repo_name }}` dir `pkg.tgz`. During `configure`, if Pigsty finds the offline package `/tmp/pkg.tgz`, it will extract it to `{{ nginx_home }}/{{ repo_name }}`, skipping the software download step during installation.

The default offline package is based on CentOS 7.9.2011 x86_64; if you use a different OS, there may be RPM package conflict and dependency error problems; please refer to the FAQ to solve.




### `repo_name`

Local repo name, type: `string`, level: G, default value: `"pigsty"`. It is not recommended to modify this parameter.




### `repo_address`

Local repo external access address, type: `string`, level: G, default value: `"pigsty"`.

The address of the local yum repo for external services, either a domain name or an IP, the default is `yum. pigsty`.

If you use a domain name, you must ensure that the domain name will resolve correctly to the server where the local repo is located, i.e., the meta node.

If the local yum repo does not use the standard port 80, you need to add the port to the address and keep it consistent with the [`nginx_port`](#nginx_port) variable.

The static DNS config [`node_etc_hosts_default`](#node_etc_hosts_default) in the [nodes](/en/docs/nodes/config) parameter can be used to write the `pigsty` local repo domain name by default for all nodes in the current env.





### `repo_rebuild`

Rebuild Yum repo, type: `bool`, level: A, default value: `false`.

If `true`, then the Repo rebuild will be performed in all cases, i.e., regardless of whether the offline package exists.



### `repo_remove`

Remove existing REPO files, type: `bool`, level: A, default value: `true`.

If `true`, the existing repo in `/etc/yum.repos.d` on the meta node will be removed and backed up to the `/etc/yum.repos.d/backup` dir during the local repo initialization process.

Since the content of existing reports in the OS is not controllable, it is recommended to force the removal of existing repos and configure them explicitly via [`repo_upstream`](#repo_upstream).

When the node has other self-configured repos or needs to download some particular version of RPM packages from a specific repo, it can be set to `false` to keep the existing repos.




### `repo_upstream`

Upstream source of Yum repo, type: `repo[]`, level: G.

It can be used for el7, el8, el9. repo file are added only if server's relesever match `.releases` field.

And the `baseurl` can be altered by parameter [`region`](#region) if applicable.

```yaml
repo_upstream:                    # where to download #
  - { name: base           ,description: 'EL 7 Base'         ,category: nodes, releases: [7    ] ,baseurl: { default: 'http://mirror.centos.org/centos/$releasever/os/$basearch/'                    , china: 'https://mirrors.tuna.tsinghua.edu.cn/centos/$releasever/os/$basearch/'       , europe: 'https://mirrors.xtom.de/centos/$releasever/os/$basearch/'           }}
  - { name: updates        ,description: 'EL 7 Updates'      ,category: nodes, releases: [7    ] ,baseurl: { default: 'http://mirror.centos.org/centos/$releasever/updates/$basearch/'               , china: 'https://mirrors.tuna.tsinghua.edu.cn/centos/$releasever/updates/$basearch/'  , europe: 'https://mirrors.xtom.de/centos/$releasever/updates/$basearch/'      }}
  - { name: extras         ,description: 'EL 7 Extras'       ,category: nodes, releases: [7    ] ,baseurl: { default: 'http://mirror.centos.org/centos/$releasever/extras/$basearch/'                , china: 'https://mirrors.tuna.tsinghua.edu.cn/centos/$releasever/extras/$basearch/'   , europe: 'https://mirrors.xtom.de/centos/$releasever/extras/$basearch/'       }}
  - { name: epel           ,description: 'EL 7 EPEL'         ,category: nodes, releases: [7    ] ,baseurl: { default: 'http://download.fedoraproject.org/pub/epel/$releasever/$basearch/'            , china: 'https://mirrors.tuna.tsinghua.edu.cn/epel/$releasever/$basearch/'            , europe: 'https://mirrors.xtom.de/epel/$releasever/$basearch/'                }}
  - { name: centos-sclo    ,description: 'EL 7 SCLo'         ,category: nodes, releases: [7    ] ,baseurl: { default: 'http://mirror.centos.org/centos/$releasever/sclo/$basearch/sclo/'             , china: 'https://mirrors.aliyun.com/centos/$releasever/sclo/$basearch/sclo/'          , europe: 'https://mirrors.xtom.de/centos/$releasever/sclo/$basearch/sclo/'    }}
  - { name: centos-sclo-rh ,description: 'EL 7 SCLo rh'      ,category: nodes, releases: [7    ] ,baseurl: { default: 'http://mirror.centos.org/centos/$releasever/sclo/$basearch/rh/'               , china: 'https://mirrors.aliyun.com/centos/$releasever/sclo/$basearch/rh/'            , europe: 'https://mirrors.xtom.de/centos/$releasever/sclo/$basearch/rh/'      }}
  - { name: baseos         ,description: 'EL 8+ BaseOS'      ,category: nodes, releases: [  8,9] ,baseurl: { default: 'https://dl.rockylinux.org/pub/rocky/$releasever/BaseOS/$basearch/os/'         , china: 'https://mirrors.aliyun.com/rockylinux/$releasever/BaseOS/$basearch/os/'      , europe: 'https://mirrors.xtom.de/rocky/$releasever/BaseOS/$basearch/os/'     }}
  - { name: appstream      ,description: 'EL 8+ AppStream'   ,category: nodes, releases: [  8,9] ,baseurl: { default: 'https://dl.rockylinux.org/pub/rocky/$releasever/AppStream/$basearch/os/'      , china: 'https://mirrors.aliyun.com/rockylinux/$releasever/AppStream/$basearch/os/'   , europe: 'https://mirrors.xtom.de/rocky/$releasever/AppStream/$basearch/os/'  }}
  - { name: extras         ,description: 'EL 8+ Extras'      ,category: nodes, releases: [  8,9] ,baseurl: { default: 'https://dl.rockylinux.org/pub/rocky/$releasever/extras/$basearch/os/'         , china: 'https://mirrors.aliyun.com/rockylinux/$releasever/extras/$basearch/os/'      , europe: 'https://mirrors.xtom.de/rocky/$releasever/extras/$basearch/os/'     }}
  - { name: epel           ,description: 'EL 8+ EPEL'        ,category: nodes, releases: [  8,9] ,baseurl: { default: 'http://download.fedoraproject.org/pub/epel/$releasever/Everything/$basearch/' , china: 'https://mirrors.tuna.tsinghua.edu.cn/epel/$releasever/Everything/$basearch/' , europe: 'https://mirrors.xtom.de/epel/$releasever/Everything/$basearch/'     }}
  - { name: powertools     ,description: 'EL 8 PowerTools'   ,category: nodes, releases: [  8  ] ,baseurl: { default: 'https://dl.rockylinux.org/pub/rocky/$releasever/PowerTools/$basearch/os/'     , china: 'https://mirrors.aliyun.com/rockylinux/$releasever/PowerTools/$basearch/os/'  , europe: 'https://mirrors.xtom.de/rocky/$releasever/PowerTools/$basearch/os/' }}
  - { name: crb            ,description: 'EL 9 CRB'          ,category: nodes, releases: [    9] ,baseurl: { default: 'https://dl.rockylinux.org/pub/rocky/$releasever/CRB/$basearch/os/'            , china: 'https://mirrors.aliyun.com/rockylinux/$releasever/CRB/$basearch/os/'         , europe: 'https://mirrors.xtom.de/rocky/$releasever/CRB/$basearch/os/'        }}
  - { name: grafana        ,description: 'Grafana'           ,category: infra, releases: [7,8,9] ,baseurl: { default: 'https://packages.grafana.com/oss/rpm'                                         , china: 'https://mirrors.tuna.tsinghua.edu.cn/grafana/yum/rpm' }}
  - { name: prometheus     ,description: 'Prometheus'        ,category: infra, releases: [7,8,9] ,baseurl: { default: 'https://packagecloud.io/prometheus-rpm/release/el/$releasever/$basearch' }}
  - { name: nginx          ,description: 'Nginx Repo'        ,category: infra, releases: [7,8,9] ,baseurl: { default: 'https://nginx.org/packages/centos/$releasever/$basearch/'                }}
  - { name: docker-ce      ,description: 'Docker CE'         ,category: infra, releases: [7,8,9] ,baseurl: { default: 'https://download.docker.com/linux/centos/$releasever/$basearch/stable'                  , china: 'https://mirrors.aliyun.com/docker-ce/linux/centos/$releasever/$basearch/stable'                     , europe: 'https://mirrors.xtom.de/docker-ce/linux/centos/$releasever/$basearch/stable'       }}
  - { name: pgdg14         ,description: 'PostgreSQL 14'     ,category: pgsql, releases: [7,8,9] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/14/redhat/rhel-$releasever-$basearch'     , china: 'https://mirrors.tuna.tsinghua.edu.cn/postgresql/repos/yum/14/redhat/rhel-$releasever-$basearch'     , europe: 'https://mirrors.xtom.de/postgresql/repos/yum/14/redhat/rhel-$releasever-$basearch' }}
  - { name: pgdg15         ,description: 'PostgreSQL 15'     ,category: pgsql, releases: [7,8,9] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-$releasever-$basearch'     , china: 'https://mirrors.tuna.tsinghua.edu.cn/postgresql/repos/yum/15/redhat/rhel-$releasever-$basearch'     , europe: 'https://mirrors.xtom.de/postgresql/repos/yum/15/redhat/rhel-$releasever-$basearch' }}
  - { name: pgdg-common    ,description: 'PostgreSQL Common' ,category: pgsql, releases: [7,8,9] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/common/redhat/rhel-$releasever-$basearch' , china: 'https://mirrors.tuna.tsinghua.edu.cn/postgresql/repos/yum/common/redhat/rhel-$releasever-$basearch' , europe: 'https://mirrors.xtom.de/postgresql/repos/yum/common/redhat/rhel-$releasever-$basearch'                             }}
  - { name: pgdg-extras    ,description: 'PostgreSQL Extra'  ,category: pgsql, releases: [7,8,9] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/common/pgdg-rhel$releasever-extras/redhat/rhel-$releasever-$basearch' , china: 'https://mirrors.tuna.tsinghua.edu.cn/postgresql/repos/yum/common/pgdg-rhel$releasever-extras/redhat/rhel-$releasever-$basearch' , europe: 'https://mirrors.xtom.de/postgresql/repos/yum/common/pgdg-rhel$releasever-extras/redhat/rhel-$releasever-$basearch' }}
  - { name: timescaledb    ,description: 'TimescaleDB'       ,category: pgsql, releases: [7,8  ] ,baseurl: { default: 'https://packagecloud.io/timescale/timescaledb/el/$releasever/$basearch'  }}
  - { name: citus          ,description: 'Citus Community'   ,category: pgsql, releases: [7,8  ] ,baseurl: { default: 'https://repos.citusdata.com/community/el/$releasever/$basearch'          }}
```





### `repo_packages`

List of software to download for Yum repo, type: `string[]`, level: G, default value: `[]`.

Each line is a set of package names separated by spaces, where the specified software will be downloaded via `repotrack`.

<details><summary>RHEL7 repo packages</summary>

```yaml
- epel-release nginx wget createrepo_c sshpass zip unzip chrony yum yum-utils  # modulemd-tools
- uuid lz4 bzip2 netcat pv jq vim-enhanced make patch bash lsof wget git tuned perf ftp lrzsz rsync nvme-cli numactl grubby sysstat dstat iotop bind-utils net-tools tcpdump socat ipvsadm telnet audit ca-certificates
- readline zlib openssl openssh-clients libyaml libxml2 libxslt libevent readline-devel zlib-devel uuid-devel libuuid-devel libxml2-devel libxslt-devel openssl-devel libicu-devel perl perl-devel perl-ExtUtils*
- grafana*.x86_64 prometheus2 pushgateway alertmanager mtail consul consul_exporter consul-template etcd dnsmasq node_exporter nginx_exporter blackbox_exporter redis_exporter # redis
- ansible python3 python3-pip python3-requests python3-psycopg2 python3-psycopg3 python3-etcd python3-consul python3-urllib3 python3-idna python36-pyOpenSSL # python3-pyOpenSSL python3-jmespath
- postgresql14* pglogical_14* postgis33_14* citus111_14* timescaledb-2-postgresql-14 # citus & tsdb not ready in el9, postgis33 available since el8+
- patroni patroni-consul patroni-etcd pgbouncer pgbadger tail_n_mail boxinfo check_postgres barman barman-cli pgFormatter pitrery pspg PyGreSQL
- pg_activity pgxnclient pgcenter emaj pgbconsole pg_bloat_check pgloader pg_cli pgquarrel # some not available on el8, el9
- pg_repack_14 pg_qualstats_14 pg_stat_kcache_14 pg_stat_monitor_14 pg_top_14 pg_track_settings_14 pg_wait_sampling_14 plsh_14 pldebugger_14 plpgsql_check_14 wal2json_14
- mysql_fdw_14 ogr_fdw_14 sqlite_fdw_14 firebird_fdw_14 hdfs_fdw_14 mongo_fdw_14 pgbouncer_fdw_14 hypopg_14 geoip_14 tdigest_14 multicorn2_14 pg_ivm_14 # osm_fdw_14 tds_fdw_14
- bgw_replstatus_14 ddlx_14 mysqlcompat_14 orafce_14 repmgr_14 pg_auto_failover_14 pg_catcheck_14 pg_cron_14 pg_fkpart_14 pg_jobmon_14 pg_partman_14 pg_permissions_14
- pg_readonly_14 pgagent_14 pgaudit16_14 pgauditlogtofile_14 pgfincore_14 powa_14 pgq_14 pgsql_tweaks_14 pgtt_14 postgresql-unit_14 postgresql_anonymizer_14 postgresql_faker_14
- pg_statement_rollback_14 system_stats_14 plproxy_14 pgmemcache_14  rum_14 hll_14 ip4r_14 prefix_14 pguri_14 topn_14 periods_14 # pgrouting_14 osm2pgrouting_14
- count_distinct_14 credcheck_14 extra_window_functions_14 logerrors_14 pg_auth_mon_14 pg_background_14 pg_bulkload_14 pg_comparator_14
- pg_prioritize_14 pgcryptokey_14 pgexportdoc_14 pgimportdoc_14 pgmp_14 pgtap_14 safeupdate_14 semver_14 set_user_14 sslutils_14 table_version_14
- clang coreutils diffutils rpm-build rpm-devel rpmlint rpmdevtools bison flex docker-ce docker-compose* # kubelet kubectl kubeadm kubernetes-cni helm
- postgresql15* postgis33_15* citus111_15* sqlite_fdw_15 wal2json_15 # timescaledb-2-postgresql-15*
```

</details>


<details><summary>RHEL8 repo packages</summary>

```yaml
repo_packages: # which packages to be included
  - epel-release nginx wget createrepo_c sshpass zip unzip chrony yum yum-utils modulemd-tools
  - uuid lz4 bzip2 netcat pv jq vim-enhanced make patch bash lsof wget git tuned perf ftp lrzsz rsync nvme-cli numactl grubby sysstat dstat iotop bind-utils net-tools tcpdump socat ipvsadm telnet audit ca-certificates
  - readline zlib openssl openssh-clients libyaml libxml2 libxslt libevent readline-devel zlib-devel uuid-devel libuuid-devel libxml2-devel libxslt-devel openssl-devel libicu-devel perl perl-devel perl-ExtUtils*
  - grafana*.x86_64 prometheus2 pushgateway alertmanager mtail consul consul_exporter consul-template etcd dnsmasq node_exporter nginx_exporter blackbox_exporter redis_exporter redis haproxy
  - ansible python3 python3-pip python3-requests python3-psycopg2 python3-psycopg3 python3-etcd python3-consul python3-urllib3 python3-idna python38-jmespath python3-pyOpenSSL
  - patroni patroni-consul patroni-etcd pgbouncer pgbadger tail_n_mail boxinfo check_postgres barman barman-cli pgFormatter pitrery pspg PyGreSQL
  - pg_activity pgxnclient pgcenter emaj pgbconsole pg_bloat_check # pgloader pg_cli pgquarrel not available on el8, el9
  - postgresql14* pglogical_14* postgis33_14* citus111_14* timescaledb-2-postgresql-14* # citus & tsdb not ready in el9, postgis33 available since el8+
  - pg_repack_14 pg_qualstats_14 pg_stat_kcache_14 pg_stat_monitor_14 pg_top_14 pg_track_settings_14 pg_wait_sampling_14 plsh_14 pldebugger_14 plpgsql_check_14 wal2json_14
  - mysql_fdw_14 ogr_fdw_14 sqlite_fdw_14 firebird_fdw_14 hdfs_fdw_14 mongo_fdw_14 pgbouncer_fdw_14 hypopg_14 geoip_14 tdigest_14 multicorn2_14 pg_ivm_14 # osm_fdw_14 tds_fdw_14
  - bgw_replstatus_14 ddlx_14 mysqlcompat_14 orafce_14 repmgr_14 pg_auto_failover_14 pg_catcheck_14 pg_cron_14 pg_fkpart_14 pg_jobmon_14 pg_partman_14 pg_permissions_14
  - pg_readonly_14 pgagent_14 pgaudit16_14 pgauditlogtofile_14 pgfincore_14 powa_14 pgq_14 pgsql_tweaks_14 pgtt_14 postgresql-unit_14 postgresql_anonymizer_14 postgresql_faker_14
  - pg_statement_rollback_14 system_stats_14 plproxy_14 pgmemcache_14  rum_14 hll_14 ip4r_14 prefix_14 pguri_14 topn_14 periods_14 # pgrouting_14 osm2pgrouting_14
  - count_distinct_14 credcheck_14 extra_window_functions_14 logerrors_14 pg_auth_mon_14 pg_background_14 pg_bulkload_14 pg_comparator_14
  - pg_prioritize_14 pgcryptokey_14 pgexportdoc_14 pgimportdoc_14 pgmp_14 pgtap_14 safeupdate_14 semver_14 set_user_14 sslutils_14 table_version_14
  - clang coreutils diffutils rpm-build rpm-devel rpmlint rpmdevtools bison flex docker-ce docker-compose* # kubelet kubectl kubeadm kubernetes-cni helm
  - postgresql15* postgis33_15* citus111_15* sqlite_fdw_15 wal2json_15 # timescaledb-2-postgresql-15*
```

</details>


<details><summary>RHEL9 repo packages</summary>

```yaml
repo_packages: # which packages to be included                                   #  what to download #
  - epel-release nginx wget createrepo_c sshpass zip unzip chrony yum yum-utils modulemd-tools
  - uuid lz4 bzip2 netcat pv jq vim-enhanced make patch bash lsof wget git tuned perf ftp lrzsz rsync nvme-cli numactl grubby sysstat dstat iotop bind-utils net-tools tcpdump socat ipvsadm telnet audit ca-certificates
  - readline zlib openssl openssh-clients libyaml libxml2 libxslt libevent readline-devel zlib-devel uuid-devel libuuid-devel libxml2-devel libxslt-devel openssl-devel libicu-devel perl perl-devel perl-ExtUtils*
  - grafana*.x86_64 prometheus2 pushgateway alertmanager mtail consul consul_exporter consul-template etcd dnsmasq node_exporter nginx_exporter blackbox_exporter redis_exporter redis haproxy
  - ansible python3 python3-pip python3-requests python3-psycopg2 python3-psycopg3 python3-etcd python3-consul python3-urllib3 python3-idna python3-jmespath python3-pyOpenSSL
  - patroni patroni-consul patroni-etcd pgbouncer pgbadger tail_n_mail boxinfo check_postgres barman barman-cli pgFormatter pitrery pspg PyGreSQL
  - postgresql14* pglogical_14* postgis33_14* citus_14-11* timescaledb_14 # citus111_14* timescaledb-2-postgresql-14* not ready in el9, use pgdg instead
  - pg_repack_14 pg_qualstats_14 pg_stat_kcache_14 pg_stat_monitor_14 pg_top_14 pg_track_settings_14 pg_wait_sampling_14 plsh_14 pldebugger_14 plpgsql_check_14 wal2json_14
  - mysql_fdw_14 ogr_fdw_14 sqlite_fdw_14 firebird_fdw_14 hdfs_fdw_14 mongo_fdw_14 pgbouncer_fdw_14 hypopg_14 geoip_14 tdigest_14 multicorn2_14 pg_ivm_14 # osm_fdw_14 tds_fdw_14
  - bgw_replstatus_14 ddlx_14 mysqlcompat_14 orafce_14 repmgr_14 pg_auto_failover_14 pg_catcheck_14 pg_cron_14 pg_fkpart_14 pg_jobmon_14 pg_partman_14 pg_permissions_14 rum_14
  - pg_readonly_14 pgagent_14 pgaudit16_14 pgauditlogtofile_14 pgfincore_14 powa_14 pgq_14 pgsql_tweaks_14 pgtt_14 postgresql-unit_14 postgresql_anonymizer_14 postgresql_faker_14
  #- pg_statement_rollback_14 system_stats_14 plproxy_14 pgmemcache_14  hll_14 ip4r_14 prefix_14 pguri_14 topn_14 periods_14 # pgrouting_14 osm2pgrouting_14
  #- count_distinct_14 credcheck_14 extra_window_functions_14 logerrors_14 pg_auth_mon_14 pg_background_14 pg_bulkload_14 pg_comparator_14
  #- pg_prioritize_14 pgcryptokey_14 pgexportdoc_14 pgimportdoc_14 pgmp_14 pgtap_14 safeupdate_14 semver_14 set_user_14 sslutils_14 table_version_14
  #- pg_activity pgxnclient pgcenter emaj pgbconsole pg_bloat_check pgloader pg_cli pgquarrel not available on el8, el9
  - clang coreutils diffutils rpm-build rpm-devel rpmlint rpmdevtools bison flex docker-ce docker-compose* # kubelet kubectl kubeadm kubernetes-cni helm
  - postgresql15* postgis33_15* citus_15-11* sqlite_fdw_15 wal2json_15 # timescaledb-2-postgresql-15*
```

</details>




### `repo_url_packages`

Software for direct download via URL, type: `url[]`, level: G

Download some software via URL, not YUM:

* `loki`, `promtail`: **Must**, log collection server-side and client-side binary.
* `pg_exporter`: **Must**, core components of the monitor system.
* `vip-manager`: **Must**, package required to enable L2 VIP for managing VIP.
* `polysh`: Optional, execute ssh commands on multiple nodes in parallel. el7 only
* `pev2`: Optional, PostgreSQL execution plan visualization

<details><summary>RHEL7 repo packages</summary>

```yaml
- https://github.com/Vonng/loki-rpm/releases/download/v2.6.1/loki-2.6.1.x86_64.rpm
- https://github.com/Vonng/loki-rpm/releases/download/v2.6.1/promtail-2.6.1.x86_64.rpm
- https://github.com/Vonng/pg_exporter/releases/download/v0.5.0/pg_exporter-0.5.0.x86_64.rpm
- https://github.com/cybertec-postgresql/vip-manager/releases/download/v1.0.2/vip-manager-1.0.2-1.x86_64.rpm
- https://github.com/Vonng/haproxy-rpm/releases/download/v2.6.6/haproxy-2.6.6-1.el7.x86_64.rpm
- https://github.com/Vonng/pigsty-pkg/releases/download/misc/polysh-0.4-1.noarch.rpm
- https://github.com/dalibo/pev2/releases/download/v1.5.0/index.html
- https://github.com/Vonng/pigsty-pkg/releases/download/misc/redis-6.2.7-1.el7.remi.x86_64.rpm
```

</details>


<details><summary>RHEL8 repo packages</summary>

```yaml
- https://github.com/Vonng/loki-rpm/releases/download/v2.6.1/loki-2.6.1.x86_64.rpm
- https://github.com/Vonng/loki-rpm/releases/download/v2.6.1/promtail-2.6.1.x86_64.rpm
- https://github.com/Vonng/pg_exporter/releases/download/v0.5.0/pg_exporter-0.5.0.x86_64.rpm
- https://github.com/cybertec-postgresql/vip-manager/releases/download/v1.0.2/vip-manager-1.0.2-1.x86_64.rpm
- https://github.com/Vonng/pigsty-pkg/releases/download/misc/polysh-0.4-1.noarch.rpm
- https://github.com/dalibo/pev2/releases/download/v1.5.0/index.html
```

</details>


<details><summary>RHEL9 repo packages</summary>

```yaml
- https://github.com/Vonng/loki-rpm/releases/download/v2.6.1/loki-2.6.1.x86_64.rpm
- https://github.com/Vonng/loki-rpm/releases/download/v2.6.1/promtail-2.6.1.x86_64.rpm
- https://github.com/Vonng/pg_exporter/releases/download/v0.5.0/pg_exporter-0.5.0.x86_64.rpm
- https://github.com/cybertec-postgresql/vip-manager/releases/download/v1.0.2/vip-manager-1.0.2-1.x86_64.rpm
- https://github.com/dalibo/pev2/releases/download/v1.5.0/index.html
```

</details>




```yaml

```

!> redis can be downloaded via [`repo_packages`](#repo_packages) on el8, el9 (appstream)
!>
!> haproxy with prometheus support can be downloaded via [`repo_packages`](#repo_packages) on el8, el9 (pgdg-extras)








----------------

## `NAMESERVER`

You can set a default DNSMASQ server on meta node in case of no DNS server available. This is disabled by default.



### `nameserver_enabled`

Enable DNSMASQ on the meta node, type: `bool`, level: C/I, default value: `false`.



### `dns_records`

Dynamic DNS resolution record, type: `string[]`, level: G, default value is `[]` / empty list.

the following resolution records are available by default in the sandbox.

```yaml
dns_records:                    # dynamic dns record resolved by dnsmasq
  - 10.10.10.2  pg-meta         # sandbox vip for pg-meta
  - 10.10.10.3  pg-test         # sandbox vip for pg-test
  - 10.10.10.10 meta-1          # sandbox node meta-1
  - 10.10.10.11 node-1          # sandbox node node-1
  - 10.10.10.12 node-2          # sandbox node node-2
  - 10.10.10.13 node-3          # sandbox node node-3
  - 10.10.10.10 pg-meta-1       # sandbox instance pg-meta-1
  - 10.10.10.11 pg-test-1       # sandbox instance node-1
  - 10.10.10.12 pg-test-2       # sandbox instance node-2
  - 10.10.10.13 pg-test-3       # sandbox instance node-3
```






----------------
## `PROMETHEUS`

Prometheus is used as time-series database for monitoring, altering & metrics analysis.




### `prometheus_enabled`

Enable Prometheus on the meta node, type: `bool`, level: C/I, default value: `true`.



### `prometheus_data_dir`

Prometheus dir, type: `path`, level: G, default value: `"/data/prometheus/data"`.





### `prometheus_options`

Prometheus CLI parameter, type: `string`, level: G, default value: `"--storage.tsdb.retention=15d --enable-feature=promql-negative-offset"`.

The default parameters will allow Prometheus to enable the negative time offset feature and retain the monitoring data for 15 days by default. If you have a large enough disk, you can increase the length of time that monitoring data is kept.




### `prometheus_reload`

Reload the configuration instead of rebuilding the whole thing when performing Prometheus tasks. Type: `bool`, Level: A, Default: `false`.

By default, executing the `prometheus` task will clear existing monitoring data, but if set to `true`, it will not.




### `prometheus_sd_method`

Service discovery mechanism: static|consul, type: `enum`, level: G, default value: `"static"`.

Prometheus's service discovery mechanism, default `static`, option `consul` Use Consul for service discovery (will be phased out).
Pigsty recommends using `static` for service discovery, which provides more excellent reliability and flexibility.

`static` service discovery relies on the config in `/etc/prometheus/targets/{infra,nodes,pgsql,redis}/*.yml` for service discovery.

The advantage of this method is that the monitoring system does not rely on consult. The monitoring target will give an error prompt when the node goes down instead of disappearing directly. In addition, when the pigsty monitor system is integrated with the external control mode, this mode is less invasive to the original system.

The following command can be used to generate the required monitoring object profile for Prometheus from the config file.

```bash
./nodes.yml -t register_prometheus  # Generate a list of host monitoring targets
./pgsql.yml -t register_prometheus  # Generate a list of PostgreSQL/Pgbouncer/Patroni/Haproxy monitoring targets
./redis.yml -t register_prometheus  # Generate a list of Redis monitoring targets
```




### `prometheus_scrape_interval`

Prometheus crawl period, type: `interval`, level: G, default value: `"10s"`.

Ten seconds - 30 seconds is a suitable crawl period. If a finer granularity of monitoring data is required, this parameter can be adjusted.




### `prometheus_scrape_timeout`

Prometheus grab timeout, type: `interval`, level: G, default value: `"8s"`.

Setting the crawl timeout can effectively avoid avalanches caused by monitoring system queries. This parameter must be less than and close to [`prometheus_scrape_interval`](#prometheus_scrape_interval) to ensure that the length of each crawl does not exceed the crawling period.




### `prometheus_sd_interval`

Prometheus service discovery refresh period, type: `interval`, level: G, default value: `"10s"`.

Interval between prometheus refresh & reload monitoring targets.





----------------
## `EXPORTER`

Define generic metrics exporter options, such as how the Exporter is installed, the URL path to listen to, etc.



### `exporter_install`

To install the monitoring component, type: `enum`, level: G, default value: `"none"`.

Specify how to install Exporter:

* `none`: No installation, (by default, the Exporter has been previously installed by the [`node.pkgs`](#node_packages_default) task)
* `yum`: Install using yum (if yum installation is enabled, run yum to install [`node_exporter`](#node_exporter) and [`pg_exporter`](#pg_exporter) before deploying Exporter)
* `binary`: Install using a copy binary (copy [`node_exporter`](#node_exporter) and [`pg_exporter`](#pg_exporter) binary directly from the meta node, not recommended)

When installing with `yum`, if `exporter_repo_url` is specified (not empty), the installation will first install the REPO file under that URL into `/etc/yum.repos.d`. This feature allows you to install Exporter directly without initializing the node infrastructure.
It is not recommended for regular users to use `binary` installation. This mode is usually used for emergency troubleshooting and temporary problem fixes.

```bash
<meta>:<pigsty>/files/node_exporter ->  <target>:/usr/bin/node_exporter
<meta>:<pigsty>/files/pg_exporter   ->  <target>:/usr/bin/pg_exporter
```





### `exporter_repo_url`

Yum Repo URL of the monitor component, type: `string`, level: G, default value: `""`.

Default is empty; when [`exporter_install`](#exporter_install) is `yum`, the repo specified by this parameter will be added to the node source list.





### `exporter_metrics_path`

Monitor the exposed URL Path, type: `string`, level: G, default value: `"/metrics"`.

The URL PATH for all Exporter externally exposed metrics, which defaults to `/metrics`, is referenced by the external role [`prometheus`](#prometheus), and Prometheus will apply this config to the monitoring object based on the config here.

Indicator exponents affected by this parameter include:

* [`node_exporter`](#node_exporter)
* [`pg_exporter`](#pg_exporter)
* [`pgbouncer_port`](#pgbouncer_port)
* [`haproxy`](#haproxy_exporter_port)
* Patroni's Metrics endpoint is currently fixed to `/metrics` and cannot be configured, so it is not affected by this parameter.
* The Metrics endpoint of the Infra component is fixed to `/metrics` and is not affected by this parameter.






----------------
## `GRAFANA`

Grafana is the visualization platform for Pigsty's monitoring system.



### `grafana_enabled`

Enable Grafana on the meta node, type: `bool`, level: C/I, default value: `true`.



### `grafana_endpoint`

Grafana address, type: `url`, level: G, default value: `"http://10.10.10.10:3000"`.

Grafana provides a service endpoint to the public, which is used by the Grafana initialization and installation monitoring panel to call the Grafana API.

The placeholder IP `10.10.10.10` will be replaced by the actual IP during the `configure`.




### `grafana_admin_username`

Grafana administrator username, type: `string`, level: G, default value: `"admin"`.





### `grafana_admin_password`

Grafana administrator password, type: `string`, level: G, default value: `"pigsty"`.





### `grafana_database`

Grafana backend database type, type: `enum`, tier: G, default value: `"sqlite3"`.

The alternative is `postgres`. When using `postgres`, you must ensure that the target database already exists and is accessible. That is, Postgres on the meta node cannot be used before the initialization of the infrastructure for the first time because Grafana was created before that database.

To avoid creating circular dependencies (Grafana depends on Postgres, PostgreSQL depends on the infra, including Grafana), you need to modify this parameter and re-execute [`grafana`](#grafana)-related tasks after the first time you complete the installation.
For details, please see [Tutorial: Using Postgres as a Grafana database](/en/docs/app/grafana).




### `grafana_pgurl`

PostgreSQL connection string for Grafana, type: `url`, level: G, default value: `"postgres://dbuser_grafana:DBUser.Grafana@meta:5436/grafana"`.

Only valid if the parameter [`grafana_database`](#grafana_database) is `postgres`.





### `grafana_plugin_method`

Install the Grafana plugin, type: `enum`, level: G, default value: `"install"`.

How Grafana plug-ins are provisioned:

* `none`: No plug-in installation.
* `install`: Install the Grafana plugin (default), or skip it if it already exists.
* `reinstall`: Re-download and install the Grafana plugin anyway.

Grafana requires Internet access to download several extension plug-ins, and if your meta-node does not have Internet access, you should ensure that you are using an offline installer.
The offline installation package already contains all downloaded Grafana plugins by default, located under the path specified by [`grafana_plugin_cache`](#grafana_plugin_cache). Pigsty will package the downloaded plugins and place them under that path after the download is complete when downloading plugins from the Internet.




### `grafana_plugin_cache`

Grafana plugin cache address, type: `path`, level: G, default value: `"/www/pigsty/plugins.tgz"`.





### `grafana_plugin_list`

List of installed Grafana plugins, type: `string[]`, level: G, default value:

```yaml
grafana_plugin_list:              # plugins that will be downloaded via grafana-cli
  - volkovlabs-echarts-panel
  - marcusolsson-csv-datasource
  - marcusolsson-json-datasource
  - marcusolsson-treemap-panel
```

Each array element is a string that represents the name of the plugin. Plugins are installed using `grafana-cli plugins install`.






### `grafana_plugin_git`

Grafana plugin installed from Git, type: `url[]`, level: G, default value:

```yaml
grafana_plugin_git:                          # plugins that will be downloaded via git
  - https://github.com/Vonng/vonng-echarts-panel
```

Some plugins cannot be downloaded via the official command line but can be downloaded via Git Clone. Plugins will be installed via `cd /var/lib/grafana/plugins && git clone `.

A visualization plugin will be downloaded by default: `vonng-echarts-panel`, which provides Echarts drawing support for Grafana.







----------------
## `LOKI`


LOKI is the default log collection server used by Pigsty.



### `loki_enabled`

Enable Loki on the meta node, type: `bool`, level: C/I, default value: `false`.




### `loki_endpoint`

Loki service endpoint for receiving logs, type: `url`, level: G, default value: `"http://10.10.10.10:3100/loki/api/v1/push"`.





### `loki_clean`

Clean up the database directory when installing Loki, type: `bool`, level: A, default value: `false`.




### `loki_options`

Command line arguments for Loki, type: `string`, level: G, default value: `"-config.file=/etc/loki.yml -config.expand-env=true"`.

The default config parameters are used to specify the Loki config file location and to enable the ability to expand environment variables in the config file; it is not recommended to remove these two options.




### `loki_data_dir`

Loki's data directory, type: `string`, level: G, default value: `"/data/loki"`.





### `loki_retention`

Loki log default retention days, type: `interval`, level: G, default value: `"15d"`.

