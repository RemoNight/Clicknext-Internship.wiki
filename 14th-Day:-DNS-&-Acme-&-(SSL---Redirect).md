# DNS

**Assign**
1. check ว่า โดเมน ใช้ dns ที่ไหน พร้อมทั้ง ชี้ dns ให้ถูกต้อง
2. check ก่อนว่ามี acme ไหม
3. ทำ conf nginx สำหรับโดมเมน e-meeting.interactivemedia.me 
โดยแบ่งออกเป็น 2 ไฟล์ <br>
1.) e-meeting.interactivemedia.me.conf <br> 2.) e-meeting.interactivemedia.me.ssl.conf
<br> พร้อมทำ ssl และ redirect

## Check Domain (interactivemedia.me) & Add Domain Records
- Check ว่า โดเมน ใช้ dns ที่ไหน พร้อมทั้ง ชี้ dns ให้ถูกต้อง <br>

Steps:
1. Check Domain ว่าใช้ DNS ของที่ไหนด้วย https://intodns.com/ <br>

![image](https://user-images.githubusercontent.com/77714043/212460489-6bd441ee-ba82-4fcd-a521-5d9e9fb1d49a.png)


2. ทำการเข้าที่ https://128.199.148.162//namedmanager/ เพราะเรารู้แล้วว่า Domain ใช้ DNS ที่นี่ <br>
username: admin <br>
password: PieS@ftDNS <br>

![image](https://user-images.githubusercontent.com/77714043/212460501-348ab06a-4b1a-4d88-86bc-142e75830660.png)


3. Select Domains / Zones & Click View Domains <br>

![image](https://user-images.githubusercontent.com/77714043/212460509-b4aa326f-fc51-488a-a22d-af3a1c7521bf.png)


4. Select Domain Name: interactivemedia.me & Click Domain Records <br>

![image](https://user-images.githubusercontent.com/77714043/212460518-73427634-4a85-42b1-b0d5-03e7d3cdb5b9.png)


5. Add Host Records Configuration (Sub-Domain: e-meeting & IP: 27.254.99.182) & Save <br>

![image](https://user-images.githubusercontent.com/77714043/212460524-4d7c4a75-d5bf-4a02-a69a-2086630526a1.png)



## Check Acme on VM
- Check ก่อนว่ามี acme บนเครื่องไหม <br>

Steps:
1. ทำการเข้าเครื่อง VM (root@27.254.99.182) ก่อน ด้วยคำสั่ง
```
$ ssh root@27.254.99.182
```
2. Check ว่ามี acme ในเครื่องมั้ย ด้วยคำสั่ง ls -la (โดยที่ pwd: /root) ถ้ามี directory: .acme.sh แปลว่ามีบนเครื่องแล้ว
```
$ ls -la
```

![image](https://user-images.githubusercontent.com/77714043/212460534-af65bbae-6504-43a1-b13b-43ed737250ef.png)

## NGINX Configuration
- ทำ conf nginx สำหรับโดมเมน e-meeting.interactivemedia.me 
โดยแบ่งออกเป็น 2 ไฟล์ <br>
1.) e-meeting.interactivemedia.me.conf <br> 2.) e-meeting.interactivemedia.me.ssl.conf
<br> พร้อมทำ ssl และ redirect

**Steps:**
1. Create file e-meeting.interactivemedia.me.conf & Configure file
```
$ vim /etc/nginx/conf.d/e-meeting.interactivemedia.me.conf
```

![image](https://user-images.githubusercontent.com/77714043/212460551-60d0ce48-bbf0-41ab-8885-754b5ed7a26b.png)

2. ทำ Acme แบบ root directory  
```
$ acme.sh --issue -d e-meeting.interactivemedia.me -w /var/www/html/web-data/
```
3. Move file Cert & Key from .acme.sh/e-meeting.interactivemedia.me to /etc/nginx/ssl
```
$ mv .acme.sh/e-meeting.interactivemedia.me/fullchain.cer  /etc/nginx/ssl/e-meeting.interactivemedia.me.fullchain.cer
$ mv .acme.sh/e-meeting.interactivemedia.me/e-meeting.interactivemedia.me.key /etc/nginx/ssl
```
4. Create file e-meeting.interactivemedia.me.ssl.conf & Configure file (ต้อง Setting เกี่ยวกับพวก Socket ด้วย)
```
$ vim /etc/nginx/conf.d/e-meeting.interactivemedia.me.ssl.conf 
```

![image](https://user-images.githubusercontent.com/77714043/212460557-d79b5d81-6851-4783-b33d-84c5b4e5ade5.png)

5. Check Syntax
```
$ nginx -t
```
6. Reload Nginx
```
$ nginx -s reload
```
7. Completed <br>

![image](https://user-images.githubusercontent.com/77714043/212460563-059dc5d0-5ddb-463e-b53c-c035569f7f63.png)






## Note:
- **e-meeting.interactivemedia.me** <br>
=> e-meeting คือ Sub-domain <br>
=> interactivemedia.me คือ Domain


## Reference 
- https://github.com/acmesh-official/acme.sh
- https://www.tecmint.com/find-my-dns-server-ip-address-in-linux/
- https://intodns.com/