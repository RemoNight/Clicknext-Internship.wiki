## Jenkins
**Assign**
- ทำ URL (Domain: mook-jenkins.clicknext.com)
- ทำ SSL (เปลี่ยนจาก http -> https) ใช้ Cert ของ Acme
- เปลี่ยน conf Jenkins จาก 113 มาที่ 10.0.1.112 (มาไว้เครื่อง storage) 

## URL - Domain: mook-jenkins.clicknext.com & Config Jenkins
1. ทำการเพิ่ม Domain ใน Cloudflare (ขั้นตอนการทำเกี่ยวกับ Cloudflare พี่นพทำให้)
```
mook-jenkins.clicknext.com
```
2. remote to mook@10.0.1.112
```
$ ssh mook@10.0.1.112
```
3. สร้าง config jenkins สำหรับ port 80 (http) ก่อน โดยตั้งค่าต่าง ๆ ดังรูป
```
$ vim /etc/nginx/conf.d/mook-jenkins.clicknext.com.conf
```

![image](https://user-images.githubusercontent.com/77714043/212460428-13fa2d31-d2ef-4117-a50e-a557d882c3c5.png)


## Create Cert (Acme)
- เครื่อง VM (mook@10.0.1.112) มี acme อยู่แล้วเลยไม่ต้องติดตั้งเพิ่มและสามารถทำ Cert ได้เลย
- รอบนี้จะทำการต่อ Cert แบบ DNS เพราะเราใช้ Cloudflare ในการสร้าง Domain: mook-jenkins.clicknext.com (Domain: clicknext.com ใช้ Cloudflare)

**Steps:**
1. เพิ่มข้อมูลลงที่ไฟล์ ~/.acme/account (ที่วงไว้คือส่วนที่แก้ไขเพิ่มเติม)
```
$ vim ~/.acme.sh/account.conf
```

![image](https://user-images.githubusercontent.com/77714043/212460431-183ffe71-f304-439f-aab3-fc8ed7d6036f.png)

ปล. จำเป็นต้องมาแก้ไขที่ไฟล์นี้ก่อนจึงจะสามารถรัน bash acme.sh ได้สำเร็จ <br>
2. ทำการ run script acme.sh ได้เลยเพื่อเป็นการทำ Cert
```
$  bash acme.sh --issue -d mook-jenkins.clicknext.com --dns dns_cf --log
```


## SSL
**Steps:**
1. สร้าง config jenkins สำหรับ port 443 (https)
```
$ vim /etc/nginx/conf.d/mook-jenkins.clicknext.com.ssl.conf
```

![image](https://user-images.githubusercontent.com/77714043/212460440-c1f066ec-7cb1-4209-bdae-9926dcb674df.png)

- จากรูปจะเห็นได้ว่าจะมีการทำ proxy_pass เพื่อเตะจาก Domain: mook-jenkins.clicknext.com ไปที่ port 10.0.1.117:8081 ที่เรากำหนดไว้เพื่อใช้สำหรับ Jenkins 
2. เพื่อเป็นการ Check syntax ในไฟล์ Config ทุกครั้งก่อนจะ restart
```
$ nginx -t
```
3. เป็นการ Restart Nginx ใหม่ (ต้องทำทุกครั้งเวลามีการแก้ Config)
```
$ systemctl restart nginx 
```
4. Completed

![image](https://user-images.githubusercontent.com/77714043/212460451-d8e7d0bf-f90a-440b-a78f-b2002f7b9d93.png)


## Note:
- **scp**: เครื่อง ip private สามารถรับไฟล์จากเครื่อง ip public ได้ แต่เครื่อง ip public จะไม่สามารถส่งไฟล์ไปให้เครื่องที่เป็น ip private ได้ (ต้องให้เครื่อง ip private เป็นคนมารับจากเครื่อง ip public เอง)
- จำเป็นต้องมี Config ของ port 80 ก่อนแล้วค่อยเตะไปให้ที่ Config ของ port 443
- โยก Config Jenkins จากเครื่อง VM (mook@10.0.1.117) ไปที่เครื่อง VM (mook@10.0.1.112) เพราะว่าปกติแล้วเครื่อง VM เครื่องนึงควรมีแค่ 1 Service และที่สำคัญเลยเพราะว่ารอบนี้ Nginx มันอยู่ภายใต้ GitLab (เป็น nginx ของ gitlab ไม่ใช่ nginx standard) ซึ่งจะยุ่งยากในการทำ Config Jenkins เลยโยกไปทำเครื่อง VM (mook@10.0.1.112) ที่มี Nginx Standard 
- วิธีแยกว่าเป็น Nginx GitLab หรือ ​Nginx Standard <br>

Nginx ที่อยู่ภายใต้ GitLab จะใช้คำสั่ง
```
$ gitlab-ctl status nginx
```
Nginx Standard จะใช้คำสั่ง
```
$ systemctl status nginx
```