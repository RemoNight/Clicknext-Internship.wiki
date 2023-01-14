# Load Balance
**Assign:**
- เปลี่ยน Domain name web server Nginx จากเดิมที่มีแค่ ip: 10.0.1.113 ให้เป็น Mook-server1 และ 10.0.1.114 ให้ Mook-server2 โดยที่ดึงไฟล์จาก
- ทำ SSL ที่เครื่อง Load Balance (mook@10.0.1.112) <br>

## Create Cert (Acme)
- รอบนี้จะทำการต่อ Cert แบบ Root Directory เพราะเราไม่ได้ใช้ dns_cf หรือ cloudflare ในการสร้าง Domain: mook-lb.clicknext.net แล้ว (Domain: clicknext.net ใช้ NamedManager)
**Steps:**
1. เพิ่ม Sub-domain: mook-lb.clicknext.net, IP: 27.254.99.183 (ใช้ ip นี้ก่อนเพราะเราต้องการจะทำ Cert เลยจำป็นต้องใช้ ip public ถ้าใช้ ip private จะทำ cert ไม่ได้) ลงที่ NamedManager: https://27.254.137.97//namedmanager/

![image](https://user-images.githubusercontent.com/77714043/212460625-51e265b7-5954-4552-9132-fec38e37e6a8.png)

2. remote tp mook@27.254.99.183
```
$ ssh mook@27.254.99.183
```
3. ทำการ run script acme.sh เพื่อเป็นการทำ Cert (แบบ Root directory)
```
$ acme.sh --issue -d mook-lb.clicknext.net -w /var/www/clicknext/
```
4. Create directory สำหรับเก็บไฟล์ที่เกี่ยวกับ Cert (File: .cer & .key)
```
$ mkdir /etc/nginx/ssl
```
5. ทำการย้ายไฟล์ .cer (ตัวไหนก็ได้) & ไฟล์ key จาก ~/.acme.sh/mook-lb.clicknext.net/ ไปที่ /etc/nginx/ssl
```
$ mv mook-lb.clicknext.net.cer /etc/nginx/ssl/
$ mv mook-lb.clicknext.net.key /etc/nginx/ssl/
```

## transfer file from one server to another 
- เราต้องให้เครื่องที่เป็น ip pivate ไปเอาไฟล์ .cer & .key จากเครื่องที่เป็น ip public <br>
**Steps:**
1. 

- อย่าลืมไป Comment (# include /etc/nginx/sites-enabled/*;) ในไฟล์ /etc/nginx/nginx.conf  <br>

![image](https://user-images.githubusercontent.com/77714043/212460635-2bee8ca3-fa2c-4bd8-9d13-679ef68cb68a.png)



## Note:
- **scp**: เครื่อง ip private สามารถรับไฟล์จากเครื่อง ip public ได้ แต่เครื่อง ip public จะไม่สามารถส่งไฟล์ไปให้เครื่องที่เป็น ip private ได้ (ต้องให้เครื่อง ip private เป็นคนมารับจากเครื่อง ip public เอง)


## Reference

- https://serverfault.com/questions/196929/how-to-reply-with-200-from-nginx-without-serving-a-file
- https://askubuntu.com/questions/327601/how-to-transfer-files-from-one-server-to-another