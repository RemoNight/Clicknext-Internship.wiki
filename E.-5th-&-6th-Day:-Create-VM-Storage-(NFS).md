## Storage

- ในกรณีที่เราทำเครื่องที่เป็น public เราจะต้องปิดการเข้าถึงเครื่องที่เข้าถึงด้วย password และให้เข้าได้เฉพาะ public key แทนเท่านั้น <br>

**Steps:** 
1. install nfs ลงบนเครื่อง VM ที่เป็นตัว Storage (Server: เครื่อง mook@27.254.99.183)
```
host$ sudo apt update
host$ sudo apt install nfs-kernel-server
```
2. install nfs ลงบนเครื่อง Web server (nginx) ทั้ง 2 เครื่อง (เครื่อง mook@10.0.1.113 และเครื่อง mook@10.0.1.114)
```
client$ sudo apt update
client$ sudo apt install nfs-common
```
3. ทำการสร้าง folder ที่ต้องการจะแชร์ขึ้นมา
```
host$ sudo mkdir /var/nfs/general -p
```
4. เป็นคำสั่งที่ทำการ set up ไว้เพื่อความปลอดภัย
```
host$ sudo chown nobody:nogroup /var/nfs/general
```
5. ทำการเพิ่ม path folder, ip public (Client) และ permission ที่เราต้องการจะแชร์ลงใน /etc/exports
```
host$ sudo nano /etc/exports
```
![image](https://user-images.githubusercontent.com/77714043/212460021-c87b7382-2bd9-438b-ba5a-3c5aa65b6276.png)

6. หลังจากเพิ่ม path folder, ip public (Client) และ permission ต่าง ๆ เรียบร้อยแล้วให้ทำการ restart nfs-kernel-server
```
host$ sudo systemctl restart nfs-kernel-server
```
7. มาต่อที่ฝั่ง client ทำการสร้าง folder ที่จะมาเป็นตัวร้องรับไฟล์ต่าง ๆ ที่เราจะทำการแชร์จาก Storage (สร้างไว้ที่ / )
```
client$ sudo mkdir nfs-storage
```
8. ทำการ mount folder จากเครื่อง Server (Storage) มาที่เครื่อง Client โดยใช้คำสั่ง 
```
client$ mount 27.254.99.183:/var/nfs/general /nfs-storage/
```
9. ทำการ check ว่า mount สำเร็จหรือไม่ด้วยคำสั่งนี้ ถ้าสำเร็จจะได้ผลลัพธ์ดังรูป
```
client$ df -h
```

![image](https://user-images.githubusercontent.com/77714043/212460032-53534bae-d6d8-4fda-9562-f00125d709c4.png)

**Connect storage with nginx** <br>
10. ทำการแก้ไข root ในไฟล์ default ที่ /etc/nginx/sites-enabled ให้เป็น /path ของ storage ที่เราเอามาใช้แทน โดยที่เราจะต้องทำทั้ง 2 เครื่อง VM (mook@10.0.1.113 และ mook@10.0.1.114) ที่เป็นตัว nginx (Client)เลย
```
root@mook:/etc/nginx/sites-enabled# vim default
```

![image](https://user-images.githubusercontent.com/77714043/212460039-99321aff-6809-4d7b-861e-c8cc5ce0c14e.png)

11. ทำการ restart nginx (จำเป็นต้องทำ ไม่งั้นจะไม่มีอะไรเปลี่ยนแปลงจากเดิม)
```
client$ systemctl restart nginx
```
12. Completed <br>

![image](https://user-images.githubusercontent.com/77714043/212460042-c980eccd-81b6-42bd-804e-7a483a850919.png)



## Problem & Solve
- **ssh เข้าเครื่องที่เป็น Public ไม่ได้** <br>
**Solve:** <br>
ssh เข้ามาที่เครื่อง mook@27.254.99.183 ไม่ได้เพราะเราเปิด firewall เอาไว้ที่ตอนแรกเรา allow แค่

![image](https://user-images.githubusercontent.com/77714043/212460047-b8f4a9ff-1186-4274-ba7f-04a7615c0602.png)

สามารถไปแก้ไขได้เลยผ่านตัว VM mook@27.254.99.183 แม้จะไม่ได้เข้าผ่าน ssh ก็ตาม
1. สามารถ Check Firewall Status ได้จากคำสั่ง 
```
ufw status
```
2. ทำให้เราต้องใช้คำสั่ง sudo ufw allow 22/tcp เพื่อเป็นการ allow port 22 ก่อนถึงจะสามารถ ssh เข้าเครื่องได้
```
sudo ufw allow 22/tcp 
```
![image](https://user-images.githubusercontent.com/77714043/212460056-58fcc6ca-0109-4ab5-b9a3-f08b556ab843.png)

หรือทำการ disable ตัว firewall ไปก่อน
```
sudo ufw disable
```

- **Mount จากเครื่อง Client ไปเครื่อง Server ไม่ได้** <br>
Network ระหว่างเครื่อง Server และ Client มันอยู่กันคนละวงทำให้เราไม่สามารถ Mount จาก Client ไปหา Server ได้ <br>
**Solve:** <br>
1. ดู ip public ที่เครื่อง Client เพื่อดูว่าเครื่อง Client มี ip อะไรที่เป็นตัวเชื่อมต่อกับอินเทอร์เน็ตภายนอก (กรณีที่ Network ของเครื่อง Client ทั้ง 2 เครื่องเป็นวงเดียวกัน ก็ Check ip public แค่เครื่องเดียวพอ)
```
curl ifconfig.me
```

![image](https://user-images.githubusercontent.com/77714043/212460077-25ad2ca0-979b-4f09-8aeb-07cc734ce90d.png)

2. ทำการเพิ่มข้อมูลลงภายใน file exports ของเครื่อง Server ด้วยคำสั่งดังนี้ <br>
```
sudo nano /etc/exports
```

![image](https://user-images.githubusercontent.com/77714043/212460084-6675ba3d-ab99-41bb-800e-ac9687b9cfac.png)

3. สร้าง directory ขึ้นมาอัน 1 ที่ /root (ย้ำ ว่าต้องเป็นที่ / ( /root ) ห้ามเป็น / อื่น ) <br>
```
mkdir nfs-storage
```

![image](https://user-images.githubusercontent.com/77714043/212460095-98f8cefc-1041-4191-8afc-5a5f10b3df92.png)

4. ทำการ mount directory จากเครื่อง Server มาที่เครื่อง Client โดยใช้คำสั่ง <br>
```
mount 27.254.99.183:/var/nfs/general /nfs-storage/
```
ถ้า mount สำเร็จจะไม่มีแจ้งเตือน ERROR อะไรเลย <br>

![image](https://user-images.githubusercontent.com/77714043/212460100-1d8376cc-c29f-4280-8830-923b6ff9dc35.png)





## Note:
ถ้าต้องการจะลบ Folder ที่มีการ mount อยู่ จะต้องทำการ umount ก่อนทุกครั้งจึงจะสามารถลบได้ด้วยคำสั่ง
```
umount /path (/path ขึ้นอยู่กับว่าจะ unmount folder ชื่ออะไร)
```