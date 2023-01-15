## VM
- เราต้องไป Install Node Exporter ในทุก ๆ เครื่องที่เราต้องการจะนำข้อมูลมาแสดงบน Dashboard (ยกตัวอย่างจากเครื่อง 192.168.60.122) <br>

**Steps:**
1. Remote to root@192.168.60.122
```
$ ssh root@192.168.60.122
```
2. ทำการ Update package & Install Node Exporter
```
$ apt-get update
$ apt-get install prometheus-node-exporter
```
3. ใช้ netstat เพื่อเช็คว่ามี port 9100 ของ node exporter ขึ้นรึยัง (ถ้าขึ้นแล้วแปลว่า install สำเร็จ)
```
$ netstat -tulpn
```

![image](https://user-images.githubusercontent.com/77714043/212526670-ced2509a-ac23-44a3-84ea-4c9d447d6145.png)

4. Remote to root@192.168.60.108 (เครื่อง Grafana & Prometheus)
```
$ ssh root@192.168.60.108
```
5. มาแก้ config ใน prometheus.yml 
```
$ vi /etc/prometheus/prometheus.yml
```
In file prometheus.yml: 
```
# Sample config for Prometheus.

global:
  scrape_interval:     15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
      monitor: 'example'

# Alertmanager configuration
alerting:
  alertmanagers:
  - static_configs:
    - targets: ['localhost:9093']

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 5s
    scrape_timeout: 5s

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
      - targets: ['localhost:9090']

  - job_name: node
    # If prometheus-node-exporter is installed, grab stats about the local
    # machine by default.
    static_configs:
      - targets: ['192.168.60.108:9100']
      - targets: ['192.168.60.122:9100']
      - targets: ['192.168.60.124:9100']
      - targets: ['192.168.60.123:9100']
```

![image](https://user-images.githubusercontent.com/77714043/212526683-37aeae10-cbcf-400f-8d67-9ff308645d1d.png)

6. ทำการ Restart prometheus service
```
$ systemctl restart prometheus
```
7. ทำการ Check ว่า Prometheus Service ใช้งานได้ปกติรึเปล่า
```
$ systemctl status prometheus
```

## Prometheus
- เข้า ip 192.168.60.108:9090 นี้ผ่าน Browser เพื่อเช็คว่ามีการอัพเดทข้อมูลรึยัง (หากว่ามีการอัพเดทข้อมูลแล้วสำเร็จจะเป็นดังรูปข้าต่อไปนี้)

![image](https://user-images.githubusercontent.com/77714043/212526693-f0299bde-44d7-48dc-ab2d-a4bbb4c55b8f.png)

## Grafana
- เข้า ip 192.168.60.108:3000 นี้ผ่าน Browser เพื่อเช็คว่ามีการอัพเดทข้อมูลเพิ่มเติมรึยังบน Dashboard (หากว่ามีการอัพเดทข้อมูลแล้วสำเร็จจะเป็นดังรูปข้าต่อไปนี้) <br>

**Steps:** <br>

1. Click Dashboards > Click New > Click Import 

![image](https://user-images.githubusercontent.com/77714043/212526700-6d37890e-61d3-4ee8-9af0-e5fafd224938.png)

2. กรอก Template ID ที่เราต้องการจะใช้ > Click Load 

![image](https://user-images.githubusercontent.com/77714043/212526708-1964435b-6192-4fe2-bfa1-de7ed5ad5858.png)

3. Click Import (ในรูปมันมี Dashboard นี้อยู่แล้วเลยมีการแจ้งเตือนว่ามีอยู่แล้วนะ ถ้าจะ import มันจะ Import ซ้ำ) 

![image](https://user-images.githubusercontent.com/77714043/212526717-d41cb5ba-1384-42b7-9498-0fffcba9d105.png)

4. Completed.

![image](https://user-images.githubusercontent.com/77714043/212526724-3f1973cd-aa55-4de1-9c4c-505e02be5ca1.png)

## Friday 23rd September: Go to Huawei Thailand !

## Note:
- ในไฟล์ prometheus.yml เช็คเรื่องการเว้นวรรคิหรือเว้นช่องไฟดี ๆ เพราะอาจจะเป็น 1 ใน error ได้

## Reference
- https://stackoverflow.com/questions/60184167/can-i-monitor-multiple-servers-using-prometheus (add multi server to single dashboard)
- https://grafana.com/grafana/dashboards/ (Grafana: Template Dashboards)