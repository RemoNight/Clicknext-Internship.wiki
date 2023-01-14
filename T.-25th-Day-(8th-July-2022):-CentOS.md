**Assign:** <br>
- สร้าง VM (CentOS 7) และ Setup ให้เหมือนเครื่อง Dev จริง (ex: size disk) 
- ทำการ Update Version GitLab ให้เป็น Version ใหม่ล่าสุด (Version: 13.12.15 -> 15.1.2)

## Create CentOS (VM)
1. OS -> ISO image: CentOS-7-x86_64-Minimal-2009.iso (ในส่วนอื่น ๆ ขึ้นอยู่กับเราจะ Setup) <br>

![image](https://user-images.githubusercontent.com/77714043/212490977-bee4ad8f-4825-4749-9b4b-9103e45878fc.png)

## Setup CentOS

1. Select language: English <br>

![image](https://user-images.githubusercontent.com/77714043/212490990-c8ea8016-cdbc-4fe2-a6b9-99dcac235775.png)

2. Setup Date & Time <br>

![image](https://user-images.githubusercontent.com/77714043/212491005-141d4e7a-f8c7-4763-9419-fdc019c295c9.png)

3. Setup Partition <br>

![image](https://user-images.githubusercontent.com/77714043/212491025-8e98c3ee-7caf-4e95-86ac-3af03d01bc90.png)

3.1) เสร็จแล้วกด Done <br>

![image](https://user-images.githubusercontent.com/77714043/212491041-194c8074-bd18-41f9-9c6a-025818131569.png)

3.2 <br>

![image](https://user-images.githubusercontent.com/77714043/212491046-9ce7a4e6-1169-43a8-9d0a-eefba1f4c865.png)

3.3) <br>

![image](https://user-images.githubusercontent.com/77714043/212491054-953c02ef-f81d-4179-8d3b-0d020d81998f.png)

3.4) <br>

![image](https://user-images.githubusercontent.com/77714043/212491067-8893f441-d4fc-4efd-801d-270638203805.png)

3.5) กด Done 2 รอบ <br>

![image](https://user-images.githubusercontent.com/77714043/212491075-26cfc529-8cd9-4b27-8de3-984edbd2545f.png)

3.6) <br>

![image](https://user-images.githubusercontent.com/77714043/212491079-cce869cb-dd5f-4b19-9852-bc04630bec22.png)

4. Setup Network <br>

![image](https://user-images.githubusercontent.com/77714043/212491086-4cca1d66-7490-4bbb-821a-3be10db98a1a.png)

4.1) Config <br>

![image](https://user-images.githubusercontent.com/77714043/212491096-52935f82-c6bc-411d-90a1-deadb81067de.png)

4.2) <br>

![image](https://user-images.githubusercontent.com/77714043/212491107-40a88ff0-c5dd-429d-b541-88ff8c6bb4b8.png)

4.3) <br>

![image](https://user-images.githubusercontent.com/77714043/212491116-6b631df3-0528-4524-9c50-b0cc92741333.png)

5. Being Install <br>

![image](https://user-images.githubusercontent.com/77714043/212491123-54d34e1c-17ec-41b2-ad32-0debbc04ea00.png)

6. Set Root password <br>

![image](https://user-images.githubusercontent.com/77714043/212491133-5587215c-057a-43cb-ad10-9d3481893995.png)

7. reboot <br>

![image](https://user-images.githubusercontent.com/77714043/212491139-ee664eb8-9f99-4ac5-a5b2-f85e8895a84f.png)

8. Completed

## Resize disk CentOS on Proxmox
**Steps:**
1. 