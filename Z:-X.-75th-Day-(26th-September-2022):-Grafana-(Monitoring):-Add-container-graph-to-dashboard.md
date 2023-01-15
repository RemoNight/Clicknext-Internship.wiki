## VM 
- เพิ่ม cAdvisor ใน docker-compose บนเครื่อง VM ที่มี ​Container (ยกตัวอย่างจากเครื่อง 192.168.60.123 ที่มี Container: Nginx และ Wordpress ภายในเครื่อง) เพื่อที่ cAdvisor จะสามารถดึงข้อมูลต่าง ๆ จาก Container มาแสดงใน Dashboard <br>

**Steps:** <br>
1. Remote to root@192.168.60.123
```
$ ssh root@192.168.60.123
```
2. ทำการ check ก่อนว่ามี container อยู่มั้ย (ถ้ามีอยู่ให้ทำการ down ก่อน เพื่อที่จะได้ up ใหม่)
```
$ docker-compose down
```
3. ทำการแก้ไขไฟล์ใน docker-compose.yml
```
$ vi docker-compose/docker-compose.yml
```
In file docker-compose.yml:
```
version: '3.3'
services:
    nginx:
        image: nginx:latest
        container_name: nginx
        restart: always
        volumes:
        # - /usr/local/share/nginx/conf.d:/etc/nginx/conf.d
        - ./nginx/conf.d:/etc/nginx/conf.d
        - /var/www/wordpress:/var/www/html/wordpress
        ports:
          - 80:80
          - 443:443
        # depends_on:
        #   - wordpress

    wordpress:
        image: wordpress:php8.1-fpm
        container_name: wordpress
        restart: always
        # ports:
        #     - 9000:80
        volumes:
            - /var/www/wordpress:/var/www/html

    cadvisor:
        image: gcr.io/cadvisor/cadvisor:latest
        container_name: cadvisor
        ports:
          - 8080:8080
        volumes:
            - /:/rootfs:ro
            - /var/run:/var/run:rw
            - /sys:/sys:ro
            - /var/lib/docker/:/var/lib/docker:ro
```

![image](https://user-images.githubusercontent.com/77714043/212526767-f38146aa-ea44-4b8a-9b11-50ca355c6f8c.png)

4. ทำการ docker-compose up เพื่อที่จะสร้าง cAdvisor image & container
```
$ docker-compose up -d
```
5. ทำการ Check ว่าสร้าง cAdvisor ได้สำเร็จมั้ยด้วย:
```
$ docker ps
```

![image](https://user-images.githubusercontent.com/77714043/212526774-b3626238-d652-4efe-a639-7646c5b0fd3c.png)

6. ทำการ check ผ่าน Prometheus (192.168.60.108:9090) ได้ด้วย ถ้าสำเร็จจะได้ผลลัพธ์ดังภาพนี้ 

![image](https://user-images.githubusercontent.com/77714043/212526790-836b05ef-3608-4f00-94e5-311c3ba3c437.png)


## Grafana 
- เข้า Browsor : 192.168.60.108:3000 <br>

**Steps:** <br>
1. Click Dashboards > Click New > Click Import 

![image](https://user-images.githubusercontent.com/77714043/212526796-afb418de-0aba-4b3f-9284-59cb5d2bfb0a.png)

2. กรอก Template ID ที่เราต้องการจะใช้ > Click Load 

![image](https://user-images.githubusercontent.com/77714043/212526803-a8bdad7c-130b-4586-920c-702260cc53f6.png)

3. Click Import (ในรูปมันมี Dashboard นี้อยู่แล้วเลยมีการแจ้งเตือนว่ามีอยู่แล้วนะ ถ้าจะ import มันจะ Import ซ้ำ) 

![image](https://user-images.githubusercontent.com/77714043/212526816-0a5702a7-6ccb-45ea-8b3b-50c0aa87e081.png)

4. Completed.

![image](https://user-images.githubusercontent.com/77714043/212526821-fcc744a8-737d-4c2f-8dc1-0e26022c8487.png)


## Reference
- https://grafana.com/grafana/dashboards/ (Grafana: Template Dashboards)
- https://prometheus.io/docs/guides/cadvisor/ (prometheus: cAdvisor)
