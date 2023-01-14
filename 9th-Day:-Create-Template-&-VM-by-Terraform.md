# Terraform
- **ทำการสร้าง Cloud-init Template โดยสร้างผ่าน Terraform และทำการสร้าง VM ผ่าน Template (clone) อีกที** <br>

**Assign** <br>
- ทำการสร้าง Template บน proxmox server ที่ pve-ceph-storage-02 (root@10.0.1.202)
- ใช้ Storage: ceph-vm
- ใช้ ubuntu 18.04 
- สร้าง VM โดยผ่านการ Clone มาจาก Template ที่เราได้ทำการสร้างไว้
## Create Template
steps: 
1. ทำการ remote เข้า proxmox server ก่อน 
```
$ ssh root@10.0.1.202
```
2. ติดตั้ง cloud-init 
```
$ apt-get install cloud-init
```
3. ทำการดาวน์โหลด Image (Ubuntu 18.04)
```
$ wget https://cloud-images.ubuntu.com/bionic/current/bionic-server-cloudimg-amd64.img
```
4. ทำการสร้าง VM ตัวใหม่
```
$ qm create 101804 --name "ubuntu-1804-cloudinit-template" --memory 2048 --net0 virtio,bridge=vmbr0
```
5. ทำการ import ubuntu 18.04 disk image ลงที่ Proxmox Storage (ceph-vm)
```
$ qm importdisk 101804 bionic-server-cloudimg-amd64.img ceph-vm 
```
6. ทำการแนบ Disk ใหม่กับ VM ที่เป็น virtio drive 
```
$ qm set 101804 --scsihw virtio-scsi-pci --virtio0 ceph-vm:vm-101804-disk-0
```
7. ทำการตั้งค่า Hard drive ใช้เพื่อส่งข้อมูลของ Cloud-init ไปยัง VM
```
$ qm set 101804 --ide2 ceph-vm:cloudinit
```
8. ทำการตั้งค่า Bootdisk เพื่อ import Ubuntu 18.04
```
$ qm set 101804 --boot c --bootdisk virtio0
```
9. ทำการกำหนดและตั้งค่า Serial 
```
$ qm set 101804 --serial0 socket --vga serial0
```
10. เป็นการ Enable Qemu agent
```
$ qm set 101804 -agent 1
```
11. เป็นการแปลงจาก VM ให้เป็น Template (Convert the VM into a template)
```
$ qm template 101804
```

## Create VM (Clone from template)
steps: <br>
1. สร้าง Folder ไว้เก็บไฟล์ต่าง ๆ ที่ใช้กับ Terraform
```
$ mkdir terraform-00
```
2. เปิด folder ผ่าน VSCODE เพื่อทำการสร้างไฟล์ main.tf, provider.tf, variables.tf <br>
file: main <br>

![image](https://user-images.githubusercontent.com/77714043/212460246-513f7b1d-c6e9-4165-abdc-0d4977cd9d47.png)

file: provider <br>

![image](https://user-images.githubusercontent.com/77714043/212460252-aa197f19-6aff-48ce-96e7-36f2f3a8e0dd.png)

file: variables <br>

![image](https://user-images.githubusercontent.com/77714043/212460256-021c957b-5002-4bda-a93e-8ae1c7910e61.png)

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
6. Completed

## Result 

![image](https://user-images.githubusercontent.com/77714043/212460265-05b43de8-4199-44b0-853c-c6823bfefc47.png)


## Reference
https://pve.proxmox.com/wiki/Cloud-Init_Support