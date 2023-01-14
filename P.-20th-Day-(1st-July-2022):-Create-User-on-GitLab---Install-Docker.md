# Create User on GitLab & Hubdev account
**Assign:**
- พี่ทิวให้ลองสร้าง User บน GitLab
- ทำการสร้าง user gitlab และ hubdev account 
- ทำการ set default password มาให้เลยนะครับ ขอให้เป็น password จากการ auto generate
- Name : Sirawich Wassnatip
- user : sirawich.w
- email: sirawich.w@clicknext.com

**Steps:**
1. กดไปที่ปุ่ม Admin Area <br>

![image](https://user-images.githubusercontent.com/77714043/212460849-55007ad4-6677-492b-9aca-26d5143377e2.png)

2. กดที่ปุ่ม New User <br>

![image](https://user-images.githubusercontent.com/77714043/212460850-b39b579e-ff91-477f-98be-97ba4a46397b.png)

3. กรอกรายละเอียดต่าง ๆ ให้ครบและทำการ Set password (Random password) <br>

![image](https://user-images.githubusercontent.com/77714043/212460858-04dd4f6f-9db9-4ad9-b5c8-83c8a042e008.png)

4. Completed

# Create VM & Install Docker
**Assign:** <br>
สร้างใน proxmox : https://27.254.208.54:8006 <br>
VMID : 10990191 <br>
VM-name : dev-reimbursement <br>
IP : 27.254.99.191 <br>
user : ubuntu <br>
pass : rNw4o7L@ <br>
cpu : 4 cores <br>
mem : 4 GB <br>
disk : 100 GB <br>
(ให้ authen ด้วย key เท่านั้น) <br>

Service : <br>
- dokcer

**Steps:**
1. สร้าง VM ผ่าน Terraform  (อยู่ Folder ชื่อว่า Terraform-03) <br>
file: main.tf <br>

![image](https://user-images.githubusercontent.com/77714043/212460864-837cf631-2b1d-4160-aeee-7dbb9ba433dc.png)

file: provider.tf <br> 

![image](https://user-images.githubusercontent.com/77714043/212460868-9dac8f35-250c-4d39-85aa-fcdab3d84d5a.png)

file: variables.tf <br>

![image](https://user-images.githubusercontent.com/77714043/212460872-769d3cee-3424-46de-b213-f2fb5d77799e.png)


2. ทำการติดตั้ง proxmox provider
```
FennecFoxy@MacBook-Pro ~ % terraform init
```
3. ทำการ Check detail ต่าง ๆ ก่อนที่เราจะทำการ Apply
```
FennecFoxy@MacBook-Pro ~ % terraform plan
```
4. ทำการ Apply (หลังจาก apply เสร็จก็จะได้เครื่อง VM ออกมา)
```
FennecFoxy@MacBook-Pro ~ % terraform apply
```
5. Remote to ubuntu@27.254.99.191
```
$ ssh ubuntu@27.254.99.191
```
6. Update the system package
```
$ apt update
```
7. Install a few prerequisite packages
```
$ sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
8. add the GPG key 
```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
9. Add the Docker repository to APT sources
```
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```
10. Check info about docker (Ex. Version etc.,)
```
$ apt-cache policy docker-ce
```

![image](https://user-images.githubusercontent.com/77714043/212460882-a6e87aec-f794-47e1-96b6-56634061bb9a.png)

11. Install docker (ถ้าไม่ระบุ version จะเป็นการ Install version ล่าสุด)
```
$ apt install docker-ce
```
12. Check info about docker (again)
```
$ apt-cache policy docker-ce
```

![image](https://user-images.githubusercontent.com/77714043/212460886-2cde7a82-ce8d-4f1d-8a74-506462cea6d6.png)

13. Check Docker is Active (Now)
```
$ systemctl status docker
```
14. Completed

## Allow Premission (docker command - Example: docker ps)
**Error:** <br>

![image](https://user-images.githubusercontent.com/77714043/212460897-1c0e2547-c460-4133-b8d0-dbe525c40b6b.png)

**Solution Steps:** <br>
Method 1: ให้สิทธิ์การใช้คำสั่งต่าง ๆ ของ docker กับ user: ubuntu
```
$ sudo usermod -aG docker ubuntu [ Original: sudo usermod -aG docker ${USER} ]
```
or <br>
Method 2: ให้สิทธิ์ permission ทำได้เหมือนกัน แต่ไม่ควรทำ
```
$ sudo chmod 666 /var/run/docker.sock
```
result: <br>

![image](https://user-images.githubusercontent.com/77714043/212460905-ed946edb-d535-4917-937d-1391f6da2a5f.png)


## Reference
- https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04 (install docker)
- https://adamtheautomator.com/docker-permission-denied/ (Docker: Allow permission)