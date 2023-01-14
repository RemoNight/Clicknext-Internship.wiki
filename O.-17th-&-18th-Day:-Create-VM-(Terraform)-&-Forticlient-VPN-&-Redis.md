# Create Template & VM (4 machines) & Install Redis Version 6
**Assign:** <br>
- ทำการสร้างเครื่อง VM ubuntu server version 20.04 ทั้งหมด 4 เครื่อง สำหรับใช้ทดสอบระบบ chatcone redis <br>

**Promox:** <br>
- url: https://10.0.77.1:8006 <br>
- user: root <br> 
- pass: rNw4o7L@ <br> 
- nodename: node2 <br> 

**Spec:** <br>
- os: ubuntu server 20.04 <br>
- name: Gingtest-redis{1,2,3,4} <br>
- ip: 10.0.77.41 - 44 <br>
- cpu: 2 core <br>
- ram: 4 GB <br>
- disk: 30 GB <br>

**Service:** <br>
- redis server version 6 <br>

## Forticlient vpn (Account)
    remote-gateway: 27.254.208.1
    customize-port: 10443
    user: intern05
    pass: intern05@


## Create Template (Terraform)
- Create Template (Ubuntu 20.04) <br>

**Steps:**
1. Remote to Proxmox server => root@10.0.77.2 (node2)
```
$ ssh root@10.0.77.2
```
2. Download Image Ubuntu 20.04
```
$ wget https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64.img
```
3. Create New VM
```
$ qm create 102004 --name "ubuntu-2004-cloudinit-template" --memory 2048 --net0 virtio,bridge=vmbr0
```
4. import ubuntu 20.04 disk image ลงที่ Proxmox Storage (local-lvm)
```
$ qm importdisk 102004 focal-server-cloudimg-amd64.img local-lvm
```
5. ทำการแนบ Disk ใหม่กับ VM ที่เป็น virtio drive
```
$ qm set 102004 --scsihw virtio-scsi-pci --virtio0 local-lvm:vm-102004-disk-0
```
6. ทำการตั้งค่า Hard drive ใช้เพื่อส่งข้อมูลของ Cloud-init ไปยัง VM
```
qm set 102004 --ide2 local-lvm:cloudinit
```
7. ทำการตั้งค่า Bootdisk เพื่อ import Ubuntu 20.04
```
$ qm set 102004 --boot c --bootdisk virtio0
```
9. ทำการกำหนดและตั้งค่า Serial
```
$ qm set 102004 --serial0 socket --vga serial0
```
10. เป็นการ Enable Qemu agent
```
$ qm set 102004 -agent 1
```
11. Create template (Completed) 
```
$ qm template 101804
```


## Create VM by Terraform
- สร้าง VM ทั้ง 4 เครื่องโดยผ่าน Terraform <br>

**Steps:**
1. สร้าง Folder ไว้เก็บไฟล์ต่าง ๆ ที่ใช้กับ Terraform
```
$ mkdir terraform-01
```
2. เปิด folder ผ่าน VSCODE เพื่อทำการสร้างไฟล์ main.tf, provider.tf, variables.tf <br>
- File: main.tf (จะรวม resource ท้งหมดของทั้ง 4 เครื่องไว้ในที่ไฟล์ main เดียวกันเลย) <br>

![image](https://user-images.githubusercontent.com/77714043/212460771-8bed818c-9ea0-4c01-9079-3b6b5f70e71c.png)

- File: provider.tf <br>

![image](https://user-images.githubusercontent.com/77714043/212460778-79137c84-2f6e-4304-88da-1d56be9e8817.png)

- File: variables.tf (ตรง ssh_key เป็น id_rsa.pub ของเครื่อง FennecFoxy@MacBook-Pro)<br>

![image](https://user-images.githubusercontent.com/77714043/212460785-a98ae94f-60d9-4946-9de7-89d1c9d878e7.png)


3. ทำการติดตั้ง proxmox provider
```
$ terraform init
```
4. ทำการ Check detail ต่าง ๆ ก่อนที่เราจะทำการ Apply
```
$ terraform plan
```
5. ทำการ Apply
```
$ terraform apply
```



## Install Redis on Ubuntu 20.04 (Version 6)
- ติดตั้ง Service Redis version 6 ลงบน VM ที่สร้างขึ้นมาทั้ง 4 เครื่อง <br>

**Steps:** <br>
1. Update the ubuntu
```
$ sudo apt update 
$ sudo apt -y upgrade 
```
2. Install redis
```
$ curl https://packages.redis.io/gpg | sudo apt-key add -
$ echo "deb https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
$ sudo apt-get update
$ sudo apt-get install redis
```
3. Check info about redis เพื่อเช็คว่า redis มี version อะไรที่สามารถติดตั้งได้บ้าง (Installed คือ Version ที่เราติดตั้ง ถ้า none แปลว่าไม่มี Redis ในเครื่อง และ Candidate คือ Version แนะนำ / ล่าสุด)
```
$ apt-cache policy info redis
```

![image](https://user-images.githubusercontent.com/77714043/212460802-f72e79bb-5b2c-4aaf-99e8-a354db9b8c24.png)

4. **Optional** — เป็น step ที่ทำตอนเราต้องการจะลบ redis ที่มีอยู่ทั้งหมดออกจากเครื่อง VM
```
$ apt remove --purge redis*
```
5. Check info redis อีกรอบเพื่อเช็คว่าลบ Redis ออกจากเครื่องแล้ว (ถ้าลบ Redis สำเร็จแล้วผลลัพธ์จะได้ดังรูป)
```
$ apt-cache policy info redis
```

![image](https://user-images.githubusercontent.com/77714043/212460810-a6f2b952-c0f2-4728-b5f1-cca997f24216.png)

6. Install redis-tools (จำเป็นต้อง install redis-tools ก่อนพร้อมกับระบุ version ที่เราต้องการจะลงได้เลย)
```
$ apt install redis-tools=6:6.2.7-1rl1~focal1
```
7. Install redis-server 
```
$ apt install redis-server=6:6.2.7-1rl1~focal1
```
8. Install redis-sentinel (พี่กิ่งใช้เลยต้องลง sentinel ด้วย)
```
$ apt install redis-sentinel=6:6.2.7-1rl1~focal1
```
9. หลังจากทำการติดตั้ง redis ทุกอย่างเรียบร้อยแล้วให้ทำการ Check version
```
$ redis-server -v
$ redis-cli -v
```
10. Completed


## Note:
- เวลาจะสร้าง VM ใหม่จากไฟล์ terraform (.tf) จากไฟล์เดิมสามารถทำได้ แต่ต้องลบไฟล์ terraform.tfstate และ .terraform.lock.hcl ก่อน แล้วค่อยทำตั้งแต่ขั้นตอนที่ 3 ของ Create VM by Terraform ใหม่


## Reference
- https://citizix.com/how-to-install-and-configure-redis-6-on-ubuntu-20-04/ (Install Redis 6 on Ubuntu 20.04)
- https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-redis-on-ubuntu-16-04 (Config Redis)