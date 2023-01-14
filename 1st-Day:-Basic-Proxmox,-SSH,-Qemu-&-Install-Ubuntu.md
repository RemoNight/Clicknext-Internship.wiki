## Open VPN (ไม่จำเป็นต้องใช้ VPN เสมอไป)
Steps:
1. Download OpenVPN
2. Download file OpenVPN From P'Thew (Gmail)
3. Import Profiles ด้วยไฟล์ .ovpn ที่โหลดมา 
4. Connected OpenVPN Profile
5. Completed


## Install Ubuntu Server
Steps:
1. Download Ubuntu Server <br />

![image](https://user-images.githubusercontent.com/77714043/212397528-97ec10d8-c9f4-4edb-81fa-597d2cb345da.png)

2. หา Local ที่มี ISO Image

![image](https://user-images.githubusercontent.com/77714043/212397866-79fee392-656f-49d2-88e4-af5fb60282b2.png)

3. Completed


## Create VM on proxmox
Steps:
1. Create VM 

![image](https://user-images.githubusercontent.com/77714043/212397969-4be0e05a-7ceb-4fb2-b492-8428e1a8f211.png)

2. เลือก Node และ ตั้งค่าพวก VM ID กับ Name

![image](https://user-images.githubusercontent.com/77714043/212459363-0b5bcd70-b6c1-4a0c-aaec-cc87c3c00edd.png)

3. เลือก ISO Image เช่น วันนี้โหลด ubuntu-20.04.4-live-server-amd64.iso มาใช้ (ต้อง Install ubuntu server ก่อน)

![image](https://user-images.githubusercontent.com/77714043/212459371-9263483b-8f7f-41a0-9667-c578fa3a0d51.png)

4. เลือก Bus/Device เป็น VirtIO Box <br>

![image](https://user-images.githubusercontent.com/77714043/212459376-08f3aaa6-e8da-4fa4-914c-afb9437bc417.png)

5. Set เป็น 4 Core <br>

![image](https://user-images.githubusercontent.com/77714043/212459382-ccb2092f-d486-4226-b4aa-c707a8d17ffb.png)

6. Set Memory เป็น 4096 (1024*4) <br>

![image](https://user-images.githubusercontent.com/77714043/212459388-07a7cb72-a4d1-40c0-9c92-b221ce3cd003.png)

7. Confirm (Completed)


**Check VM**
1. หลังจากที่สร้าง VM เรียบร้อยแล้วอย่าลืมมาลอง Login ผ่านตัว VM <br>

![image](https://user-images.githubusercontent.com/77714043/212459391-11944b7d-7856-4629-90da-79472d922e87.png)

2. หลังจากที่ login ได้แล้วให้ลอง ping -c3 google.com ดูว่าตัว VM นี้สามารถเชื่อม Ineternet ออกไปข้างนอกได้มั้ย 
ถ้าได้ จะได้ผลลัพธ์ตามภาพนี้

![image](https://user-images.githubusercontent.com/77714043/212459395-64e75dea-f1a6-4a0f-8388-91e5df35cf0d.png)

3. ถ้า ping -c3 google.com แล้วไม่ได้ให้ลองไป Check Network ของตัว VM ดูว่าถูกมั้ย

![image](https://user-images.githubusercontent.com/77714043/212459408-691023d6-ecff-4c6a-8c81-ccd5ffec4c5e.png)

4. Completed



## SSH
1. ssh username@ip_address ทำเพื่อที่จะ remote ไปที่เครื่อง VM เครื่องนั้น ๆ เช่น ssh mook@10.0.1.112 หลังจากนั้นจะมีการเด้ง password มาให้ใส่ พอใส่ password เสร็จและถูกต้องก็จะสามารถเข้าเครื่อง VM username: mook ได้
2. ทุกครั้งที่หลังจากสร้าง VM เรียบร้อยแล้ว และทำการ ssh เข้ามาจะต้อง apt update && apt full-upgate -y ทุกครั้ง 
(ห้ามลืม !! ) 
3. Completed


## Snapshort on Proxmox
- สามารถย้อนกลับมาแก้ไข snapshort ตัวก่อน ๆ ได้ และทุกครั้งที่แก้แล้ว Save ใหม่ระบบจะทำการ Save เป็นตัวใหม่ให้เอง (จะไม่มีการ Save ทับตัวเดิม)
- ทุกครั้งที่จะ Take Snapshort จะต้องปิดเครื่องก่อนทุกครั้ง (init 0)

![image](https://user-images.githubusercontent.com/77714043/212459420-f2c65f7f-bcf3-4828-a7b3-5fa4b9771820.png)





## Create SSH Key
Steps:
1. ssh-keygen เป็นการสร้าง Key โดยที่จะมี Key Public (~/.ssh/id_rsa.pub) และ Key Private (~/.ssh/id_rsa)
2. mv ~/.ssh/id_rsa key เป็นการย้ายข้อมูลจากไฟล์ id_rsa ไปใส่ที่ key แทน
3. mv ~/.ssh/id_rsa.pub key.pub เป็นการย้ายข้อมูลจากไฟล์ id_rsa.pub ไปใส่ที่ key.pub แทน (ชื่อไฟล์ Key ต้องเหมือนกัน)
4. ssh-copy-id -i ~/.ssh/key mook@10.0.1.112 เป็นการ Copy Key จากเครืองเราไปเครื่อง mook@10.0.1.112 ซึ่งไฟล์ที่โดน Copy ไปจะเป็น Key Public
5. ssh -i ~/.ssh/key mook@10.0.1.112 เป็นการใช้ไฟล์ Key ในการเข้ารหัสได้เลยโดยที่เราไม่จำเป็นต้องกรอกรหัสแล้ว
ปล.ภายในไฟล์ ~/.ssh/key.pub บนเครื่องเราเองจะตรงกับไฟล์ ~/.ssh/authorized_keys ใน mook@10.0.1.112 
6. Completed


## Install Qemu guest agent for Ubuntu
- เป็น Service 1 ใน proxmox
- ทำตาม Step ได้ใน https://www.snel.com/support/nstall-qemu-guest-agent-for-debian-ubuntu/ ได้เลย
- ใช้คำสั่ง sudo systemctl --now enable qemu-guest-agent แทนได้เพื่อเป็นการ Start & Enable ได้เลยในครั้งเดียว