Pigsty uses [pgbackrest](https://pgbackrest.org/) for PITR backup & restore.

In the case of a hardware failure, a physical replica failover could be the best choice. whereas for data corruption scenarios (whether machine or human in origin), Point-in-Time Recovery (PITR) is often more appropriate.



## Quick Start

Use the following command to perform [backup](https://pgbackrest.org/command.html#command-backup):

```bash
# stanza name = {{ pg_cluster }} by default
pgbackrest --stanza=${stanza} --type=full|diff|incr backup

# shortcut alias:
pgbr-backup # make full backup if not exists, otherwise incr backup
pgbr-full   # make a full backup (usually every week)
pgbr-incr   # make an incremental  backup (usually every day)
pgbr-diff   # make a differential backup (not often used)
```

Use the following command to print backup info:

```bash
pgbr info  # print backup info
```

<details><summay>Backup Info Example</summary>

```bash
$ pgbr info
stanza: pg-meta
    status: ok
    cipher: none

    db (current)
        wal archive min/max (14): 000000010000000000000001/000000010000000000000023

        full backup: 20221108-105325F
            timestamp start/stop: 2022-11-08 10:53:25 / 2022-11-08 10:53:29
            wal start/stop: 000000010000000000000004 / 000000010000000000000004
            database size: 96.6MB, database backup size: 96.6MB
            repo1: backup set size: 18.9MB, backup size: 18.9MB

        incr backup: 20221108-105325F_20221108-105938I
            timestamp start/stop: 2022-11-08 10:59:38 / 2022-11-08 10:59:41
            wal start/stop: 00000001000000000000000F / 00000001000000000000000F
            database size: 246.7MB, database backup size: 167.3MB
            repo1: backup set size: 35.4MB, backup size: 20.4MB
            backup reference list: 20221108-105325F
```

</details>

### Restore

Use the following command to perform [restore](https://pgbackrest.org/command.html#command-restore)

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

> We don't have alias for restore since it's too risky! you have to know what you are doing!
>



Note: you have to stop postgres & patroni before restore, and start them after restore.

```bash
pg-dw      # sudo systemctl stop patroni
pg-stop    # pg_ctl -D /pg/data stop
pg-s       # print postgres status
<restore>  # perform pgbackrest restore
pg-start   # pg_ctl -D /pg/data start
pg-up      # sudo systemctl start patroni
```



