**Assign:**
1. ทำ Domain (จากตอนแรกเข้า app ได้ด้วย ip: 27.254.99.191 ให้เข้าด้วย trr-dev.clicknext.co.th)
2. GitLab: สร้าง branch ของตัวเอง
3. ทำ Webhook ระหว่าง jenkins & gitlab (branch ของตัวเอง)
4. ทำ jenkinsfile (pipeline) โดยที่ภายใน jenkinsfile จะต้องสามารถ push & pull images ลงมาใช้งานได้
## DNS
**Steps:** <br>
1. ค้นหา Domain ที่จะใช้ก่อน (domain: clicknext.co.th) และ Click เลือก Domain นั้น <br>

![image](https://user-images.githubusercontent.com/77714043/212493879-84259f47-87cd-4927-b762-630b00d56367.png)

2. เลือก DNS <br>

![image](https://user-images.githubusercontent.com/77714043/212493883-83ca75fa-e8ff-4893-9a81-cc3693e08b66.png)

3. เลือก Add record <br>

![image](https://user-images.githubusercontent.com/77714043/212493885-6b575775-d00a-437a-aa94-97c262cf9b9b.png)

4. ทำการตั้งชื่อ Subdomain และกรอก IP ของเครื่อง -> เลือก Proxy (เพราะจะได้มี Cert) -> กด Save <br>

![image](https://user-images.githubusercontent.com/77714043/212493889-f61285c8-0622-4f7d-8ad7-ef0aa90df852.png)

5. ให้ลองไป Check SSL/TLS ว่าอยู่ในโหมดอะไร <br>

![image](https://user-images.githubusercontent.com/77714043/212493893-219300d2-7bda-498d-b50b-5b2de8bac3c3.png)

6. เลือกให้เป็น Flexible (ในกรณีนี้) <br>

![image](https://user-images.githubusercontent.com/77714043/212493902-a62134ce-c27e-41de-a4ca-479a4062724e.png)

##  Machine
**Steps:**
1. Remote to root@27.254.99.191
```
$ ssh root@27.254.99.191
```
2. เข้าไปใน directory เพื่อหาไฟล์ config (โดยในกรณีนี้ทุกอย่างทำผ่าน container config ของ nginx ก็อยู่ใน container เช่นกัน)
```
$ cd /root/trr-mgnt/reverse-proxy/conf.d
```
3. ทำการแก้ไขไฟล์ confing
```
$ vi tiwtorial.com.conf
```

![image](https://user-images.githubusercontent.com/77714043/212493922-0f32176a-75bc-4ad8-b49e-064255fd309e.png)

4. ทำการ Restart container nginx (nginx ตัวที่แก้ config)
```
$ docker restart reverse-proxy
```
5. Completed <br>

![image](https://user-images.githubusercontent.com/77714043/212493941-cff94799-b4d6-42cb-ab4f-f21c0a95edb7.png)


## Note

![image](https://user-images.githubusercontent.com/77714043/212493953-218b2da2-4cb8-4b8e-a1f9-138d374624ab.png)

- จากรูปคือ Container ทั้งหมด 6 ตัวที่ใช้ (ในตอนนี้)
- มี Container Nginx 2 ตัว แต่ตัวที่เราต้องไปแก้ Config คือ Containe ที่ชื่อว่า reverse-proxy เพราะ Container ตัวนี้เตะไปหา Container ที่ชื่อว่า Vuejs
- ที่ต้องแก้ Config ที่ Container reverse-proxy เพราะว่าถ้าลอง Down Container ทีละตัวแล้วว่าตัวไหนที่เตะไปหา Container vuejs (ที่เป็นตัว Application)