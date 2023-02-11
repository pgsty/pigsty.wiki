> **Battery-Included PostgreSQL, Free RDS PG Alternative**
>
>
> Latest Version: [v2.0.0-b6](https://github.com/Vonng/pigsty/releases/tag/v2.0.0-b6) | Stable Version: [v1.5.1](https://github.com/Vonng/pigsty/releases/tag/v1.5.1)  |  [Demo](http://demo.pigsty.cc)
>
> Documentation: [Github Pages](https://vonng.github.io/pigsty/#/) | [Wiki](https://github.com/Vonng/pigsty/wiki) | [Website](https://pigsty.cc/en/) | [中文站点](https://pigsty.cc/zh/)


![pigsty-banner](https://user-images.githubusercontent.com/8587410/206971422-deb6dd88-c89e-43e4-8130-cf32a24b07b9.jpg)


--------

## What is Pigsty?


* [**Open Source RDS**](#): Open-Source alternative to public cloud RDS.
  <details><summary>Full-Featured Open-Source Alternative to RDS PostgreSQL</summary>

  ![RDS](https://user-images.githubusercontent.com/8587410/198838843-3b9c4c42-849b-48d3-9a13-25da10c33a86.gif)

  > If you can have a better RDS service with the price of EC2, Why use RDS at all?
  </details>
* [**Postgres Distribution**](#): PostgreSQL, PostGIS, TimescaleDB, Citus, Redis/GP, United in One!
  <details><summary>PostgreSQL Kernel, Extensions, Peripherals, and Companion</summary>

  ![pigsty-distro](https://user-images.githubusercontent.com/8587410/206971964-0035bbca-889e-44fc-9b0d-640d34573a95.gif)

  > PostGIS, TimescaleDB, Citus, and hundreds of extensions!
  </details>

* [**Infra Best Practice**](#): Grafana, Prometheus, Loki, AlertManager, Docker, Battery-Included!
  <details><summary>Open Source Infrastructure Best Practice, Ship runtime with databases!</summary>
  
  ![pigsty-infra](https://user-images.githubusercontent.com/8587410/206972543-664ae71b-7ed1-4e82-90bd-5aa44c73bca4.gif)

  > If you can have a better RDS service with the price of EC2, Why use RDS at all?
  </details>

* [**Database as Code Tool**](#): Manage production-ready HA database clusters in a declartive way!
  <details><summary>GUI & CLI, Handling 70% of database administration work in minutes!</summary>

  ![INTERFACE](https://user-images.githubusercontent.com/8587410/198838840-898dbe75-8af7-4b87-9d18-02abc33f36eb.gif)

  > Define clusters in a declarative manner and materialize them with idempotent playbooks
  </details>

Check [**Architecture**](#) & [**Demo**](http://demo.pigsty.cc) for details.




--------

## Why Pigsty?


* [**High-Availability**](#): Auto-Pilot Postgres with idempotent instances & services, self-healing from failures!
  <details><summary>High-Availability PostgreSQL Powered by Patroni & HAProxy</summary>
  
  ![pigsty-ha](https://user-images.githubusercontent.com/8587410/206971583-74293d7b-d29a-4ca2-8728-75d50421c371.gif)

  > Self-healing on hardware failures: Failover impact on primary < 30s, Switchover impact < 1s
  </details>

* [**Ultimate Observability**](#): Unparalleled monitoring system based on modern open-source best-practice!!
  <details><summary>Observability powered by Grafana, Prometheus & Loki</summary>

  ![DASHBOARD](https://user-images.githubusercontent.com/8587410/198838834-1bd30b7e-47c9-4e35-90cb-5a75a2e6f6c6.jpg)

  > 3K+ metrics on 30+ dashboards, Check [http://demo.pigsty.cc](http://demo.pigsty.cc) for a live demo!

  </details>

* [**Database as Code**](#): Declarative config with idempotent playbooks. WYSIWYG and GitOps made easy!
  <details><summary>Define & Create a HA PostgreSQL Cluster in 10 lines of Code</summary>

  ![pigsty-iac](https://user-images.githubusercontent.com/8587410/206972039-e13746ab-72ae-4cab-8de7-7b2ef543f3e5.gif)

  > Create a 3-node HA PostgreSQL with 10 lines of config and one command!

  </details>

* [**IaaS Provisioning**](#): Bare metal or VM, Cloud or On-Perm, One-Click provisioning with Vagrant/Terraform

  <details><summary>Pigsty 4-nodes sandbox on Local Vagrant VM or AWS EC2</summary>

  ![pigsty-sandbox](https://user-images.githubusercontent.com/8587410/206972073-f204fb7a-b91c-4f50-9d5e-3104ea2e7d70.gif)

  > Full-featured 4 nodes demo sandbox can be created using pre-configured vagrant & terraform templates.

  </details>

* [**Versatile Scenario**](f#):  Monitor existing RDS, Run docker template apps, Toolset for data apps & vis/analysis.
  <details><summary>Docker Applications, Data Toolkits, Visualization Data Apps</summary>

  ![APP](https://user-images.githubusercontent.com/8587410/198838829-f0ea4af2-d33f-4978-a31a-ed81897aa8d1.gif)

  > If your software requires a PostgreSQL, Pigsty may be the easiest way to get one.
  </details>


* [**Production Ready**](#): Proven in large-scale production environment

  <details><summary>Overview Dashboards for a Huge Production Deployment</summary>

  ![OVERVIEW](https://user-images.githubusercontent.com/8587410/198838841-b0796703-03c3-483b-bf52-dbef9ea10913.gif)

  > A real-world Pigsty production deployment with 240 nodes, 13kC / 100T, 500K TPS , 3+ years.

    </details>

* [**Cost Saving**](#): Use RDS with the Pirce of EC2. Save 50% ~ 90%.

  <details><summary>Price Reference for EC2 / RDS Unit  ($ per core · per month)</summary>

  | Resource       | **Node Price** |
  |----------------| ---------------|
  | AWS EC2 C5D.METAL 96C 200G                             | 11 ~ 14        |
  | Aliyun ECS 2xMem Series Exclusive                      | 28 ~ 38        |
  | IDC Self-Hosting: Dell R730 64C 384G x PCI-E SSD 3.2TB | 2.6            |
  | IDC Self-Hosting: Dell R730 40C 64G (China Mobile)     | 3.6            |
  | UCloud VPC 8C / 16G Exclusive                          | 3.3            |
  | **⬆️ EC2  /  RDS⬇️**                                   |  **RDS Price** |
  | Aliyun RDS PG 2x Mem                                   | 36 ~ 56        |
  | AWS RDS PostgreSQL db.T2 (4x) / EBS                    | 60             |
  | AWS RDS PostgreSQL db.M5 (4x) / EBS                    | 84             |
  | AWS RDS PostgreSQL db.R6G (8x) / EBS                   | 108            |
  | AWS RDS PostgreSQL db.M5 24xlarge (96C 384G)           | 182            |
  | Oracle Licenses                                        | 1300           |

  > AWS Price [Calculator](https://calculator.amazonaws.cn/#/): You can run RDS service with a dramatic cost reduction with EC2 or IDC.

  </details>

* [**Security**](#): On-Perm Deployment, Self-signed CA, Full SSL Support, PITR with one-command.

  <details><summary>PITR with Pgbackrest</summary>

  ```bash
  pg-backup                      # make a full/incr backup
  pg-pitr "2022-11-08 10:58:48"  # pitr to specific timepoint
  pg-restore 20221108-105325F_20221108-105938I # restore to specific backup
  ```

  > Check [Backup & PITR](https://github.com/Vonng/pigsty/wiki/Backup-and-PITR) for details

  </details>

Check [**FEATURES**](https://github.com/Vonng/pigsty/wiki/Overview) for detail.



--------

## About

> Pigsty (/ˈpɪɡˌstaɪ/) is the abbreviation of "PostgreSQL In Great STYle."

Wiki: https://github.com/Vonng/pigsty/wiki

Official Site: https://pigsty.cc/en/ , https://pigsty.cc/zh/

WeChat Group: Search `pigsty-cc` to join the WeChat group.

Telegram: https://t.me/joinchat/gV9zfZraNPM3YjFh

Discord: https://discord.gg/wDzt5VyWEz

Author: [Vonng](https://vonng.com/en) ([rh@vonng.com](mailto:rh@vonng.com))

License: [AGPL-3.0](LICENSE)

Copyright 2018-2022 rh@vonng.com
