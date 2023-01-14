# Resize Disk on VM Proxmox
**Assign:**
- เพิ่มขนาด Disk ที่ VM บน Proxmox 
- ในส่วนของ Partition เป็นแบบ Standard Partition

**Steps:** <br>
1. เลือกเครื่อง VM ที่ต้องการจะเพิ่มขนาด Disk > เลือก Hardware > เลือก Hard Disk 

![image](https://user-images.githubusercontent.com/77714043/212460664-58fbf258-c851-4bd1-9b2c-5fe2b023f119.png)


2. หลังจากที่ขั้นตอนที่ 1 > เลือก Disk Action > เลือก Resize

![image](https://user-images.githubusercontent.com/77714043/212460671-9f313ce5-ff8e-44c7-8bcd-9c1cf52524a3.png)


3. กำหนดขนาด Disk ที่เราต้องการจะเพิ่ม (สมมติว่าเพิ่มขนาด Disk เข้าไปอีก 10 GiB) <br>

![image](https://user-images.githubusercontent.com/77714043/212460678-79db3ad6-3a9c-4c9e-b78f-7dd31fe7be51.png)


4. จะเห็นได้ว่า Hard disk กลายเป็น 42 GiB แทนแล้ว

![image](https://user-images.githubusercontent.com/77714043/212460688-53df7745-e6d8-4850-943c-06245b0118bb.png)


5. ดูรายละเอียดของ Disk ได้ (ดูที่เป็น path / ) โดยใช้คำสั่งนี้
```
$ df -Th
```

![image](https://user-images.githubusercontent.com/77714043/212460694-80e45364-61d6-4a30-9936-5aedc51109b9.png)

จากรูปจะเห็นได้ว่าขนาดของ Disk ยังไม่มีการ Update เพราะงั้นเราจะต้องมาทำการ Update โดยเริ่มจาก Update Partition ก่อน <br>

6. ขยายขนาด Partition ด้วยคำสั่งนี้
```
$ growpart /dev/vda 2
```

![image](https://user-images.githubusercontent.com/77714043/212460696-489b5774-71a0-4671-a0f2-69631b8d03d0.png)


7. ทำการขยาย filesystem ด้วยคำสั่งนี้
```
$ resize2fs /dev/vda2
```

![image](https://user-images.githubusercontent.com/77714043/212460706-9d83d714-b33d-4595-ac23-ce226c77e6d8.png)


8. ใช้คำสั่ง df -Th อีกครั้งเพื่อเช็คดูว่า Disk มีการขยายขนาดแล้วรึยัง
```
$ df -Th
```

![image](https://user-images.githubusercontent.com/77714043/212460711-914d46b4-b5c7-485b-8e8a-f2202ebb7745.png)

จากภาพจะเห็นได้ว่า Disk ได้มีการขยายขนาดจาก 32 Gib มาเป็น 42 GiB เรียบร้อยแล้ว <br>

9. Completed

## Reference
- https://pve.proxmox.com/wiki/Resize_disks#1._Resizing_guest_disk
- https://dixmata.com/resize-disk-vm-proxmox/