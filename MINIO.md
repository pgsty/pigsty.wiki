# MINIO

```yaml
#================================================================#
#                         VARS: MINIO                            #
#================================================================#
#minio_seq: 1                     # minio instance identifier, explicitly required
#minio_cluster: minio             # minio cluster name, minio by default
minio_user: minio                 # minio os user, `minio` by default
minio_domain: sss.pigsty          # minio domain name, `sss.pigsty` by default
minio_port: 9000                  # minio service port, 9000 by default
minio_admin_port: 9001            # minio console port, 9001 by default
minio_data: [ '/data/minio' ]     # minio data directories
minio_access_key: minioadmin      # minio root access key
minio_secret_key: minioadmin      # minio root secret key
minio_extra_vars: ''              # extra minio environment variables
```