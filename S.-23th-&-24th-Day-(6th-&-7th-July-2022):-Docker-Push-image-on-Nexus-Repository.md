## Install Docker
- ทำการ Install docker ก่อนเพราะเราจะทำการ push image ด้วย docker เข้า nexus
```
$ curl -fsSL https://get.docker.com | sh
```

## Nexus Conf 
**Steps:**
1. Remote to mook@10.0.1.112
```
$ ssh mook@10.0.1.112
```
2. Create file .conf and .ssl.conf for nexus
```
$ vim /etc/nginx/conf.d/mook-nexus.clicknext.net.conf
```

![image](https://user-images.githubusercontent.com/77714043/212461091-d50f89a1-7e01-43fb-aa6d-f2f1c5ef949e.png)

```
$ vim /etc/nginx/conf.d/mook-nexus.clicknext.net.ssl.conf
```

![image](https://user-images.githubusercontent.com/77714043/212461099-38935921-b30b-4060-8f82-a95f212ef9ae.png)

3. Check syntax nginx
```
$ nginx -t
```
4. Restart nginx 
```
$ systemctl restart nginx
```

## Setup Nexus Repository
**Steps:** <br>
1. Setup Realms ในส่วนของ Docker Bearer Token Realm ให้เป็น Active

![image](https://user-images.githubusercontent.com/77714043/212461115-9ce6cef4-cdb3-48a5-a5ee-72a0c89852c9.png)

2. Remote to mook@10.0.1.117
```
$ ssh mook@10.0.1.117
```
3. ทำการสร้างไฟล์ daemon.json ขึ้นมาเพื่อ Setup ค่าเกี่ยวกับ insecure-registries (format => ip:repository port)
```
$ vim /etc/docker/daemon.json
```

![image](https://user-images.githubusercontent.com/77714043/212461126-836f4da1-de44-4b08-8081-d3445fd34300.png)

4. ทำการเพิ่ม 10.0.1.112 mook-nexus.clicknext.com ลงบนไฟล์ hosts เพื่อให้ทุกครั้งที่เราเข้า Domain: mook-nexus.clicknext.com จะได้วิ่งมาเข้าที่ ip: 10.0.1.112 (config nginx ของ nexus อยู่ที่เครื่อง 10.0.1.112 เลยต้องมเครื่องนี้)
```
$ vi /etc/hosts
```

![image](https://user-images.githubusercontent.com/77714043/212461137-263aa790-a90f-4080-8b16-b6f77b9d3a93.png)


## ยังเขียนไม่จบ อย่าลืมมาเขียนต่อ !!!