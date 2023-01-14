## GitLab
**Assign** <br>
- ทำบนเครื่องที่ mook@10.0.1.117 ที่เราจะทำ CICD
- อยากให้มี Domain (mook-gitlab.clicknext.com) 
- อยากให้มี SSL (เปลี่ยนจาก  http -> https)
replace 'gitlab.example.com' -> 'mook-gitlab.clicknext.com' <br>

**Steps:**
1. ทำการเพิ่ม Domain ใน Cloudflare (ขั้นตอนการทำเกี่ยวกับ Cloudflare พี่นพทำให้)
```
mook-gitlab.clicknext.com
```
2. Remote to mook@10.0.1.117 
```
$ ssh mook@10.0.1.117
```
3. ทำการเปลี่ยน external_url จาก http://gitlab.example.com ให้เป็น Domain ที่เราได้ทำการสร้างไว้นั่นคือ
https://mook-gitlab.clicknext.com โดยไปแก้ไขไฟล์ผ่านคำสั่งนี้
```
vim /etc/gitlab/gitlab.rb
``` 

![image](https://user-images.githubusercontent.com/77714043/212460298-97ff5b18-b487-41d9-82ac-73a41aaab909.png)


## Acme
1. Install acme
```
$ curl https://get.acme.sh | sh -s email=my@example.com
```
2. Edit file account.conf (ตามภาพ)
```
$ vim .acme.sh/account.conf
```

![image](https://user-images.githubusercontent.com/77714043/212460312-a4657305-72ee-43c7-8653-f7e8d3fa1cb7.png)

3. Issue a cert
```
$ bash acme.sh --issue -d mook-gitlab.clicknext.com --dns dns_cf --log
```
4. Edit file gitlab config
```
$ vim /etc/gitlab/gitlab.rb (ssl: http => https)
```

![image](https://user-images.githubusercontent.com/77714043/212460319-50272e92-6eec-4d94-9fdb-8554ed8d3fa6.png)

- เป็นการนำ Cert และ Key ที่เราได้มาหลังจาก Acme โดยที่นำไปใส่ในตัวของ Nginx ที่ไฟล์ config ของ gitlab
5. เป็นคำสั่งคล้าย ๆ restart โดยที่ทุกครั้งที่มีก่ีแก้ไขไฟล์ config ของ gitlab (gitlab.rb)
```
$ gitlab-ctl reconfigure
```

## Note:
- acme: ในส่วนของการทำ acme ครั้งนี้ เราได้ทำการต่อ Cert แบบต่อ DNS (ครั้งนี้ใช้ Cloudflare ทำให้เราต่อ Cert แบบ dns_cf ได้)
- ssl: ใช้ไฟล์ fullchain.cer (จริง ๆ แล้วนามสกุลไฟล์จะเป็น .crt ก็ได้ สำคัญที่ข้อมูลข้างในมากกว่า แต่ควรใช้ไฟล์ที่เป็น fullchain) กับ .key 

## Reference
- https://github.com/acmesh-official/acme.sh