- ใช้ Loki ในการนำ Audit Log ออกมาแสดง โดยที่เราจะต้องทำการติดตั้ง Audit ในทุกเครื่องก่อน
## Audit
**Steps:**
1. remote to root@192.168.60.108
```
$ ssh root@192.168.60.108
```
2. Install Audit
```
$ apt-get install auditd
```

## Grafana
**Steps:** <br>
1. Click Configuration => Select Data Sources 

![image](https://user-images.githubusercontent.com/77714043/212527250-d22fe367-45b8-46f9-89c6-7c7e9baadae1.png)

2. Search Loki & Add Loki 

![image](https://user-images.githubusercontent.com/77714043/212527256-c00ff6f2-af8a-4914-902b-b075ad7b6a21.png)

3. Input URL => Click Save & Exit 

![image](https://user-images.githubusercontent.com/77714043/212527260-ee7e9c4d-e810-4482-bd09-635ee3891f0b.png)

4. Click Explore 

![image](https://user-images.githubusercontent.com/77714043/212527263-3c031428-2729-4369-801f-203703864496.png)

5. Labels: Choose: job = Choose: audit => Click Run Query 

![image](https://user-images.githubusercontent.com/77714043/212527267-64856eac-b8b0-411e-ae81-04ce66d196d8.png)

6. Completed. (Show Logs of Audit) 

![image](https://user-images.githubusercontent.com/77714043/212527273-ba129ea2-f808-4b1c-8bbc-2f7b57885fbb.png)

## Note:
- Open Browser of Promtail => http://192.168.60.108:9080/


## Reference
- https://crashlaker.medium.com/which-logging-solution-4b96ad3e8d21 (Loki vs ELK)
- https://github.com/grafana/loki/issues/90 (add multi job to promtail config)
- https://grafana.com/docs/loki/latest/operations/troubleshooting/ (Solve: Data source connected, but no labels received. Verify that Loki and Promtail is configured properly)