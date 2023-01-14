# Certificate Nexus
**Steps:**
1. ทำการเพิ่ม Sub-domain: mook-nexus ใน Domain: clicknext.net <br>
![image](uploads/26be7820353a3623a5c3840e199ca703/image.png) <br>
2. Remote to mook@27.254.99.183
```
$ ssh mook@27.254.99.183
```
3. Create file .cer & .key by Acme
```
$ acme.sh --issue -d mook-nexus.clicknext.net -w /var/www/clicknext/ --log
```
4. Move file .cert & .key to /etc/nginx/ssl
```
$ mv ~/.acme.sh/mook-nexus.clicknext.net/mook-nexus.clicknext.net.cer mook-nexus.clicknext.net.cer
$ mv ~/.acme.sh/mook-nexus.clicknext.net/mook-nexus.clicknext.net.key mook-nexus.clicknext.net.key
```
5. Give permission read on file .key (ถ้าไม่ทำจะไม่สามารถ scp ข้ามเครื่องได้)
```
$ chmod 644 mook-nexus.clicknext.net.key
```
Pic 1: before give permission <br>

![image](https://user-images.githubusercontent.com/77714043/212461020-e83476ec-6b94-403e-9f13-3bb5bfcb749c.png)

Pic 2: After give permission <br>

![image](https://user-images.githubusercontent.com/77714043/212461026-c55e08f5-47fb-49e1-bd2c-a8b63e2d3bf2.png)

6. Remote to mook@10.0.1.112
```
$ ssh mook@10.0.1.112
```
7. นำไฟล์  .cer & .key จาก mook@27.254.99.183 (ip public) มาไว้ที่เครื่อง mook@10.0.1.112 (ip private) 
```
$ scp mook@27.254.99.183:/etc/nginx/ssl/mook-nexus.clicknext.net.cer /etc/nginx/ssl
$ scp mook@27.254.99.183:/etc/nginx/ssl/mook-nexus.clicknext.net.key /etc/nginx/ssl
```
8. Create file config for nexus (http)
```
$ vim /etc/nginx/conf.d/mook-nexus.clicknext.net.conf
```

![image](https://user-images.githubusercontent.com/77714043/212461033-c0e1d443-ad90-49a7-97fd-3e0ba2957ab4.png)

9. Create file ssl config for nexus (https)
```
$ vim /etc/nginx/conf.d/mook-nexus.clicknext.net.ssl.conf
```

![image](https://user-images.githubusercontent.com/77714043/212461043-687d4ec3-a6ea-473a-b3b3-82b32def4ad2.png)


10. Check syntax nginx
```
$ nginx -t
```
11. Restart nginx
```
$ systemctl restart nginx
```
12. Completed <br>

![image](https://user-images.githubusercontent.com/77714043/212461050-523cdaf9-498b-4b29-b6e9-8a2ae3384240.png)
