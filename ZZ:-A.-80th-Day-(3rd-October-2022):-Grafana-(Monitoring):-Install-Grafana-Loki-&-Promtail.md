- Loki คือ Data Source (เป็นตัวที่รับ Logs มาจาก Promtail แล้วนำไปแสดงบน Grafana)
- Promtail คือ Tools ที่ใช้ในการเก็บ Logs ในแต่ละเครื่อง แล้วส่งต่อไปให้ Loki
## Loki
**Steps:**
1. สร้าง folder สำหรับเก็บ loki (ถ้าไว้ใน folder นี้จะไม่มีปัญหาเรื่อง permission denied)
```
$ ssh root@192.168.60.108
$ mkdir /usr/local/bin/loki
$ cd /usr/local/bin/loki
```
2. Download loki-linux-amd64
```
$ curl -O -L "https://github.com/grafana/loki/releases/download/v2.6.1/loki-linux-amd64.zip"
```
3. ทำการแตกไฟล์ loki-linux-amd64
```
$ apt-get install unzip
$ unzip "loki-linux-amd64.zip"
```
4. ทำให้มั่นใจว่ามัน executable ได้
```
$ chmod a+x "loki-linux-amd64"
```
5. สร้าง folder สำหรับเก็บ config loki (/opt/loki)
```
$ mkdir /opt/loki
$ cd /opt/loki
```
6. ทำการ Download config ของ loki มา
```
$ wget https://raw.githubusercontent.com/grafana/loki/master/cmd/loki/loki-local-config.yaml
```
in loki config file:
```
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096

common:
  path_prefix: /tmp/loki
  storage:
    filesystem:
      chunks_directory: /tmp/loki/chunks
      rules_directory: /tmp/loki/rules
  replication_factor: 1
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory

# query_range:
#  results_cache:
#    cache:
#      embedded_cache:
#        enabled: true
#        distributed: false
#        max_size_mb: 100

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

ruler:
  alertmanager_url: http://localhost:9093

# By default, Loki will send anonymous, but uniquely-identifiable usage and configuration
# analytics to Grafana Labs. These statistics are sent to https://stats.grafana.org/
#
# Statistics help us better understand how Loki is used, and they show us performance
# levels for most users. This helps us prioritize features and documentation.
# For more information on what's sent, look at
# https://github.com/grafana/loki/blob/main/pkg/usagestats/stats.go
# Refer to the buildReport method to see what goes into a report.
#
# If you would like to disable reporting, uncomment the following lines:
#analytics:
#  reporting_enabled: false
```
- **Notes:** ต้อง comment ในส่วนของ query_range เอาไว้ ไม่งั้นจะ systemctl status loki.service แล้วได้ผลลัพธ์เป็น failed ดังตัวอย่างภาพด้านล่าง 

![image](https://user-images.githubusercontent.com/77714043/212527194-1165e48c-2b54-4790-ad9e-72ecc10708cc.png)

7. ทำการ Setup Service ของ loki
```
$ vi /etc/systemd/system/loki.service
```
in loki.service file:
```
[Unit]
Description=Loki service
After=network.target

[Service]
ExecStart=/usr/local/bin/loki/loki-linux-amd64 -config.file=/opt/loki/loki-local-config.yaml
Restart=always
TimeoutStopSec=3

[Install]
WantedBy=multi-user.target
```
8. ทำการ Start loki.service
```
$ systemctl start loki.service
$ systemctl status loki.service
```
9. Completed. 

![image](https://user-images.githubusercontent.com/77714043/212527200-b071db0e-49dd-4e33-8ed7-a64419844686.png)

10. Check ด้วยว่า port ของ loki ขึ้นรึยัง
```
$  netstat -tulpn
```

![image](https://user-images.githubusercontent.com/77714043/212527218-05ee0a8e-e0e1-4a7f-ab6a-e6d9c0437fa4.png)

## Promtail
**Steps:**
1. สร้าง folder สำหรับเก็บ promtail (ถ้าไว้ใน folder นี้จะไม่มีปัญหาเรื่อง permission denied)
```
$ mkdir /usr/local/bin/promtail
$ cd /usr/local/bin/promtail
```
2. Download promtail-linux-amd64
```
$ curl -O -L "https://github.com/grafana/loki/releases/download/v2.6.1/promtail-linux-amd64.zip"
```
3. ทำการแตกไฟล์ promtail-linux-amd64
```
$ unzip "promtail-linux-amd64.zip"
```
4. ทำให้มั่นใจว่ามัน executable ได้
```
$ chmod a+x "promtail-linux-amd64"
```
5. สร้าง folder สำหรับเก็บ config promtail (/opt/promtail)
```
$ mkdir /opt/promtail
$ cd /opt/promtail
```
6. ทำการ Download config ของ promtail มา
```
$ wget https://raw.githubusercontent.com/grafana/loki/main/clients/cmd/promtail/promtail-local-config.yaml
```
in promtail config file:
```
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://localhost:3100/loki/api/v1/push

scrape_configs:
- job_name: system
  static_configs:
  - targets:
      - localhost
    labels:
      job: varlogs
      __path__: /var/log/*log
- job_name: audit
  static_configs:
  - targets:
      - localhost
    labels:
      job: audit
      __path__: /var/log/audit/*log
```
7. ทำการ Setup Service ของ promtail
```
$ vi /etc/systemd/system/promtail.service
```
in promtail.service file:
```
[Unit]
Description=Promtail client for sending logs to Loki
After=network.target

[Service]
ExecStart=/usr/local/bin/promtail/promtail-linux-amd64 -config.file=/opt/promtail/promtail-local-config.yaml
Restart=always
TimeoutStopSec=3

[Install]
WantedBy=multi-user.target
```
8. ทำการ Start promtail.service
```
$ systemctl start promtail.service
$ systemctl status promtail.service
```
9. Completed. 

![image](https://user-images.githubusercontent.com/77714043/212527228-1ef9758f-b2ff-4650-bb13-e4bdd25209c5.png)

10. Check ด้วยว่า port ของ loki ขึ้นรึยัง
```
$  netstat -tulpn
```
![image](https://user-images.githubusercontent.com/77714043/212527231-9019ed5a-1a25-4444-991d-64fb16235f67.png)

## Note:
- ที่เราทำ loki.service และ promtail.service ขึ้นมาเพราะว่าจะได้ไม่ต้องมาคอยใช้ command (ยกตัวอย่างของ loki: ./loki-linux-amd64 -config.file=loki-local-config.yaml) ในการสั่ง run เพื่อ start service เองทุกครั้ง
- systemctl daemon-reload ใช้สำหรับ reload พวกไฟล์ .service ต่าง ๆ

## Reference
- https://grafana.com/docs/loki/latest/installation/local/ (Install Loki & Promtail)
- https://github.com/grafana/loki/releases/ (Install Loki & Promtail)
- https://lindevs.com/install-promtail-on-ubuntu (Install Loki & Promtail)
- https://github.com/grafana/loki/issues/6915 (Solver Loki Config)