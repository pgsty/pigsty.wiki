# PGSQL ADMIN

Here are 12 SOP for common pgsql admin tasks

- Case 1:  [Create Cluster](#create-cluster)
- Case 2:  [Create User](#create-user)
- Case 3:  [Create Database](#create-database)
- Case 4:  [Reload Service](#reload-service)
- Case 5:  [Reload HBARule](#reload-hbarule)
- Case 6:  [Config Cluster](#config-cluster)
- Case 7:  [Append Replica](#append-replica)
- Case 8:  [Remove Replica](#remove-replica)
- Case 9:  [Remove Cluster](#remove-cluster)
- Case 10: [Switchover](#switchover)
- Case 11: [Backup Cluster](#backup-cluster)
- Case 12: [Restore Cluster](#restore-cluster)


## Cheatsheet

PGSQL Playbooks and shortcuts:

```bash
bin/pg-add     <cls>               # create pgsql cluster <cls>
bin/pg-user    <cls> <username>    # create pg user <username> on <cls>
bin/pg-db      <cls> <dbname>      # create pg database <dbname> on <cls>
bin/pg-svc     <cls>               # reload pg service of cluster <cls>
bin/pg-hba     <cls>               # reload postgres HBA rules of cluster <cls>
bin/pgb-hba    <cls>               # reload pgbouncer HBA rules of cluster <cls>
bin/pg-add     <cls> [...ip]       # append replicas for cluster <cls>
bin/pg-rm      <cls> [...ip]       # remove replicas from cluster <cls>
bin/pg-rm      <cls>               # remove pgsql cluster <cls>
```

Patroni Admin command and shortcuts:

```bash
pg list        <cls>        # print cluster info
pg edit-config <cls>        # edit cluster config 
pg reload      <cls> [ins]  # reload cluster config
pg restart     <cls> [ins]  # restart pgsql cluster
pg reinit      <cls> [ins]  # reinit cluster members
pg pause       <cls>        # entering maintainance mode (no auto failover)
pg resume      <cls>        # exiting maintainance mode
pg switchover  <cls>        # switchover on cluster <cls>
pg failover    <cls>        # manauly failover on cluster <cls>
```

pgBackRest backup & restore command and shortcuts:

```bash
pb info   # print pgbackrest repo info
pb-backup # make full backup if not exists, otherwise incr backup
pb-full   # make a full backup (usually every week)
pb-incr   # make an incremental  backup (usually every day)
pb-diff   # make a differential backup (not often used)
```

Systemd components quick reference

```
systemctl stop patroni             # start stop restart reload
systemctl stop pgbouncer           # start stop restart reload
systemctl stop pg_exporter         # start stop restart reload
systemctl stop pgbouncer_exporter  # start stop restart reload
systemctl stop node_exporter       # start stop restart
systemctl stop haproxy             # start stop restart reload
systemctl stop vip-manager         # start stop restart reload
systemctl stop postgres            # only when patroni_mode == 'remove'
```





## Create Cluster

To create a new Postgres cluster, define it in the inventory first, then init with:

```bash
./node.yml   -l <cls>   # init nodes of cluster <cls>
./pgsql.yml  -l <cls>   # init pgsql on cluster <cls>
```

Which can also be simplified as follows:

```bash
bin/pg-add <cls>
```



## Create User

To create a new business user on the existing Postgres cluster, add user definition to `all.children.<cls>.pg_users`, then create the user as follows:

```bash
./pgsql-user.yml -l <cls> -e username=<username>
```

Which can also be simplified as follows:

```bash
bin/pg-user <cls> <username>
```



## Create Database

To create a new database user on the existing Postgres cluster, add database definition to `all.children.<cls>.pg_databases`, then create the database as follows:

```bash
./pgsql-db.yml -l <cls> -e dbname=<dbname>
```

Which can also be simplified as follows:

```bash
bin/pg-db <cls> <dbname>
```

Note: If the database specifies an owner, it should already exist, or you'll have to create it with [Create User](#create-user) first.




## Reload Service

Services are exposed accesspoint served by HAProxy. 

This task is used when cluster membership has changed, e.g., [append](#append-replica)/[remove](#remove-replica) replicas, [switchover](#switchover)/failover / exposing new service or update existing services config (e.g., LB Weight)

To create new services or reload existing services:

```bash
pgsql.yml -l <cls> -t pg_service -e pg_reload=true
```

Which can also be simplified as follows:

```bash
bin/pg-svc <cls>
```



## Reload HBARule

When your Postgres HBA rules have changed, you *may* have to reload hba to apply changes:

```bash
pgsql.yml -l <cls> -t pg_hba -e pg_reload=true    # reload postgres hba
pgsql.yml -l <cls> -t pgbouncer_hba,pgbouncer_reload -e pg_reload=true # reload pgbouncer hba

```

Which can also be simplified as follows:

```bash
bin/pg-hba <cls>     # reload postgres hba of cluster '<cls>'
bin/pgb-hba <cls>    # reload pgbouncer hba of cluster '<cls>'
```

Note: If you have any role-specific HBA rules, you may have to reload hba after a switchover/failover.




## Config Cluster

To change the config of a existing Postgres cluster, you have to initiate control command on **admin node with admin user**:

```bash
pg edit-config <cls>    # interactive config a cluster with patronictl
```

Change patroni parameters & `postgresql.parameters`, save & apply changes with the wizard.


You can also use [Patroni REST API](https://patroni.readthedocs.io/en/latest/rest_api.html) to change the config in a non-interactive mode, for example:

```bash
$ curl -s 10.10.10.11:8008/config | jq .  # get current config
$ curl -u 'postgres:Patroni.API' \
        -d '{"postgresql":{"parameters": {"log_min_duration_statement":200}}}' \
        -s -X PATCH http://10.10.10.11:8008/config | jq .
```

Note: patroni unsafe RestAPI access is limit from infra/admin nodes and protected with an HTTP basic auth username/password and an optional HTTPS mode. 



## Append Replica

To add a new replica to the existing Postgres cluster, you have to add its definition to the inventory: `all.children.<cls>.hosts`

For example, if you want to add a `pg-test-3 / 10.10.10.13` to the existing cluster `pg-test`, you'll have to update the inventory first:

```bash
pg-test:
  hosts:
    10.10.10.11: { pg_seq: 1, pg_role: primary } # existing member
    10.10.10.12: { pg_seq: 2, pg_role: replica } # existing member
    10.10.10.13: { pg_seq: 3, pg_role: replica } # <--- new member
  vars: { pg_cluster: pg-test }
```

then apply the change as follows:

```bash
./node.yml  -l 10.10.10.13    # init node for new instance
./pgsql.yml -l 10.10.10.13    # init new pgsql instance
```

which is similar to cluster init but only works on single instance and can be simplified as :

```
bin/pg-add <ip>
```

Note: you may have to [Reload Service](#reload-service) to add this new replica to existing HAProxy service routes. Otherwise existing haproxy will not route traffic to the new replica.



## Remove Replica

To remove a replica from the existing cluster:

```bash
./pgsql-rm.yml -l <ip>
```

Note: you may have to [Reload Service](#reload-service) to remove this replica from existing HAProxy service routes. otherwise, it will be a failure health-check entry on other existing haproxy config.




## Remove Cluster

To remove the entire Postgres cluster, just run:

```bash
./pgsql-rm.yml -l <cls>
```

Note: if `pg_safeguard` is configured for this cluster (or globally configured to `true`), `pgsql-rm.yml` will abort to avoid accidentally removing a cluster.

You can use command line args to explicitly overwrite it to force the purge:

```bash
./pgsql-rm.yml -l <cls> -e pg_safeguard=false
```




## Switchover

You can perform a switchover with patroni

```bash
pg switchover <cls>
```

<details><summary>Example of pg-test Switchover</summary>
```bash
$ pg switchover pg-test
Master [pg-test-1]:
Candidate ['pg-test-2', 'pg-test-3'] []: pg-test-2
When should the switchover take place (e.g. 2022-12-26T07:39 )  [now]: now
Current cluster topology
+ Cluster: pg-test (7181325041648035869) -----+----+-----------+-----------------+
| Member    | Host        | Role    | State   | TL | Lag in MB | Tags            |
+-----------+-------------+---------+---------+----+-----------+-----------------+
| pg-test-1 | 10.10.10.11 | Leader  | running |  1 |           | clonefrom: true |
|           |             |         |         |    |           | conf: tiny.yml  |
|           |             |         |         |    |           | spec: 1C.2G.50G |
|           |             |         |         |    |           | version: '15'   |
+-----------+-------------+---------+---------+----+-----------+-----------------+
| pg-test-2 | 10.10.10.12 | Replica | running |  1 |         0 | clonefrom: true |
|           |             |         |         |    |           | conf: tiny.yml  |
|           |             |         |         |    |           | spec: 1C.2G.50G |
|           |             |         |         |    |           | version: '15'   |
+-----------+-------------+---------+---------+----+-----------+-----------------+
| pg-test-3 | 10.10.10.13 | Replica | running |  1 |         0 | clonefrom: true |
|           |             |         |         |    |           | conf: tiny.yml  |
|           |             |         |         |    |           | spec: 1C.2G.50G |
|           |             |         |         |    |           | version: '15'   |
+-----------+-------------+---------+---------+----+-----------+-----------------+
Are you sure you want to switchover cluster pg-test, demoting current master pg-test-1? [y/N]: y
2022-12-26 06:39:58.02468 Successfully switched over to "pg-test-2"
+ Cluster: pg-test (7181325041648035869) -----+----+-----------+-----------------+
| Member    | Host        | Role    | State   | TL | Lag in MB | Tags            |
+-----------+-------------+---------+---------+----+-----------+-----------------+
| pg-test-1 | 10.10.10.11 | Replica | stopped |    |   unknown | clonefrom: true |
|           |             |         |         |    |           | conf: tiny.yml  |
|           |             |         |         |    |           | spec: 1C.2G.50G |
|           |             |         |         |    |           | version: '15'   |
+-----------+-------------+---------+---------+----+-----------+-----------------+
| pg-test-2 | 10.10.10.12 | Leader  | running |  1 |           | clonefrom: true |
|           |             |         |         |    |           | conf: tiny.yml  |
|           |             |         |         |    |           | spec: 1C.2G.50G |
|           |             |         |         |    |           | version: '15'   |
+-----------+-------------+---------+---------+----+-----------+-----------------+
| pg-test-3 | 10.10.10.13 | Replica | running |  1 |         0 | clonefrom: true |
|           |             |         |         |    |           | conf: tiny.yml  |
|           |             |         |         |    |           | spec: 1C.2G.50G |
|           |             |         |         |    |           | version: '15'   |
+-----------+-------------+---------+---------+----+-----------+-----------------+
```

</details>

To do so with Patroni API (schedule a switchover from 2 to 1 at a specific time):

```bash
curl -u 'postgres:Patroni.API' \
  -d '{"leader":"pg-test-2", "candidate": "pg-test-1","scheduled_at":"2022-12-26T14:47+08"}' \
  -s -X POST http://10.10.10.11:8008/switchover
```




## Backup Cluster

To create a backup with pgbackrest

```bash
pb-backup   # make a incr backup (or full if not any)
```

Backup status can be checked with: `pb info`




## Restore Cluster

To restore a cluster to a previous time point (PITR)

```bash
# restore to the latest available point (e.g. hardware failure)
pgbackrest --stanza=pg-meta restore

# PITR to specific time point (e.g. drop table by accident)
pgbackrest --stanza=pg-meta --type=time --target="2022-11-08 10:58:48" \
   --target-action=promote restore

# restore specific backup point and then promote (or pause|shutdown)
pgbackrest --stanza=pg-meta --type=immediate --target-action=promote \
  --set=20221108-105325F_20221108-105938I restore
```


